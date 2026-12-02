
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code retrieved from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building GLA Student Portal...'
                sh 'ls -la'
                sh 'test -f index.html'
                echo 'Build Successful!'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Student Portal...'
                sh 'grep -q "GLA University" index.html'
                sh 'grep -q "Student Portal" index.html'
                echo 'All Tests Passed!'
            }
        }
    }
}
