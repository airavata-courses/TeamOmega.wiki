# Implementing Fully Asynchronous Architecture


## Communication between Frontend Client and Server

The main issue with implementing an asynchronous architecture is that server cannot send data to the client without a request from the client.
This issue can be overcome by only two methods
* Client polling server at regular intervals
* Implementing a two-way channel between client and server using WebSockets

Choosing the first method may create a lot of overhead on the server, and if a response is received by the server just after a poll request from the client, the response has to wait until the next poll request from the client.

So we decided to implement [Socket.io](http://socket.io/) a popular open-source implementation of the WebSockets protocol, to enable real-time bidirectional event-based communication between the server and client.
  
![Socket Architecture](https://iu.box.com/shared/static/uo8fljgdl6lpqzbso5d0vxebmaswrj4a.png)

We are generating a unique value for each client called room, which is a combination of their email id followed by random 15 character string that is generated for each session. 

`xyz@xyz.com-7257ed775cad24ca`

On the server, the socket connection of the client will be added to this room. 

![Async Architecture](https://iu.box.com/shared/static/v1ik977cbk9hzjo6engiourh0frl5h4e.png)

## Communication between Server and Microservices:

Asynchronous communication between API gateway and microservices is relatively simple. The microservice after receiving a request from gateway adds it to its queue and sends a message back indicating its status and the connection between them is closed.

After the processing is done, the microservice posts its response to  the server using a REST call.The server upon receiving this information checks if the data needs to be further processed by another microservice, and repeats the same process. 

The room information of the frontend client is embedded in every request, so the API gateway after receiving requests from the microservices posts an update to the frontend using the appropriate socket rooms.
 
![Web Async Architecture](https://iu.box.com/shared/static/y2u4g660cvsa4jjk7vy0zs5rt0tzq4ru.gif)
[Image Source](http://docs.oracle.com/cd/E14571_01/web.1111/e15184/asynch.htm#WSCPT136)
