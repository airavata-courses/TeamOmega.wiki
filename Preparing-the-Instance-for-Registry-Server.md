#Preparing the EC2 Instance for Registry Server:

## Registry Server

The registry server api is built using Maven and Java Spark Frameworks along with Lombok. Below are the prerequisites for the server.

### Pre-requisites
- Java JDK 1.8
- Maven 3.3.9
- Mongo DB

### Installing Maven on Amazon Linux
Maven runs with JDK version 1.7 by default. So in order to make it work on 1.8 the following steps need to be done.

```
#Install Maven
sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven
mvn --version

#Install Java 1.8
sudo yum install java-1.8.0-openjdk-headless.x86_64
sudo yum install java-1.8.0-openjdk-devel.x86_64
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

After selecting the `update-alternatives` you will be asked to select the version of java and javac to be used as default. Select 1.8 version for both of them.


### Installing MongoDB on Amazon Linux.
Also the database to store the logs is MongoDB. To install the same, follow the below steps.

`sudo nano /etc/yum.repos.d/mongodb-org-3.0.repo`

Copy the below content in to the file and save it.

```
[mongodb-org-3.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2013.03/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1
```

Now run the below commands:
```
sudo yum install -y mongodb-org

sudo service mongod start
```
