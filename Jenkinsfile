pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Deploy') {
            steps {
                sh 'cd ansible && ansible-playbook -i hosts.ini playbook.yml --ask-become-pass'
            }
        }
    }
}
