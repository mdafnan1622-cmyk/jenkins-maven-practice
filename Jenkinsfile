pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        APP_NAME = 'maven-practice'
        APP_VERSION = '1.0.0'
        DEPLOY_ENV = 'development'
    }

    stages {
        stage('Environment Check') {
            steps {
                sh 'rm -rf target/'
                sh 'java --version'
                sh 'mvn --version'

                sh 'echo "JAVA_HOME: $JAVA_HOME"'
                sh 'echo "PATH: $PATH"'

                sh 'which java'
                sh 'which mvn'

                sh 'echo "Application: $APP_NAME"'
                sh 'echo "Version: $APP_VERSION"'
                sh 'echo "Environment: $DEPLOY_ENV"'
            }
        }
        stage('Credentials Check') {
         steps {
         withCredentials([
             string(credentialsId: 'practice-api-token',
             variable: 'API_TOKEN')
]) {
sh '''
                        set +x
                        if [ -n "$API_TOKEN" ]; then
                            echo "API_TOKEN is set and contains a value."
                        else
                            echo "API_TOKEN is empty!"
                            exit 1
                        fi
                    '''
}
}
}

        stage('Build and Test') {
    steps {
        sh 'mvn clean package'
    }

    post {
        always {
            script {
                if (fileExists('target/surefire-reports/TEST-com.devops.AppTest.xml')) {
                    junit 'target/surefire-reports/TEST-*.xml'
                } else if (currentBuild.currentResult == 'SUCCESS') {
                    error 'Build succeeded but required test reports are missing.'
                } else {
                    echo 'No test reports generated. Check the original build failure.'
                }
            }
        }
    }
}

        stage('Verification') {
            steps {
                sh ' pwd '
                sh 'ls -la target/'
                sh ' find . -type f -name "*.jar" '
                sh 'java -jar target/maven-practice-1.0.0.jar'
            }
        }
stage('Docker Build') {
    steps {
        sh 'docker build -t "$APP_NAME:$APP_VERSION" .'
    }
}
stage('Docker Push') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-creds',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_TOKEN'
            )
        ]) {
            sh '''
                set +x

                export DOCKER_CONFIG="$(mktemp -d)"
                trap 'rm -rf "$DOCKER_CONFIG"' EXIT

                echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin

                docker tag "$APP_NAME:$APP_VERSION" "$DOCKER_USER/docker-practice:maven-$APP_VERSION"

                docker push "$DOCKER_USER/docker-practice:maven-$APP_VERSION"

                docker logout
            '''
        }
    }
}
stage('Kubernetes Deploy') {
    steps {
        withCredentials([
            file(
                credentialsId: 'kubeconfig-creds',
                variable: 'KUBECONFIG'
            )
        ]) {
            sh '''
                kubectl delete job maven-job --ignore-not-found=true

                kubectl apply -f k8s/job.yaml

                kubectl wait --for=condition=complete job/maven-job --timeout=120s

                kubectl get job maven-job

                kubectl logs job/maven-job
            '''
        }
    }
}
    }
    post {
        success {
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            echo 'Pipeline succeeded! JAR archived.'
        }

        failure {
            echo 'Pipeline failed! Check console output and test reports.'
        }
    }
}  
