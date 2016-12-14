# Milestone 4

## Implemented functionalities

1. Implemented job submission to Mesos Cluster
2. Retrieve and display the final gif files from Mesos. 
3. Retrieve and resubmit previous jobs of the user

## branches
* Forecast Trigger - [Forecast-Trigger](https://github.com/airavata-courses/TeamOmega/tree/Forecast-Trigger)
* Data Ingestor - [Milestone-3-Ingestor](https://github.com/airavata-courses/TeamOmega/tree/Milestone-3-Ingestor)
* StormClustering - [Milestone-3-StormClustering](https://github.com/airavata-courses/TeamOmega/tree/Milestone-3-StormClustering)
* StormDetection - [Milestone-3-StormDetection](https://github.com/airavata-courses/TeamOmega/tree/Milestone-3-StormDetection)
* API Gateway - [development](https://github.com/airavata-courses/TeamOmega/tree/c)
* Registry - [Feature-Registry-API](https://github.com/airavata-courses/TeamOmega/tree/Feature-Registry-API)

### Mesos Cluster
Apache Mesos is an open-source cluster manager. It "provides efficient resource isolation and sharing across distributed applications, or frameworks". The software enables resource sharing in a fine-grained manner, improving cluster utilization.

### Apache - Aurora
Apache Aurora is a Mesos framework for both long-running services and cron jobs. It can scale to tens of thousands of servers, and holds many similarities to Google's Borg scheduler including its rich DSL for configuring services.

### Job Submission to Mesos:

We decided to use the Apache Thrift API to submit the jobs to the Aurora Scheduler, so we created a new Java based microservice called Forecast Trigger. The forecast_trigger receives jobs from the Storm Clustering through RabbitMQ and submits these jobs to the Aurora Scheduler.

We modified the process command to include cURL command after each process to notify the API Gateway via a GET request of the job completion status.

 `&& curl http://52.15.165.201:3000/home/proc1/room/req_no` 

Here `52.15.165.201:3000`, is the address of the API Gateway, `room` is the unique identity of the socket connection to the front-end and the `req_no` is the request number that is being processed.   

When the API Gateway receives this get request it notifies the client with the status.

After job completes successfully, we again use the cURL command to POST the gif images to the API Gateway.
 
 `curl -F "room=curr_room" -F "req_no=curr_req_no  -F "image=@Surface_multi.gif"  -F "image=@Precip_total.gif" http://52.15.165.201:3000/home/final `

On the API Gateway, after receiving this post call we append the req_no to the image name and save it. The req_no is actually UTC time in milliseconds since epoch to when the request is created, so it's guaranteed to be unique for our test scenario.

The file Surface_mutli.gif is saved as `1481738183150_Surface_multi.gif` where `1481738183150` is the request number.

The API Gateway then sends the source url of these images to the frontend `[\home\Gif_Files\1481738183150_Surface_multi.gif, \home\Gif_Files\1481738183150_Surface_multi.gif]` via the socket connection.    

### Job Resubmission and Status:

When the user selects the History, a REST Call is made to the registry to get the details of all the jobs submitted by the user. 

The details are parsed and stored in a data array and displayed as a table. When the user modifies any value, it get updated in the data array. If the user clicks on the resubmit button, the selected rows will be parsed and sent to the API_Gateway for further parsing.

![](https://www.dropbox.com/s/447z2xq1uxtz4f1/Screenshot%202016-12-14%2013.39.10.png?raw=1)

### User Job History:

A Rest API has been created to return a list of all the jobs submitted by the user.
[Live Demo](http://52.42.119.121:8080/userprocesses/a@c.bc)

Here replace a@c.bc with the username you want the information for.

#### Sample output
```
{
	"processes": [{
		"_id": 1481705155713,
		"username": "a@c.bc",
		"process": "Forecast",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:46:19 GMT 2016",
		"req_loc": "Seattle",
		"req_date": "2016\/11\/12\/KATX\/",
		"req_time": "102"
	}, {
		"_id": 1481705429796,
		"username": "a@c.bc",
		"process": "Forecast",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:50:53 GMT 2016",
		"req_loc": "Huntsville",
		"req_date": "2016\/11\/01\/KHTX\/",
		"req_time": "102"
	}]
}
```

- **process**: Last micro service that has served the request.
- **status**: Status of last running micro service for the request.
- **last_updated**: Last timestamp when the process had any change.
- **req_loc**: Requested location
- **req_date**: Requested Date
- **req_time**: Time without trailing zeros

### Get Process Information:
A REST Api has been written to get the detailed information of a given process.
(Live Demo)[http://52.42.119.121:8080/getprocessinfo/1481705155713]

Here replace 1481705155713 with the process number that you want the information for.

#### Sample Output
```
{
	"process": [{
		"_id": 585106c346e0fb00017630bf,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "DataIngestor",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:45:55 GMT 2016"
	}, {
		"_id": 585106ca46e0fb00017630c0,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "StormDetection",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:46:02 GMT 2016"
	}, {
		"_id": 585106ca46e0fb00017630c1,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "DataIngestor",
		"status": "Completed",
		"last_updated": "Wed Dec 14 08:46:02 GMT 2016"
	}, {
		"_id": 585106d146e0fb00017630c2,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "StormDetection",
		"status": "Completed",
		"last_updated": "Wed Dec 14 08:46:09 GMT 2016"
	}, {
		"_id": 585106d146e0fb00017630c3,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "StormClustering",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:46:09 GMT 2016"
	}, {
		"_id": 585106db46e0fb00017630c4,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "StormClustering",
		"status": "Completed",
		"last_updated": "Wed Dec 14 08:46:19 GMT 2016"
	}, {
		"_id": 585106db46e0fb00017630c5,
		"process_id": 1481705155713,
		"username": "a@c.bc",
		"process": "Forecast",
		"status": "Started",
		"last_updated": "Wed Dec 14 08:46:19 GMT 2016"
	}]
}
```