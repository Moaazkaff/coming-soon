pipeline{
    agent any 

    environment {
		DOCKERHUB_CREDENTIALS=credentials('dockerhub')
	}

    stages {

        stage('Docker Login') {
            steps {
              sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
            }
        }   

        stage('Build and Push Dockerfile'){
            steps{
                sh 'ansible-playbook playbook2.yml'
            }
        } 


        // stage('Delete Cluster'){
        //     steps{
        //         withCredentials([
        //             aws(
        //                 accessKeyVariable: 'AWS_ACCESS_KEY_ID', 
        //                 credentialsId: 'aws', 
        //                 secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
        //                 )
        //         ]) 
        //         {
        //             sh '''
        //                 eksctl delete cluster -n comingsoon-cluster --region us-east-1
        //             '''
        //             sleep(time: 180, unit: 'SECONDS')
        //         }
        //     }
        // }        

        stage('Create Cluster'){
            steps{
                withCredentials([
                    aws(
                        accessKeyVariable: 'AWS_ACCESS_KEY_ID', 
                        credentialsId: 'aws', 
                        secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                ]) 
                {
                    sh '''
                        eksctl create cluster -n comingsoon-cluster --region us-east-1 -m 2
                        aws eks update-kubeconfig --name comingsoon-cluster
                    '''
                }
            }
        }

        stage('Create Namespace'){
            steps{
                withCredentials([
                    aws(
                        accessKeyVariable: 'AWS_ACCESS_KEY_ID', 
                        credentialsId: 'aws', 
                        secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                ]) 
                {
                    sh '''
                        kubectl create namespace comingsoon
                    '''
                }
            }
        }
        stage('Deploy'){
            steps{
                withCredentials([
                    aws(
                        accessKeyVariable: 'AWS_ACCESS_KEY_ID', 
                        credentialsId: 'aws', 
                        secretKeyVariable: 'AWS_SECRET_ACCESS_KEY'
                        )
                ]) 
                {
                    sh '''
                        cd k8s/
                        kubectl apply -n comingsoon -f deployment.yml 
                        kubectl apply -n comingsoon -f service.yml
                    '''
                }
            }
        }
    }
}