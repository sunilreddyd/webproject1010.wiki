RHEL/Amazon Linux: ec2-user  
Ubuntu: ubuntu  
Centos: centos


ec2-34-204-79-82.compute-1.amazonaws.com
22
webkey123.pem
Default User is: ec2-user

- Maven Integration  
- Junit Realtime test reporter  
- Cobertura

sudo yum -y install java-1.8.0-openjdk.x86_64
   61  sudo yum -y remove java-1.7.0-openjdk
   62  sudo wget -O /etc/yum.repos.d/jenkins.repo
   63  sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat-stable/jenkins.repo
   64  sudo  rpm --import http://pkg.jenkins-ci.org/redhat-stable/jenkins-ci.org.key
   65  sudo yum install -y  jenkins
   66  sudo systemctl start jenkins
   67  sudo service jenkins start
   68  sudo chkconfig jenkins on
   69  sudo chkconfig jenkins status
   70  sudo service jenkins status
   71  ipconfig
   72  sude cat /var/lib/jenkins/secrets/initialAdminPassword
   73  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   74  which git
   75  which ssh
   76  which bash
   77  history
