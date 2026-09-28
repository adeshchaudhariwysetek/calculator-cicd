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

                    echo "Calculator source:"
                    ls -la

                    echo "Git commit:"
                    git rev-parse --short HEAD
                '''
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                    set -e

                    export PATH=/usr/local/bin:$PATH

                    podman build \
                      --cgroup-manager=cgroupfs \
                      -t "$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER" \
                      .
                '''
            }
        }

        stage('Login to OpenShift Registry') {
            steps {
                script {
                    openshift.withCluster() {
                        openshift.withCredentials('openshift-service-account-token') {

                            sh '''
                                set -e

                                export PATH=/usr/local/bin:$PATH

                                echo "Testing OpenShift authentication:"
                                oc whoami

                                echo "Logging in to OpenShift internal registry:"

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

                    echo "Pushing image:"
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
                    openshift.withCluster() {
                        openshift.withCredentials('openshift-service-account-token') {

                            sh '''
                                set -e

                                export PATH=/usr/local/bin:$PATH

                                echo "OpenShift user:"
                                oc whoami

                                echo "Switching to project:"
                                oc project "$PROJECT"

                                echo "Applying Deployment:"
                                oc apply -f openshift/deployment.yaml

                                echo "Applying Service:"
                                oc apply -f openshift/service.yaml

                                echo "Applying Route:"
                                oc apply -f openshift/route.yaml

                                echo "Updating calculator image:"

                                oc set image deployment/calculator \
                                  calculator="$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"

                                echo "Waiting for rollout:"

                                oc rollout status deployment/calculator \
                                  --timeout=180s

                                echo "Deployment successful."

                                echo "Current pods:"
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
            echo 'Calculator CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'Calculator CI/CD pipeline failed.'
        }
    }
}
