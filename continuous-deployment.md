for continuous deployment
cd process from the jenkins machine we need to deploy the container to the corresponding environment related server
we need to install ansible on the jenkins server
and we need to setup ssh connection between jenkins server and dev environment server
#Create Dev environment server
sudo apt-get update -y

Goto Jenkins server install Ansible on Jenkins machine
sudo amazon-linux-extras install ansible2 -y
ansible --version
generate the ssh keys and copy the cd server
[root@ip-172-31-83-59 ~]# ssh-keygen
now copy the public key and paste the cd server authorized keys
[root@ip-172-31-83-59 ~]# cat /root/.ssh/id_rsa.pub
paste into authorized keys of jenkins public key
shift +$  //end of line 
![image](https://user-images.githubusercontent.com/93207503/157355738-197e3c7c-1bcb-4e74-a990-3b883ad0416b.png)
![image](https://user-images.githubusercontent.com/93207503/157355784-ec2ad0f3-e3ca-4c12-80ae-ae208714159b.png)
Now you can try to ssh from jenkins server to dev server
[root@ip-172-31-83-59 ~]# ssh root@54.90.96.129
you should able to login from jenkins to cd server
we need use ansible module to create docker container on cd-dev-server
for that we need to create a inventory 
path 
vi /etc/ansible/hosts
add this into 
[dev-servers]
54.90.96.129
now check the connectivity 
ansible -m ping dev-servers
![image](https://user-images.githubusercontent.com/93207503/157356811-0c4e2179-6751-4393-8894-cda8bc717c68.png)
https://docs.ansible.com/ansible/2.5/modules/docker_container_module.html
To Run docker container module on ansible we need to install pyton ansible server
apt-get install python
python -V
apt install python3-pip
pip install docker-py
apt  install docker.io -y
docker --version

Now create create a role ec2containerregistry and attach to dev_server
select Dev server ->actions->modify iam -->attach and save
1.first we need to login to amazon ecr repo
2.then we need to create a container



