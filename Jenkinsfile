pipeline {
    agent {
        label 'Unity && Linux'
    }

    options {
        timestamps()
        skipDefaultCheckout(true)

        buildDiscarder(logRotator(
            numToKeepStr: '10',
            daysToKeepStr: '3'
        ))
    }

    environment {
        PUBLISH_DIR = "${WORKSPACE}/publish"
        SLACK_CHANNEL = '#jenkins'
    }

    parameters {
        booleanParam(name: 'PUBLISH_TAG', defaultValue: 'false', description: 'Publish to NPM registry (must be a tag)')
    }

    stages {
        stage('Clean Workspace') {
            steps {
                deleteDir()
            }
        }

        stage('Set params') {
            steps {
                script {
                    def slackResponse = slackSend channel: "${SLACK_CHANNEL}", color: "#555555", iconEmoji: "hammer_and_wrench", message: "[${env.JOB_NAME}] Building <${BUILD_URL}|${env.BRANCH_NAME} #${env.BUILD_NUMBER}>"
                    env.SLACK_THREAD = slackResponse.threadId

                    // the parameters don't get set up until the first run of the script;
                    // set some defaults here so we don't have to run it twice just for that
                    if(env.PUBLISH_TAG == null) {
                        env.PUBLISH_TAG = 'false'
                    }

                    sh '''
                        mkdir $PUBLISH_DIR
                    '''

                    dir(env.PUBLISH_DIR) {
                        def packageCheckout = checkout scm
                        env.PACKAGE_COMMIT = packageCheckout.GIT_COMMIT
                    }

                    // Use -r to strip quotes and .trim() to remove trailing newlines
                    env.PACKAGE_NAME = sh(
                        script: "jq -r '.name' '${env.PUBLISH_DIR}/package.json'",
                        returnStdout: true
                    ).trim()

                    echo "Building package: ${env.PACKAGE_NAME}"                    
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
                    PACKAGE_DIR = "${PROJECT_DIR}/Packages/${PACKAGE_NAME}"
                    PLUGIN_DIR = "${PROJECT_DIR}/Assets/Plugins"
                }

                stages {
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
                            sh '''
                                "${UNITY_EXE}" \
                                  -batchmode \
                                  -nographics \
                                  -quit \
                                  -createProject "${PROJECT_DIR}" \
                                  -logFile -
                            '''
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
                                    script: '''
                                        "${UNITY_EXE}" \
                                          -batchmode \
                                          -nographics \
                                          -quit \
                                          -projectPath "${PROJECT_DIR}" \
                                          -logFile -
                                    '''
                                )

                                if (status != 0) {
                                    error("Unity ${UNITY_VERSION} failed to resolve packages or compile")
                                }
                            }
                        }
                    }
                }
            }
        }

        stage('Prepare package') {
            when {
                buildingTag()
            }
            environment {
                // This is public information, no need to obscure
                UNITY_ORG_ID = "1050616"
            }
            steps {
                echo "Building from tag: ${TAG_NAME}"

                withCredentials([
                    usernamePassword(
                        credentialsId: 'jenkins-upm-account',
                        usernameVariable: 'UPM_SERVICE_ACCOUNT_KEY_ID',
                        passwordVariable: 'UPM_SERVICE_ACCOUNT_KEY_SECRET'
                    )
                ]) {
                    script {
                        def rawTag = "${TAG_NAME}"
                        echo "rawTag = ${rawTag}"
                        def match = (rawTag =~ /(\d+\.\d+\.\d+)/)

                        if (match.find()) {
                            env.NPM_VERSION = match.group(1)
                            env.TARBALL_PATH = "${env.PACKAGE_NAME}-${env.NPM_VERSION}.tgz"
                            echo "Found version: ${env.NPM_VERSION}"
                            match = null    // Clear from memory before the next pipeline step
                        } else {
                            error("Could not extract a valid X.Y.Z version from tag: ${rawTag}")
                        }
                    }

                    // rewrite the version number in the package to match the tag
                    sh '''
                        jq --arg v "${NPM_VERSION}" '.version = $v' "${PUBLISH_DIR}/package.json" > "${PUBLISH_DIR}/package.json.tmp"
                        mv "${PUBLISH_DIR}/package.json.tmp" "${PUBLISH_DIR}/package.json"
                    '''

                    // make the signed package tarball
                    sh '''
                        upm pack "${PUBLISH_DIR}" \
                            --organization-id "${UNITY_ORG_ID}" \
                            --destination "${WORKSPACE}"
                    '''
                }
            }
        }

        stage('Publish to npm') {
            when {
                buildingTag()
                expression { return env.PUBLISH_TAG == 'true' }
            }
            steps {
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
                        npm publish "./${TARBALL_PATH}" --registry "$REGISTRY"
                    '''
                }
            }
        }

        stage('Publish to GitHub') {
            when {
                buildingTag()
                expression { return env.PUBLISH_TAG == 'true' }
            }
            steps {
                script {
                    def githubCredential = scm.userRemoteConfigs[0].credentialsId
                    def repository = scm.userRemoteConfigs[0].url.tokenize(':/').takeRight(2).join('/').replaceFirst(/\.git$/, '')

                    createGitHubRelease(
                        credentialId: githubCredential,
                        repository: repository,
                        tag: env.TAG_NAME,
                        commitish: env.PACKAGE_COMMIT,
                        generateReleaseNotes: true
                    )
                    uploadGithubReleaseAsset(
                        credentialId: githubCredential,
                        repository: repository,
                        tagName: env.TAG_NAME,
                        uploadAssets: [[filePath: env.TARBALL_PATH]]
                    )
                }
            }
        }
    }

    post {
         aborted {
            script {
                slackSend channel: env.SLACK_THREAD, color: "#555555", iconEmoji: "heavy_multiplication_x", message: "[${env.JOB_NAME}] Build cancelled", replyBroadcast: true
            }
        }
        failure {
            script {
                slackSend channel: env.SLACK_THREAD, color: "danger", iconEmoji: "rotating_light", message: "[${env.JOB_NAME}] Build failed", replyBroadcast: true
            }
        }
        success {
            script {
                slackSend channel: env.SLACK_THREAD, color: "good", iconEmoji: "smiley", message: "[${env.JOB_NAME}] Build success", replyBroadcast: true
            }
        }
    }
}
