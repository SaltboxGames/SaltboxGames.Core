pipeline {
    agent {
        label 'Unity && Linux'
    }

    options {
        timestamps()

        buildDiscarder(logRotator(
            numToKeepStr: '10',
            daysToKeepStr: '3'
        ))
    }

    environment {
        PUBLISH_DIR = "${WORKSPACE}/publish"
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
                sh 'find . -type d -name "TempProject_*" -prune -exec rm -rf {} +'
                script {
                    sh "rm -rf '${PUBLISH_DIR}'"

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
                        values '6000.7.0f1', '6000.3.11f1'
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

        stage('Prepare package') {
            // when {
            //     buildingTag()
            // }
            environment {
                // We'll use 6000.7.0f1 specifically for the upmPack operation 
                EDITOR_VERSION = "6000.7.0f1"
                PROJECT_DIR = "${WORKSPACE}/TempProject_${EDITOR_VERSION}"
                UNITY_ORG_ID = "1050616"
                TAG_NAME = "v0.0.7-alpha"   // FOR TESTING ONLY
            }
            steps {
                echo "Building from tag: ${TAG_NAME}"

                withCredentials([
                    string(credentialsId: 'unity-service-account-id', variable: 'UNITY_USER'),
                    string(credentialsId: 'unity-service-account-secret', variable: 'UNITY_PASSWORD')
                ]) {
                // withCredentials([
                //     usernamePassword(
                //         credentialsId: 'unity-cloud-login',
                //         usernameVariable: 'UNITY_USER',
                //         passwordVariable: 'UNITY_PASSWORD'
                //     )
                // ]) {
                    script {
                        def rawTag = "${TAG_NAME}"
                        echo "rawTag = ${rawTag}"
                        def match = (rawTag =~ /(\d+\.\d+\.\d+)/)

                        if (match.find()) {
                            env.NPM_VERSION = match.group(1)
                            env.TARBALL_PATH = "${env.WORKSPACE}/com.saltboxgames.core-${env.NPM_VERSION}.tgz"
                            echo "Found version: ${env.NPM_VERSION}"
                            match = null    // Clear from memory before the next pipeline step
                        } else {
                            error("Could not extract a valid X.Y.Z version from tag: ${rawTag}")
                        }

                        echo "PUBLISH_DIR = ${env.PUBLISH_DIR}"
                        sh '''
                            mkdir $PUBLISH_DIR
                        '''

                        dir(env.PUBLISH_DIR) {
                            checkout scm
                        }
                    }

                    // rewrite the version number in the package to match the tag
                    sh '''
                        jq --arg v "${NPM_VERSION}" '.version = $v' "${PUBLISH_DIR}/package.json" > "${PUBLISH_DIR}/package.json.tmp"
                        mv "${PUBLISH_DIR}/package.json.tmp" "${PUBLISH_DIR}/package.json"
                    '''

                    // make the package tarball
                    sh '''
                        unity run ${PROJECT_DIR} --editor-version ${EDITOR_VERSION} -- \
                        -nographics \
                        -upmPack ${PUBLISH_DIR} ${TARBALL_PATH} \
                        -cloudOrganization ${UNITY_ORG_ID} \
                        -username ${UNITY_USER} \
                        -password ${UNITY_PASSWORD} \
                        -logFile "${WORKSPACE}/npm_package.log"
                    '''

                    post {
                        always {
                            archiveArtifacts artifacts: "npm_package.log", allowEmptyArchive: true
                        }
                    }
                }
            }
        }

        stage('Publish package') {
            when {
                buildingTag()
                expression { return env.PUBLISH_TAG == 'true' }
            }            
            steps {
                echo "Publishing ${env.NPM_VERSION} to NPM registry"

                withCredentials([
                    usernamePassword(
                        credentialsId: 'npm.lab.saltboxgames.com',
                        usernameVariable: 'NPM_USER',
                        passwordVariable: 'NPM_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x

                        REGISTRY="https://npm.lab.saltboxgames.com"

                        # Temporary npm configuration
                        export NPM_CONFIG_USERCONFIG="$(mktemp)"
                        trap 'rm -f "$NPM_CONFIG_USERCONFIG"' EXIT
                        chmod 600 "$NPM_CONFIG_USERCONFIG"

                        # Authenticate against Verdaccio
                        AUTH=$(printf '%s:%s' "$NPM_USER" "$NPM_PASSWORD" | base64 -w0)

                        printf '%s\\n' \
                            "registry=$REGISTRY" \
                            "//npm.lab.saltboxgames.com/:_auth=$AUTH" \
                            "//npm.lab.saltboxgames.com/:always-auth=true" \
                            > "$NPM_CONFIG_USERCONFIG"

                        # Publish the Unity package
                        npm publish ${TARBALL_PATH} --registry "$REGISTRY"
                    '''
                }                
            }
        }
    }
}