pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'echo "Artifacts created successfully"'
            }
        }
        
        stage('Unit Test') {
            steps {
                echo 'Running unit tests...'
                sh 'echo "All unit tests passed!"'
            }
        }

        stage('Deploy to Dev') {
            steps {
                echo 'Deploying to Development Environment...'
                sh 'echo "Deployed to Dev EC2 Instance"'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to Staging Environment...'
                sh 'echo "Deployed to Staging EC2 Instance"'
            }
        }

        stage('Manual Approval') {
            steps {
                echo 'Waiting for Admin approval to promote to Production...'
                // हा मॅन्युअल अप्रूव्हल गेट आहे जो फक्त ॲडमिन अप्रूव्ह करू शकेल
                input message: 'Approve deployment to Production?', ok: 'Release to Production'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Deploying to Production Environment...'
                sh 'echo "SUCCESS: Deployed to Production EC2 Instance!"'
            }
        }
    }
}
