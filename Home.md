#### Welcome to the new Nakadi-client.

The new nakadi-client for the [new Nakadi API](https://github.com/zalando/nakadi/blob/nakadi-jvm/api/nakadi-event-bus-api.yaml), see branch `nakadi-jvm`, handles the communication for your application with the Nakadi appliance.  

---  

###### What does the current Nakadi Client already supports?
 - [x] HTTPS connection with Nakadi Appliance.
 - [x] Handles Serialization and Deserialization of Events using Java and Scala Api.
 - [x] Creation of EventTypes on Nakadi using Java and Scala Api.
 - [x] Publishing of Events using the Java and or Scala API.
 - [x] Subscription of listeners for receiving events using the **Scala** API.
 - [x] Subscription of listeners for receiving events using the **Java** API.
 - [ ] Unsubscription of listeners using the **Scala** API.
 - [ ] Unsubscription of listeners using the **Java** API.
 - [ ] Reconnect when connection is lost.
 - [ ] Parsing of Server Errors (501).
 - [ ] Auto scaling mechanism & clustering with help of the library [Partitioned](https://github.com/zalando/partitioned) library.  

---  

###### Documentation
 - [x] How To's using the **Java** API.
 - [x] How To's using the **Scala** API.
 - [ ] How To's using the [Partitioned](https://github.com/zalando/partitioned) library.  
