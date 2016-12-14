# Milestone 4

## Implemented functionalities

1. Implemented job submission to Mesos Cluster
2. Display State information of Micro Service Progress
3. Retrieve jobs submitted by the user

### Mesos Cluster
Apache Mesos is an open-source cluster manager. It "provides efficient resource isolation and sharing across distributed applications, or frameworks". The software enables resource sharing in a fine-grained manner, improving cluster utilization.

### Apache - Aurora
Apache Aurora is a Mesos framework for both long-running services and cron jobs. It can scale to tens of thousands of servers, and holds many similarities to Google's Borg scheduler including its rich DSL for configuring services.

### Integration of Mesos Cluster
We have integrated the job submission of Mesos cluster by submitting a job to the Aurora Job Scheduler and monitor it's progress and are displaying the generated GIF file 

### Displaying Job Progress of Micro Services
The UI displays the job progress of each and every micro service by communicating with the message queues.
[Live Demo](http://52.15.165.201:3000)

![](https://www.dropbox.com/s/v9kstl0z5yovp4j/Screenshot%202016-12-14%2013.38.06.png?raw=1)
![](https://www.dropbox.com/s/chg3s1d61cuu9xn/Screenshot%202016-12-14%2013.38.26.png?raw=1)
![](https://www.dropbox.com/s/6g2qxqgaynme9ar/Screenshot%202016-12-14%2013.38.45.png?raw=1)

### User Job History:
History Tab has been created view the history.
![](https://www.dropbox.com/s/447z2xq1uxtz4f1/Screenshot%202016-12-14%2013.39.10.png?raw=1)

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