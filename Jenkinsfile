
node {
    def appDir = '/var/www/nextjs-app'

    stage('Clean Workspace') {
        echo 'Cleaning Jenkins workspace'
        deleteDir()
    }

    stage('Clone Repo') {
        echo 'Cloning the repository'

        git(
            branch: 'main',
            url: 'https://github.com/AbbasKhanP/CI_CD_Pipeline_Auto_Deploy_Vercel'
        )
    }

    stage('Deploy to EC2') {
        echo 'Deploying to EC2'

        sh """
            sudo mkdir -p ${appDir}

            sudo chown -R jenkins:jenkins ${appDir}

            rsync -av --delete \
                --exclude='.git' \
                --exclude='node_modules' \
                ./ ${appDir}/
        """
    }
}
