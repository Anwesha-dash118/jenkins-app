pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
        stage('Deploy to Tomcat') {
            steps {
                bat 'copy /Y target\\jenkins-app.war C:\\Tools\\apache-tomcat-10.1.63\\webapps\\jenkins-app.war'
            }
        }
        stage('Docker Build') {
            steps {
                bat 'docker build -t jenkins-app:v%BUILD_NUMBER% .'
            }
        }
        stage('Docker Run') {
            steps {
                bat 'docker rm -f jenkins-app-container || exit 0'
                bat 'docker run -d --name jenkins-app-container -p 8082:8080 jenkins-app:v%BUILD_NUMBER%'
            }
        }
    }
}
