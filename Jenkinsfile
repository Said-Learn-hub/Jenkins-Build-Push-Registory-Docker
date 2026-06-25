node {

    def registryProjet = 'registry.gitlab.com/said-learn-hub-group/jenkins-learn'
    def IMAGE = "${registryProjet}:version-${env.BUILD_ID}"
    def img 

    stage('Clone') {
        git branch: 'main', url: 'https://github.com/Said-Learn-hub/jenkins-build-docker'
    }

    stage('Build') {
        img = docker.build(IMAGE, '.')
    }

    stage('Test') {
        // Utilisation du port 8089 pour éviter tout conflit avec le port de Jenkins (8080)
        img.withRun("-p 8089:80") { c ->

            sh 'sleep 5'

            // Boucle compatible Sh/Bash standard (évite le bug du {1..10})
            sh '''
                echo "Démarrage de la vérification de l'application..."
                i=1
                while [ $i -le 10 ]; do
                    if curl -s --head http://localhost:8089 | grep "200 OK" > /dev/null; then
                        echo "Succès : L'application répond correctement !"
                        exit 0
                    fi
                    echo "Tentative $i/10 échouée, nouvelle tentative dans 2 secondes..."
                    sleep 2
                    i=$((i+1))
                done
                echo "Erreur : Impossible de joindre l'application après 10 tentatives."
                exit 1
            '''
        }
    }

    stage('Push') {
        docker.withRegistry('https://registry.gitlab.com', 'reg1') {
            img.push('latest')
            img.push("version-${env.BUILD_ID}")
        }
    }
}