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
                withCredentials([
                    string(
                        credentialsId: 'openshift-service-account-token',
                        variable: 'OC_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e
                        export PATH=/usr/local/bin:$PATH

                        podman login \
                          --tls-verify=false \
                          -u jenkins \
                          -p "$OC_TOKEN" \
                          "$REGISTRY"
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                    set -e

                    podman push \
                      --tls-verify=false \
                      --remove-signatures \
                      "$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"
                '''
            }
        }

        stage('Deploy to OpenShift') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'openshift-service-account-token',
                        variable: 'OC_TOKEN'
                    )
                ]) {
                    sh '''
                        set -e
                        export PATH=/usr/local/bin:$PATH

                        oc login \
                          --token="$OC_TOKEN" \
                          --server=https://api.sno-firewall-openshift.vcenterlocalhost.com:6443 \
                          --insecure-skip-tls-verify=true

                        oc project "$PROJECT"

                        oc apply -f openshift/deployment.yaml
                        oc apply -f openshift/service.yaml
                        oc apply -f openshift/route.yaml

                        oc set image deployment/calculator \
                          calculator="$REGISTRY/$PROJECT/$IMAGE_NAME:$BUILD_NUMBER"

                        oc rollout status deployment/calculator --timeout=180s
                    '''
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
