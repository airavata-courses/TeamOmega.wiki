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
  - Load Balancing
      - Amazon Elastic Load Balancer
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
The Storm Detection service gets the URL data from the API gateway and is triggered. It will output a kml file as zip file  back to API Gateway and make entry to the registry. 
##Storm Clustering:
The Storm Clustering service will get the kml file as input from API Gateway and computes an output in the form of a kml zip file. The output is sent back to API Gateway and an entry is made to registry.
##Forecast Trigger:
A mock service that makes the decision to run forecasts or not.
##Run Weather Forecast:
A mock service that randomly gives the weather forecast based on a small logic written in java script.
##Steps to run Milestone-1:
Visit https://github.com/airavata-courses/TeamOmega.
The deployment branch contains router,front-end and data ingestor along with the scripts. Remaining micro services are pushed in a separate branch along with their own installation scripts. Excecute accordingly.
###Ports for micro-services
 * API gateway :3000
 * Data Ingestor: 4000
 * Registry:4567
 * Storm Detection: 5678
 * Storm Clustering:5789

