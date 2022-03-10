vi login-to-ecr-and-run-container.yml

---
- hosts: dev-servers
  tasks:
    - name: login to ecr
      command: aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 137827796096.dkr.ecr.us-east-1.amazonaws.com

--------------
we need to take the ecr image and make sure it gets deployed on eks cluster on aws

Now we are setup eksctl setup

we need to create role ec2 ->administator access -->ec2 role foe eks cluster 
now add to jenkins server

now install eksctl
latest version
google aws eksctl
setup the cluster 

now open the jenkins
manage jenkins -->manage plugins-->kubenetes related plugins

create job -->jenkins -->jenkins->eks-multiple-environment

environment
dev
please select environment where you want to deploy

aws_region
us-east-1
please select the environment where you want to deploy

agent any
environment{
environment = "${params.environment}"
eks_cluster_name = "eks-${environment}"
artificats_dir = "${env.WORKSPACE}/artifacts"
aws_region = "${params.aws_region}"
job_root_dir = "${env.WORKSPACE}"
}
}

stages {
stage('Initialize workspace'){
steps{
//make sure the directory is clean
dir("${artficats_dir}") {
   deleteDir()
}
sh(script: "mkdir -p ${artifact_dir}", label: create artifacts directory'}
}
}


in order to connect to the k8s cluster we need to have kubeconfig file with us
aws cli has give a command to get the kubeconfig file by passing cluster namd and region


aws eks update-kubeconfig --name eks-dev --region us-east-1


we create a shell script and shell script will accept cluster name and region as a sinput and write kubeconfig file to tartiacts folder in the workspace

cp kubectl /usr/bin

8080/course-svc/getAllDevopsTools


===========
pipeline {

    // Use stash and unstash if removing this
    agent any

    environment {
    environment = "${params.environment}" 
    eks_cluster_name = "${params.eks-cluster_name}" 
    artifacts_dir = "${env.WORKSPACE}/artifacts"
    aws_region = "${params.aws_region}"
    job_root_dir="${env.WORKSPACE}"
    }
    
 
    stages {

    stage('Initialize workspace') {
        steps {
        // Make sure the directory is clean
        dir("${artifacts_dir}") {
            deleteDir()
        }
        sh(script: "mkdir -p ${artifacts_dir}", label: 'Create artifacts directory')
        }
    }
    
    stage("SCM"){
            steps{
                checkout([$class: 'GitSCM', 
                	branches: [[name: '*/main']], doGenerateSubmoduleConfigurations: false, 
                	extensions: [], 
                	submoduleCfg: [], 
                	userRemoteConfigs: [[url: 'https://github.com/bcreddydevops/springboot-maven-course-micro-svc.git, branch: 'master'']]])
            }
        }


    stage('Generate kubeconfig for the cluster') {
        steps {
        script {
            env.KUBECONFIG = "${artifacts_dir}/${eks_cluster_name}-kubeconfig"
            sh 'chmod +x ${WORKSPACE}/generate_kubeconfig_eks.sh'
        }
        sh(script: '${WORKSPACE}/generate_kubeconfig_eks.sh', label: 'Generate kubeconfig file')
        }
    }
    
    stage('Get the cluster details') {
        steps {
        script {
            sh '''kubectl apply -f springboot-deployment-ecr.yml 
                  kubectl apply -f springboot-service.yaml
                  kubectl get all
                '''
        }
        }
    }
    }
    post {
	    cleanup {
	          cleanWs(cleanWhenFailure: false)
	    }
    }
}