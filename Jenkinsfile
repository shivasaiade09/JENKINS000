pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking index.html...'

                sh '''
                    if [ ! -f index.html ]; then
                        echo "ERROR: index.html not found"
                        exit 1
                    fi

                    echo "index.html found successfully"
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying index.html to Nginx...'

                sh '''
                    sudo -n /usr/bin/cp index.html /var/www/html/index.html
                '''
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying deployment...'

                sh '''
                    if [ -f /var/www/html/index.html ]; then
                        echo "Deployment verified successfully"
                    else
                        echo "ERROR: Deployment verification failed"
                        exit 1
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo '======================================'
            echo 'CI/CD PIPELINE SUCCESSFUL'
            echo 'Website deployed successfully!'
            echo '======================================'
        }

        failure {
            echo '======================================'
            echo 'CI/CD PIPELINE FAILED'
            echo 'Check the Console Output'
            echo '======================================'
        }
    }
}
