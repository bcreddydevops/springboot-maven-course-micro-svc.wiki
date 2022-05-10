Welcome to the springboot-maven-course-micro-svc wiki!

#server1
Jenkins Server  
----------------

1.git installed
2.java 11 installed
3.apache maven installed
4.docker installed
5.jenkins installed
amazon linux2 for Jenkins and ec2 instance of type t2.medium

#server2
Sonar Server
------------
we can setup sonar using zip file or we can run sonar using docker container as well

#server-1 Jenkins

sudo yum update -y
sudo hostnamectl set-hostname jenkinsserver
sudo -i
yum install git -y  // To install git
git --version
sudo yum install java-11-amazon-corretto-headless -y  // To install java 11
java -version

//To install Apache maven 
cd /opt
wget https://dlcdn.apache.org/maven/maven-3/3.8.4/binaries/apache-maven-3.8.4-bin.tar.gz
tar -xvf apache-maven-3.8.4-bin.tar.gz
rm -rf apache-maven-3.8.4-bin.tar.gz //remove zip file
vi ~/.bashrc
add the path at the end
export PATH=$PATH:/opt/apache-maven-3.8.4/bin
source ~/.bashrc
mvn --version

// To install docker
yum install docker -y
systemctl start docker
docker --version
docker ps

//To install jenkins 
we need enable epel repo if we want to install latest versio of jenkins
sudo amazon-linux-extras install epel -y
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum upgrade -y
sudo yum install jenkins -y
sudo systemctl daemon-reload
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins

Open port 8080 on security group
cat /var/lib/jenkins/secrets/initialAdminPassword
![image](https://user-images.githubusercontent.com/93207503/156904416-9c1ba8eb-2dfd-46e5-a7cb-722ac91f3012.png)
Manage Jenkins->Global Tool Configuration ->Maven
![image](https://user-images.githubusercontent.com/93207503/156904511-516ace03-7490-4461-b366-b5c9ccddbd16.png)
Create Job 
![image](https://user-images.githubusercontent.com/93207503/156904561-72a0297f-e0a0-458e-9414-c883813d2c1b.png)
![image](https://user-images.githubusercontent.com/93207503/156904650-60da8806-319e-4d42-8f5d-c837fe21188d.png)
pipeline{
    agent any
    tools{
        maven 'maven-3.8.4'
    }
    stages{
        stage('checkout the code'){
            steps{
                git url:'https://github.com/bcreddydevops/springboot-maven-course-micro-svc.git', branch: 'master'
            }
        }
        stage('build the code'){
            steps{
                sh 'mvn clean package'
            }
        }
    }
}

#To Integrate Sonar server we need to install sonar and generate token 
connect ubuntu server
sudo apt-get update -y
we can install sonar manual or through docker
sudo apt-get install docker.io -y
sudo su
docker ps
https://hub.docker.com/_/sonarqube
sudo docker container run --name=sonarqubecontainer -p 9000:9000 --detach sonarqube:latest
![image](https://user-images.githubusercontent.com/93207503/156904791-66d31bee-fbed-4f61-9867-3155ad9495a9.png)
open port 9000 in security group for sonar
admin/admin --you can reset password
generate the jenkins sonar token and save
![image](https://user-images.githubusercontent.com/93207503/156904873-9d429d8f-2a12-4780-93d8-66adcfd88b9c.png)
we need to install sonarqube-scanner plugin for that we need to go manage jenkins-->manage jenkins-->plugins -->sonarqube-scanner 
![image](https://user-images.githubusercontent.com/93207503/156904972-340b5424-25f6-495e-870b-9863ad090b80.png)]
stage("Deploy to Sonar") {
            steps{
                withSonarQubeEnv(installationName: 'sonar-scanner', credentialsId: 'sonar-token') {
                    sh "${ tool ("sonar-scanner")}/sonar-scanner -Dsonar.projectKey=hellospringboot -Dsonar.projectName=hellospringboot -Dsonar.sourceEncoding=UTF-8 -Dsonar.sources=src"
                }
            }
        }

#we need to create a webhook in sonarqube server with jenkins url
http://54.174.35.128:8080/sonarqube-webhook/
#we need to send response from sonar back to jenkins so that jenkins can decide whether to proceed further or fail the build
Now we need to add sonar token in manage credentials 
![image](https://user-images.githubusercontent.com/93207503/156905144-e2c0e0bc-9647-4d35-912a-4b17b633d973.png)
We need to create sonar webhook  in sonarqube -->goto Administrator -->Configurations -->webhooks -->create
![image](https://user-images.githubusercontent.com/93207503/156905292-679083a6-9c9f-4b26-be5e-53cca266dcb0.png)
Now go to jenkins ->Configure System-->Sonarqube Server -->configure sonarqube server details
![image](https://user-images.githubusercontent.com/93207503/156905344-7ed73310-32d6-4b0b-a53c-f709103071d3.png)
Now you can add sonar stage in the pipeline 
stage("sonar quality check"){
            steps{
                script{
                    withSonarQubeEnv(installationName: 'sonarqube-9', credentialsId: 'jenkins-sonar-token') {
                            sh 'mvn sonar:sonar '
                    }

                    timeout(time: 1, unit: 'HOURS') {
                      def qg = waitForQualityGate()
                      if (qg.status != 'OK') {
                           error "Pipeline aborted due to quality gate failure: ${qg.status}"
                      }
                    }

                }  
            }
        }
![image](https://user-images.githubusercontent.com/93207503/156905514-e9b1b7ed-85c0-40de-ac33-5218a6c8e9e7.png)

Now you can check sonarqube webhook and project last deliver pipeline
![image](https://user-images.githubusercontent.com/93207503/156905492-64b48d12-e3c8-42ab-8144-0ed64b1cf02e.png)
![image](https://user-images.githubusercontent.com/93207503/156905498-7989c189-e758-4cf1-906a-b05894e00d79.png)
===========================
after sonar step we need to add stages for docker image build and docker image push for ecr
create iam user and store those credentials under jenkins credentials 
for this we need to install a plugin call cloudbees aws credentials plugin
![image](https://user-images.githubusercontent.com/93207503/156910418-f0ad9596-8795-480f-a87d-66592fbc68bb.png)
Now create IAM user for for ec2containerregistery full access
now you can add iam credentials using AWS Credentials 
Now add amazon ecr plugin 
![image](https://user-images.githubusercontent.com/93207503/156910456-a5ddf51f-a7eb-43ab-96e9-94ea2ce118df.png)
you need to add docker related plugins as well.
![image](https://user-images.githubusercontent.com/93207503/156910481-110ea548-43b1-4a6b-9e90-ce282d4344e5.png)
Now you can add the environment credentials 
you can create a repo on ECR you can use those details 
environment {
    registry = '137827796096.dkr.ecr.us-east-1.amazonaws.com/myrepo'
    registryCredential = 'jenkins-ecr-credentials'
    dockerImage = ''
  }
now you can add the stages
     stage('Building image') {
      steps{
        script {
          dockerImage = docker.build registry + ":$BUILD_NUMBER"
        }
      }
    }
    stage('Deploy image') {
        steps{
            script{
                docker.withRegistry("https://"+registry,"ecr:us-east-1:"+registryCredential) {
                    dockerImage.push()
                }
            }
        }
    }
![image](https://user-images.githubusercontent.com/93207503/156910534-53562f40-2864-4a63-b472-e1fa05d14898.png)
![image](https://user-images.githubusercontent.com/93207503/156910657-a2a2975f-e609-4985-8bbb-06f36ff72a8f.png)

######################################################################################
Integration with SES 
if we want to notify someone about success or failure abt this pipeline we need have email notification as well
as we are using aws stack we are going to integrate amazon SES with jenkins insteadof gmail smtp server
or in office we can integrate with outlook as well

#Go to Amazon SES -->create identity -->Email Address -->provide email address -->create
You will get a email from aws you have to accept it 
![image](https://user-images.githubusercontent.com/93207503/157137462-b2884515-029e-429c-9816-fe047aff8e59.png)
we need to create smtp credentials for amazon simple email service

Go to SES -->Dashboard -->SMTP Settings -->create smtp credentials -->create IAM user credentials -->provide any iam user name -->create 
![image](https://user-images.githubusercontent.com/93207503/157138210-358f028d-026f-4858-9060-adae2a672f7d.png)

Now we have to configure smtp credentials in jenkins 
Manage Jenkins -->configure system -->E-mail Notification-->provide the details 
![image](https://user-images.githubusercontent.com/93207503/157139406-b5a83d73-ea09-4f20-b244-a3510a93c7d4.png)
![image](https://user-images.githubusercontent.com/93207503/157139854-7d03e8d4-a443-4bf9-8837-9813e9791815.png)
![image](https://user-images.githubusercontent.com/93207503/157139984-3f54d46d-5374-43a0-9d0e-e1332a30c12b.png)
![image](https://user-images.githubusercontent.com/93207503/157140057-b6c8320d-9cfc-4679-a24f-3b888149a07d.png)
![image](https://user-images.githubusercontent.com/93207503/157140583-35f93643-abdf-4981-bd5b-940bf059d41d.png)

Now you add add post build action stage in the pipeline 
post {
        success {
            mail bcc: '', body: 'Pipeline finsihed successfully', cc: '', from: 'bcreddydevops@gmail.com', replyTo: '', subject: 'The Pipeline success', to: 'bcreddydevops@gmail.com'
        }
        failure {  
            mail bcc: '', body: 'Pipeline failed', cc: '', from: 'bcreddydevops@gmail.com', replyTo: '', subject: 'The Pipeline failed', to: 'bcreddydevops@gmail.com'
         } 
    }

Now you have to receive e mails 
![image](https://user-images.githubusercontent.com/93207503/157146574-abbb8a8e-e823-4fcd-99ab-927ec0a2615b.png)
![image](https://user-images.githubusercontent.com/93207503/157146636-e9bfd43d-b118-43ca-9be0-5e55fe163e0a.png)

If you not receive mails inbox check in spam folder 











