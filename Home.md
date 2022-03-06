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
sudo yum upgrade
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




