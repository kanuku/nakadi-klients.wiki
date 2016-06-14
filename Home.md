#### New Nakadi Client
Welcome to the documentation page for the new nakadi-client for the [new Nakadi API](https://github.com/zalando/nakadi/blob/nakadi-jvm/api/nakadi-event-bus-api.yaml)(branch: `nakadi-jvm`). 
##### The present `Nakadi-klient` API is in draft state and is subject to change.

#### [How to report an issue?](Reporting-issues)
---  

###### What does the current Nakadi Client already supports?
 - [x] Handles Serialization and Deserialization of Events using Java and Scala Api.
 - [x] Creation of EventTypes on Nakadi using Java and Scala Api.
 - [x] Publishing of Events using the Java and or Scala API.
 - [x] Subscription of listeners for receiving events using the **Scala** API.
 - [x] Subscription of listeners for receiving events using the **Java** API.
 - [x] Unsubscription of listeners using the **Scala** API.
 - [x] Unsubscription of listeners using the **Java** API.
 - [ ] Generation of `eid` field.
 - [x] Auto-reconnect when connection is broken/lost.
 - [X] Keeps track of received and successfully handled (by listener) cursors(In-memory).
 - [ ] Add the `X-Flow-id` to each request.
 - [ ] Parsing of Server Errors (501).
 - [ ] Auto scaling mechanism & clustering with help of the library [Partitioned](https://github.com/zalando/partitioned) library.  
 - [ ] Document client Certificate validation.

---  

###### How to's
 - [x] Use the **Java** API.
 - [x] Use the **Scala** API.  
 - [ ] Use the [Partitioned](https://github.com/zalando/partitioned) library.
 - [ ] Use other examples.

