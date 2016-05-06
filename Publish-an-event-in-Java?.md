After creation of an event-type, as described [here](Create-an-event-type-in-Java), you can publish an event using the 

```java
//Create an instance of your event.
MeetingsEvent event = new MeetingsEvent("2016-04-28T13:28:15+00:00", "Hackaton");

//Publish the event to nakadi
Future<Void> result =  client.publishEvent(eventTypeName, event);


result.get(); //Await completion
```