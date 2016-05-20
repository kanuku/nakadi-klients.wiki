```java
package...

import org.zalando.nakadi.client.java.Client;
import org.zalando.nakadi.client.java.StreamParameters;
import org.zalando.nakadi.client.java.model.Cursor;
import org.zalando.nakadi.client.java.model.EventStreamBatch;
import com.fasterxml.jackson.core.type.TypeReference;
..

//Initialize client
final Client client = ....


//Initialize our Listener
Listener<MeetingsEvent> listener = new EventCounterListener("Java-Test");

// Create a cursor for partition 0 to start streaming from the beginning(get all available events).
		StreamParameters params = new StreamParameters(
				Optional.of(new Cursor("0", "BEGIN")),
				Optional.empty(),//batchLimit,
				Optional.empty(),//streamLimit,
				Optional.empty(),//batchFlushTimeout,
				Optional.empty(),//streamTimeout,
				Optional.empty(),//streamKeepAliveLimit,
				Optional.empty()//flowId
				);



// The name of the EventType we want to listen to.

String eventTypeName = "MeetingsEvent-example-E";



//Create a type Reference for the Jackson Object marshaller.

TypeReference<EventStreamBatch<MeetingsEvent>> typeRef = null;
typeRef =new TypeReference<EventStreamBatch<MeetingsEvent>>() {};

//Register the eventListener
java.util.concurrent.Future<Void> result = client.subscribe(eventTypeName, params, listener, typeRef);

result.get();

```