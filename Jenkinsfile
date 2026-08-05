pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                bat """
                javac Factorial.java
                """
            }
        }
        stage('Run') {
            steps {
                bat """
                java Factorial
                """
            }
        }
        stage('Deploy') {
            steps {
                bat """
                if not exist deployments mkdir deployments
                copy Factorial.class D:\\23911A66G7\\deployments\\
                """
            }
        }
    }
    post { 
        success { 
            echo "Build, Test, and Deployment completed successfully." 
        } 
        failure { 
            echo "Pipeline failed."
        }
        always { 
            echo "Pipeline execution finished." 
        } 
    }
}
