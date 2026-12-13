pipeline {
    agent {
        label 'Unity && Linux'
    }

    options {
        timestamps()

        buildDiscarder(logRotator(
            numToKeepStr: '20',
            daysToKeepStr: '7'
        ))
    }

    parameters {
        booleanParam(name: 'PUBLISH_TAG', defaultValue: 'false', description: 'Publish to NPM registry (must be a tag)')
    }

    stages {
        stage('Set params') {
            options {
                skipDefaultCheckout()
            }
            steps {
                script {
                    // the parameters don't get set up until the first run of the script;
                    // set some defaults here so we don't have to run it twice just for that
                    if(env.PUBLISH_TAG == null) {
                        env.PUBLISH_TAG = 'false'
                    }
                }
            }
        }

        stage('Test Unity Versions') {
            matrix {
                axes {
                    axis {
                        name 'UNITY_VERSION'
                        values '6000.6.11f1', '6000.3.11f1'
                    }
                }

                environment {
                    UNITY_PATH = "/opt/unity/${UNITY_VERSION}/Editor"
                    UNITY_EXE = "${UNITY_PATH}/Unity"
                    PROJECT_DIR = "${WORKSPACE}/TempProject_${UNITY_VERSION}"
                    PACKAGE_DIR = "${PROJECT_DIR}/Packages/com.saltboxgames.core"
                    PLUGIN_DIR = "${PROJECT_DIR}/Assets/Plugins"
                }

                stages {
                    stage('Clean Workspace') {
                        steps {
                            sh "rm -rf '${PROJECT_DIR}' '${WORKSPACE}'/*_${UNITY_VERSION}.log"
                        }
                    }

                    stage('Install Editor') {
                        steps {
                            sh '''
                                unity install-path --set /opt/unity

                                unity config set accelerator unity-cache.lab.saltboxgames.com:10080

                                unity auth status                   

                                # Ensure Editor exists
                                if [ ! -x "/opt/unity/$UNITY_VERSION/Editor/Unity" ]; then
                                    unity install "$UNITY_VERSION" \
                                        --verbose \
                                        --non-interactive \
                                        --yes
                                fi

                                # Ensure Windows build support exists
                                if ! unity editor module list "$UNITY_VERSION" --json \
                                    | jq -e '.data[] | select(.id == "windows-mono" and .status == "Installed")' \
                                    > /dev/null; then

                                    unity editor module add "$UNITY_VERSION" \
                                        --module windows-mono \
                                        --accept-eula \
                                        --non-interactive
                                fi

                                unity doctor --ci
                            '''
                        }
                    }

                    stage('Create Blank Project') {
                        steps {
                            sh """
                                "${UNITY_EXE}" \
                                  -batchmode \
                                  -nographics \
                                  -quit \
                                  -createProject "${PROJECT_DIR}" \
                                  -logFile "${WORKSPACE}/create_${UNITY_VERSION}.log"
                            """
                        }
                    }

                    stage('Inject Scoped Registry') {
                        steps {
                            sh '''
                                pwd
                                ls -la
                                jq --arg name "Saltbox Games" --arg url "https://npm.lab.saltboxgames.com" \
                                --argjson scopes '["com.saltboxgames"]' \
                                '.scopedRegistries = (((.scopedRegistries // []) + [{"name": $name, "url": $url, "scopes": $scopes}]) \
                                | unique_by(.url))' $PROJECT_DIR/Packages/manifest.json \
                                > $PROJECT_DIR/manifest.tmp && mv $PROJECT_DIR/manifest.tmp $PROJECT_DIR/Packages/manifest.json
                            '''
                        }
                    }

                    stage('Checkout Package') {
                        steps {
                            dir("${PACKAGE_DIR}") {
                                checkout scm
                            }
                        }
                    }

                    stage('Copy Unsafe.dll') {
                        steps {
                            sh '''
                                mkdir $PLUGIN_DIR
                                cp $UNITY_PATH/Data/NetStandard/EditorExtensions/System.Runtime.CompilerServices.Unsafe.dll \
                                    $PLUGIN_DIR
                            '''
                        }
                    }

                    stage('Resolve & Compile') {
                        steps {
                            script {
                                def status = sh(
                                    returnStatus: true,
                                    script: """
                                        "${UNITY_EXE}" \
                                          -batchmode \
                                          -nographics \
                                          -quit \
                                          -projectPath "${PROJECT_DIR}" \
                                          -logFile "${WORKSPACE}/compile_${UNITY_VERSION}.log"
                                    """
                                )

                                if (status != 0) {
                                    error("Unity ${UNITY_VERSION} failed to resolve packages or compile. Check compile_${UNITY_VERSION}.log.")
                                }
                            }
                        }
                    }
                }

                post {
                    always {
                        archiveArtifacts artifacts: "*_${UNITY_VERSION}.log", allowEmptyArchive: true
                    }
                }
            }
        }

        stage('Publish UPM Package') {
            when {
                expression { buildingTag() && env.PUBLISH_TAG == 'true' }
            }            
            steps {
                echo "Building tag: ${env.TAG_NAME}"
            }
        }
    }
}