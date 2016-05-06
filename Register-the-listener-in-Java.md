```java


/**
 * Initialize our Listener
 */
Listener<MeetingsEvent> listener = new EventCounterListener("Java-Test");

// Create a cursor for partition 0 to start streaming from the beginning(get all available events).
Cursor cursor = new Cursor("0", "BEGIN");



// The name of the EventType we want to listen to.

String eventTypeName = "MeetingsEvent-example-E";



//Create a type Reference for the Jackson Object marshaller.

TypeReference<EventStreamBatch<MeetingsEvent>> typeRef = null;
typeRef =new TypeReference<EventStreamBatch<MeetingsEvent>>() {};

//Register the eventListener
java.util.concurrent.Future<Void> result = client.subscribe(eventTypeName, java.util.Optional.of(cursor), listener, typeRef);

result.get();

```