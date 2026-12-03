pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh ' echo "current user: $(whoami)" '
                sh ' echo "current directory: $(pwd)" '
                sh ' echo "current date: $(date)" '
                sh ' mkdir -p build-output '
                sh ' touch build-output/report.txt '
                sh 'echo "Pipeline build successful" > build-output/report.txt'
                sh ''' 
                cd build-output
                 pwd
                 '''
            }
        }

        stage('Verification') {
            steps {
                sh ' ls -la'
                sh ' cat build-output/report.txt '
            }
        }
    }
}
