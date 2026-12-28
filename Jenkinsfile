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
    }
}
