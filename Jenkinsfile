pipeline {
    agent any

    stages {

        stage('Pull latest images') {
            steps {
                // Récupère les derniers tags (latest) publiés sur Docker Hub
                sh 'docker compose pull'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }

    post {
        success {
            echo 'Déploiement terminé avec succès !'
        }
        failure {
            echo 'Déploiement échoué.'
        }
    }
}
