pipeline {
    agent any
    stages {
        stage ('build') {
            steps {
                echo 'Build stage running...'
            }
        }
        stage ('test') {
            steps {
                echo 'Test stage running...'
            }
        }
    }
    post {
        success {
            echo 'Pipeline triggered by Github webhook!🚀'
            echo 'Trigger successful!🎉'
        }
    }
}