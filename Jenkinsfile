pipeline {

agent any

stages {

stage('Clone Code'){
steps{
echo "Code fetched from GitHub"
}
}

stage('Docker Build'){
steps{
sh 'docker build -t abhishek12311213/cicd-demo:v1 .'
}
}

stage('Push Docker Hub'){
steps{
sh 'docker push abhishek12311213/cicd-demo:v1'
}
}


stage('Docker Swarm Deploy'){
steps{
sh '''
docker service update \
--image abhishek12311213/cicd-demo:v1 \
cicd-web || \
docker service create \
--name cicd-web \
--replicas 3 \
-p 8081:80 \
abhishek12311213/cicd-demo:v1
'''
}
}

}

}
