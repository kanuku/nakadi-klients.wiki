After creating an event-type on Nakadi, you can start publishing the events using the earlier created `EventType`.

```scala
...
import scala.concurrent.Await
import scala.concurrent.duration.DurationInt
...

 // Create the event
val event = new MeetingsEvent("2016-04-28T13:28:15+00:00", "Hackaton")


// Publish it to Nakadi
val result = client.publishEvents(eventTypeName, List(events))

Await.result(result, 3.seconds)
```