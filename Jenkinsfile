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

                            sh '''
                                set -e

                                export PATH=/usr/local/bin:$PATH

                                echo "======================================"
                                echo "OpenShift Authentication"
                                echo "======================================"

                                oc whoami

                                echo "======================================"
                                echo "OpenShift Project"
                                echo "======================================"

                                oc project "$PROJECT"

                                echo "======================================"
                                echo "Logging in to OpenShift Internal Registry"
                                echo "======================================"

                                podman login \
                                  --tls-verify=false \
                                  -u jenkins \
                                  -p "$(oc whoami --show-token)" \
                                  "$REGISTRY"

                                echo "Registry login successful."
                            '''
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

                            sh '''
                                set -e

                                export PATH=/usr/local/bin:$PATH

                                echo "======================================"
                                echo "OpenShift Authentication"
                                echo "======================================"

                                oc whoami

                                echo "======================================"
                                echo "Using OpenShift Project"
                                echo "======================================"

                                oc project "$PROJECT"

                                echo "======================================"
                                echo "Applying Deployment"
                                echo "======================================"

                                oc apply -f openshift/deployment.yaml

                                echo "======================================"
                                echo "Applying Service"
                                echo "======================================"

                                oc apply -f openshift/service.yaml

                                echo "======================================"
                                echo "Applying Route"
                                echo "======================================"

                                oc apply -f openshift/route.yaml

                                echo "======================================"
                                echo "Updating Calculator Image"
                                echo "======================================"

                                oc set image deployment/calculator \
                                  calculator="$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"

                                echo "======================================"
                                echo "Waiting for Deployment Rollout"
                                echo "======================================"

                                oc rollout status deployment/calculator \
                                  --timeout=180s

                                echo "======================================"
                                echo "Deployment Successful"
                                echo "======================================"

                                echo "Pods:"
                                oc get pods -l app=calculator

                                echo "Service:"
                                oc get svc calculator

                                echo "Route:"
                                oc get route calculator
                            '''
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
EOF
