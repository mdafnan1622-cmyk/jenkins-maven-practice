pipeline {
    agent any

    stages {
        stage('Environment Check') {
            steps {
                sh ' java --version '
                sh ' mvn --version '
            }
        }

        stage('Build and Test') {
            steps {
                sh ' mvn clean package '
            }
        }

        stage('Verification') {
            steps {
               sh ' ls -lh target/ '
               sh 'java -jar target/maven-practice-1.0.0.jar'
                
            }
        }
    }
}
