After creating an event-type on Nakadi, you can start publishing the events using the earlier created `EventType`.

```java
//Create an instance of your event.
MeetingsEvent event = new MeetingsEvent("2016-04-28T13:28:15+00:00", "Hackaton");

//Publish the event to nakadi
Future<Void> result =  client.publishEvent(eventTypeName, event);


result.get(); //Await completion
```