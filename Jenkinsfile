pipeline {
    agent any

    environment {
        REGISTRY = 'default-route-openshift-image-registry.apps.sno-firewall-openshift.vcenterlocalhost.com'
        PROJECT = 'jenkins-cicd'
        IMAGE_NAME = 'calculator'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        url: 'git@github.com:adeshchoudhari0000-afk/calculator-cicd.git',
                        credentialsId: 'github-calculator-ssh'
                    ]]
                ])
            }
        }

        stage('Verify Source') {
            steps {
                sh '''
                    set -e

                    echo "======================================"
                    echo "Calculator Source"
                    echo "======================================"

                    ls -la

                    echo "======================================"
                    echo "Git Commit"
                    echo "======================================"

                    git rev-parse --short HEAD
                '''
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                    set -e

                    export PATH=/usr/local/bin:$PATH

                    echo "======================================"
                    echo "Building Calculator Container Image"
                    echo "======================================"

                    podman build \
                      --cgroup-manager=cgroupfs \
                      -t "$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER" \
                      .

                    echo "Container image build successful."
                '''
            }
        }

        stage('Login to OpenShift Registry') {
            steps {
                script {

                    openshift.withCluster('sno-openshift') {

                        openshift.withCredentials('openshift-service-account-token') {

                            echo "======================================"
                            echo "OpenShift Authentication"
                            echo "======================================"

                            def whoami = openshift.raw('whoami')

                            echo "Authenticated OpenShift user:"
                            echo whoami.out.trim()

                            echo "======================================"
                            echo "Getting OpenShift Token"
                            echo "======================================"

                            def tokenResult = openshift.raw('whoami', '-t')
                            def ocToken = tokenResult.out.trim()

                            echo "OpenShift token obtained successfully."

                            echo "======================================"
                            echo "Logging in to OpenShift Internal Registry"
                            echo "======================================"

                            withEnv(["OC_TOKEN=${ocToken}"]) {

                                sh '''
                                    set +x

                                    export PATH=/usr/local/bin:$PATH

                                    printf '%s' "$OC_TOKEN" | podman login \
                                      --tls-verify=false \
                                      --username=jenkins \
                                      --password-stdin \
                                      "$REGISTRY"

                                    echo "Registry login successful."
                                '''
                            }
                        }
                    }
                }
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                    set -e

                    export PATH=/usr/local/bin:$PATH

                    echo "======================================"
                    echo "Pushing Calculator Image"
                    echo "======================================"

                    echo "Image:"
                    echo "$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"

                    podman push \
                      --tls-verify=false \
                      --remove-signatures \
                      "$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"

                    echo "Image push successful."
                '''
            }
        }

        stage('Deploy to OpenShift') {
            steps {
                script {

                    openshift.withCluster('sno-openshift') {

                        openshift.withCredentials('openshift-service-account-token') {

                            echo "======================================"
                            echo "OpenShift Authentication"
                            echo "======================================"

                            def whoami = openshift.raw('whoami')

                            echo "Authenticated OpenShift user:"
                            echo whoami.out.trim()

                            echo "======================================"
                            echo "OpenShift Project"
                            echo "======================================"

                            openshift.withProject('jenkins-cicd') {

                                echo "Applying Deployment..."

                                openshift.raw(
                                    'apply',
                                    '-f',
                                    'openshift/deployment.yaml'
                                )

                                echo "Deployment manifest applied."

                                echo "Applying Service..."

                                openshift.raw(
                                    'apply',
                                    '-f',
                                    'openshift/service.yaml'
                                )

                                echo "Service manifest applied."

                                echo "Applying Route..."

                                openshift.raw(
                                    'apply',
                                    '-f',
                                    'openshift/route.yaml'
                                )

                                echo "Route manifest applied."

                                echo "======================================"
                                echo "Updating Calculator Image"
                                echo "======================================"

                                openshift.raw(
                                    'set',
                                    'image',
                                    'deployment/calculator',
                                    "calculator=${env.REGISTRY}/${env.PROJECT}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}"
                                )

                                echo "Calculator image updated."

                                echo "======================================"
                                echo "Waiting for Deployment Rollout"
                                echo "======================================"

                                openshift.raw(
                                    'rollout',
                                    'restart',
                                    'deployment/calculator',
                                    '--timeout=180s'
                                )

                                echo "======================================"
                                echo "Deployment Successful"
                                echo "======================================"

                                echo "Pods:"

                                def pods = openshift.raw(
                                    'get',
                                    'pods',
                                    '-l',
                                    'app=calculator'
                                )

                                echo pods.out

                                echo "Service:"

                                def service = openshift.raw(
                                    'get',
                                    'svc',
                                    'calculator'
                                )

                                echo service.out

                                echo "Route:"

                                def route = openshift.raw(
                                    'get',
                                    'route',
                                    'calculator'
                                )

                                echo route.out
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo '======================================'
            echo 'Calculator CI/CD pipeline completed successfully.'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'Calculator CI/CD pipeline failed.'
            echo '======================================'
        }
    }
}
