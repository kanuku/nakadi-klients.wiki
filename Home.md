#### New Nakadi Client

Welcome to the documentation page for the new nakadi-client for the [new Nakadi API](https://github.com/zalando/nakadi/blob/nakadi-jvm/api/nakadi-event-bus-api.yaml)(branch: `nakadi-jvm`). The nakadi-cllient handles the communication for your application with the Nakadi appliance. 

*The Client API is up to date with the Nakadi API [here](https://github.com/zalando/nakadi/tree/nakadi-jvm/api) commit* **7839be3**.


### [How to report an issue?](Reporting-issues)
---  

###### What does the current Nakadi Client already supports?
 - [x] HTTPS connection with Nakadi Appliance.
 - [x] Handles Serialization and Deserialization of Events using Java and Scala Api.
 - [x] Creation of EventTypes on Nakadi using Java and Scala Api.
 - [x] Publishing of Events using the Java and or Scala API.
 - [x] Subscription of listeners for receiving events using the **Scala** API.
 - [x] Subscription of listeners for receiving events using the **Java** API.
 - [x] Unsubscription of listeners using the **Scala** API.
 - [x] Unsubscription of listeners using the **Java** API.
 - [ ] Generation of `eid` field.
 - [ ] Reconnect when connection is lost.
 - [ ] Parsing of Server Errors (501).
 - [ ] Auto scaling mechanism & clustering with help of the library [Partitioned](https://github.com/zalando/partitioned) library.  
 - [ ] Document client Certificate validation.

---  

###### How to's
 - [x] Use the **Java** API.
 - [x] Use the **Scala** API.  
 - [ ] Use the [Partitioned](https://github.com/zalando/partitioned) library.
 - [ ] Use other examples.

