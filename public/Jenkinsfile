node{
    def appDir = '/var/www/nextjs-app'

    stage('Clean Workspace'){
        echo 'clearning jenkines workspace'
        deleteDir()
    }
    stage('clone repo'){
        echo 'cloning the repo'
        git(
            branch: 'main',
            url:'https://github.com/AbbasKhanP/CI_CD_Pipeline_Auto_Deploy_Vercel'
        )
    }
    stage('deploy to ec2'){
        echo 'deploying to ec2'
        sh """
           sudo mkdir -p ${appDir}
           sudo chown -R jenkins:jenkins ${appDir}

           rsync -av --delete --exclude='.git' --exclude='node_modules' ./${appDir}

           cd ${appDir}
           sudo npm install
           sudo npm run build
           sudo fuser -k 3000/tcp || true
           npm run starts
        """
    }
}