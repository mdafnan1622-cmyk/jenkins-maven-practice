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
                sh 'devopsbuild'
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

        stage('Build and Test') {
        post {
              always {
                      junit ' target/surefire-reports/TEST-*.xml '
             }
}
            steps {
                sh 'mvn clean package'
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
