
 - [ ] Why a nakadi-client.jar?
 - [ ] Why a nakadi-client-api.jar?   
 - [ ] How can we receive events with partitions?
 - [ ] Where are the Events posted to?
 - [ ] How are the Events retrieved?
 - [ ] How is the seralization handled for both Java and Scala?
 - [ ] How does the auto-scaling work?


---
### Receiving events
Receiving events with the nakadi client is easy. One needs to implement a Listener and subscribe the listener to a certain event-type. By subscribing to an event-type, the nakadi-client connects to the Nakadi appliance and starts stream events from it. Those events are then passed to the registered listener.
  
##### How does it works?
One needs to implement [this]() interface and register the instance with the client in order to receive events from the client.  

The client then handles the connection, the streaming and the parsing process for you by calling the **onReceive** method of the interface with the successfully streamed values(Events).  

If eventually an error occurs, the client will call the **onError** method of the listener with the error.