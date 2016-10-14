- Microservices
- Continuous Integration and Deployment
  - Continuous Integration: Travis-CI
  - Continuous Deployment: Amazon Codedeploy
- APIs: REST
- Sample Web Interface
- Tools & Technologies
  - Programming languages
    - UI 
      - React js
    - Server Components
      - Python (Flask)
      - Java (Spark, Jersey, Jax-RS)
      - Node js (Express)
  - Amazon EC2
      - Amazon Linux
  - Database
      - MongoDB

##Description
##API Gateway:
A login form appears first to the user. Once the user enters details the API gateway sends the call first micro service. Eventually the API gateway is the main controller and sends calls to all other micro services.
##Data Ingestor:
The data (station code, time and date) from the form is collected by the data ingestor and outputs an URL in the form-https//aws.amazon.com/noaabigdata/nexrad/Year/Month/Day/NEXRADStation/filename
##Registry:
All logs (requests, responses and times) are saved in the MongoDB (database).
##Storm Detection:
The Storm Detection service gets the URL data from the API gateway and is triggered. It will output a kmz file back to API Gateway and make entry to the registry. 
##Storm Clustering:
The Storm Clustering service will get the kml file as input from API Gateway and computes an output in the form of a kmz file. The output is sent back to API Gateway and an entry is made to registry.
##Forecast Trigger:
A mock service that makes the decision to run forecasts or not.
##Run Weather Forecast:
A mock service that randomly gives the weather forecast based on a small logic written in javascript.

A [Demo Instance](http://52.43.210.8:3000/) can be accessed at 52.43.210.8:3000.

##Steps to run Milestone-1:
Visit https://github.com/airavata-courses/TeamOmega.
###Branches
 * Milestone-1-Registry (Contains Registry Service)
 * Milestone-1-StormClustering (Contains Storm Clustering Service)
 * Milestone-1-StormDetection (Contains Storm Detection Service)
 * Milestone-1-Middleware (Contains Data Ingestor, Router and Front-end) 

All the branches have Continuous Integration settings specified in travis.yml files and CodeDeploy settings in appspec.yml files. 

The Registry is deployed to a separate instance and the rest of the services are deployed to a single instance. After all the services are deployed, the weather prediction service can be accessed at port 3000 of the main instance.


###Ports for micro-services
 * API gateway :3000
 * Data Ingestor: 4000
 * Registry:4567
 * Storm Detection: 5678
 * Storm Clustering:5789

