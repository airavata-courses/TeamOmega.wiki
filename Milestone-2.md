## List of changes

* Security :
 - Auth0

* Fully Asynchronous Architecture

* Multithreading for configurable wait times

* Multilevel Testing
 - Unit Testing : 
    - Python 
    - mocha and chai for nodejs
 - API level Testing :
    - Amazon Ec2 instance
 - Capacity Testing :
    - jMeter

* Containerization
  - Docker


## Description
### Security
 * Authentication : The user is asked to enter his credentials and the Auth0 let him connect through any application (Google or Custom login credentials). Open ID is the default protocol used between Auth0 and applications.

![](https://github.com/sagarkrkv/Omega-Dem/blob/master/d1.PNG)

 * Authorization : The user will be asked to provide his credentials only once.The user can request for any number of microservices at given time ,provided he is logged in that session.

  ![]( https://github.com/sagarkrkv/Omega-Dem/blob/master/d2.PNG)

##Fully Asynchronous Architecture

Converted the entire architecture to fully asynchronous mode using guidelines from [Oracle Docs on Async Webservices](http://docs.oracle.com/cd/E14571_01/web.1111/e15184/asynch.htm#WSCPT142). The complete details of the implementation can be found at [Asynchronous Architecture](https://github.com/airavata-courses/TeamOmega/wiki/Asynchronous-Architecture).

##Multithreading for configurable wait times

Every request received by the microservices is added to a new thread and made to sleep for a configurable amount of time(presently 10s). After the thread wakes up and the request is processed, and the response is posted to API Gateway through a REST call.


## Multi-level Testing
  * Unit test cases are written for each microservice.
  * Component Testing: In API gateway test cases are written using mocha and chai in nodeJS. The API gateway checks if the desired output is delivered for given input.This testing framework allows automating the testing for all the micro-services.
  * API level testing is done by accessing the output on the console. 
  * Capacity testing is done using jMeter where we check the default browser Connectivity settings, before executing scripts

## Plots for Capacity Tests
The plots can be found in this [Capacity Tests](https://github.com/airavata-courses/TeamOmega/wiki/Capacity-Tests) page.

##Containerization
 Each microservice is containerized by including the application and all the required dependencies.
All the dockerized services are integrated using Travis CI.
![](https://github.com/sagarkrkv/Omega-Dem/blob/master/d3.jpg)



