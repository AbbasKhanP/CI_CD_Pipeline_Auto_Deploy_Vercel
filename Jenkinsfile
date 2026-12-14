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

stage('deploy to ec2') {
    steps {
        echo 'deploying to ec2'

        sh '''
            sudo mkdir -p /var/www/nextjs-app

            sudo chown -R jenkins:jenkins /var/www/nextjs-app

            rsync -av --delete \
                --exclude='.git' \
                --exclude='node_modules' \
                ./ /var/www/nextjs-app/
        '''
    }
}
