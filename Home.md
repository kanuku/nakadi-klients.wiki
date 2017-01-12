#### New Nakadi Client
Welcome to the documentation page for the new nakadi-client for the [new Nakadi API](https://github.com/zalando/nakadi/blob/nakadi-jvm/api/nakadi-event-bus-api.yaml). 
##### The present `Nakadi-klient` API has reached a stable state. Changes and features are only accepted if they don't break the current API (backward-compatible).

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
 - [x] Auto-reconnect when connection is broken/lost.
 - [X] Keeps track of received and successfully handled (by listener) cursors(In-memory).
 - [ ] Parsing of Server Errors (501).
 - [ ] Document client Certificate validation.

--- 

