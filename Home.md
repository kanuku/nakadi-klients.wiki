#### Welcome to the new Nakadi-client.

The new nakadi-client, based on the [NEW API](https://github.com/zalando/nakadi/blob/nakadi-jvm/api/nakadi-event-bus-api.yaml) has been implemented to handle the communication for with the Nakadi appliance.

###### What does the current Nakadi Client already supports?
 - [x] HTTPS connection with Nakadi Appliance
 - [x] Handles Serialization and Deserialization of Events
 - [x] Creation of custom EventTypes with its own json-schema using the Java and or Scala API
 - [x] Publishing of Events using the Java and or Scala API
 - [x] Subscription of listeners for receiving events using the **Scala** API
 - [x] Subscription of listeners for receiving events using the **Java** API
 - [ ] Unsubscription of listeners using the **Scala** API
 - [ ] Unsubscription of listeners using the **Java** API
 - [ ] Restart when a exception occurs
 - [ ] Reconnect when connection is lost
 - [ ] Parsing of Server Errors in case of 501
 - [ ] Scales dynamically with help of the clustering [Partitioned](https://github.com/zalando/partitioned) library.