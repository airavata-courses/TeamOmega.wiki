# Milestone 2
* Security :
 Auth0
* Multilevel Testing
 - Unit Testing : 
    - Python 
    - mocha and chai for nodejs
 - API level Testing :
    - Amazon Ec2 instance
 - Capacity Testing :
    - jMeter

* Containerization
  Docker

## Description
### Security
 * Authentication : The user is asked to enter his credentials and the Auth0 let him connect through any application (Google or Custom login credentials). Open ID is the default protocol used between Auth0 and applications.

![](https://iu.box.com/s/g1zeddb5jlxwil0cxzr9diqlhykukii0)

 * Authorization : The user will be asked to provide his credentials only once.The user can request for any number of microservices at given time ,provided he is logged in that session.

  ![](https://iu.box.com/s/kas6op55ahdu57eh65jx92oreccbgjcb)



## Mutlilevel Testing
  * Unit test cases are written for each miroservice.
  * Component Testing: In API gateway test cases are written using mocha and chai in nodejs. The API gateway checks if the desired output is delivered for given input.This testing framework allows automating the testing for all the micro-services.
  * API level testing is done by accessing the output on console. We
  * Capacity testing is done using jMeter where we check the default browser Connectivity settings, before executing scripts

## Plots for Capacity Tests

##Containerization
 Each microservice is containerized by including the application and all the required dependencies.
All the dockerized services are integrated using Travis CI.
![](https://iu.box.com/s/klx4msqvljqkkf2i2sbprxepe8tnsqgn)

