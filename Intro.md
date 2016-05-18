
 - [ ] Why a nakadi-client.jar?
 - [ ] Why a nakadi-client-api.jar?   
 - [ ] How is the partitioning handled?
 - [ ] Where are the Events posted to?
 - [ ] How are the Events retrieved?
 - [ ] How is the seralization handled for both Java and Scala?
 - [ ] How is the auto-scaling handled?


---
### Receiving events
To receive events in real-time fashion, the client-api provides an interface that can be used to received streamed events from the client.
  
##### How does it works?
One needs to implement [this]() interface and register the instance with the client in order to receive events from the client.  

The client then handles the connection, the streaming and the parsing process for you by calling the **onReceive** method of the interface with the successfully streamed values(Events).  

If eventually an error occurs, the client will call the **onError** method of the listener with the error.