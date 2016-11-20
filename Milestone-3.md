# Milestone 3

## Implemented functionalities

1. RabbitMQ for load balancing and fault tolerance
2. RabbitMQ Clustering
3. Consul for Monitoring the services


## Description

### 1. RabbitMQ
It is a robust messaging system, easy to use and works for all major operating systems. We implemented RabbitMQ in our application to add load balancing and fault tolerance to our application. We implemented it in "Producer-Consumer" style where sender microservice will act as 'Producer' and there can be multiple instances who ready to receive the message. The receiver microservice is selected in round robin fashion.

![](https://www.rabbitmq.com/img/tutorials/python-two.png)

### 2. RabbitMQ Clustering
We implemented RabbitMQ clustering which was a feature of RabbitMQ. A cluster is formed between the three nodes using Consul to discover the other instances. Request passing and retrieving is visible from the RabbitMQ UI at PORT:15672.

[RabbitMQ Live Demo](http://52.15.165.201:15672) Username and Password Guest.

![Clustering using RabbitMQ](https://github.com/airavata-courses/TeamOmega/blob/development/Capture.JPG)


### 3. Consul
For ***service discovery***, ***health check***, and ***service monitoring*** we have used consul service.Consul is a distributed, highly available system. Every node that provides services to Consul runs a Consul agent. Every service will register to the consul and will provide its details. We can also check it on consul UI running on PORT: 8500.

[Consul UI Live Demo](http://52.15.165.201:8500).

![Consul Monitoring and Health Check](https://github.com/airavata-courses/TeamOmega/blob/development/Capture2.JPG)