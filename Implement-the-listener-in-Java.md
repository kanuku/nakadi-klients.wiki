##### Receiving events
To receive events in real-time fashion, the client-api provides an interface that can be used to received streamed events from the client.
  ---
##### How does it works?
One needs to implement [this]() interface and register the instance with the client in order to receive events from the client.  

The client then handles the connection, the streaming and the parsing process for you by calling the **onReceive** method of the interface with the successfully streamed values(Events).  

If eventually an error occurs, the client will call the **onError** method of the listener with the error.

---

```java
package ....
..
import org.zalando.nakadi.client.java.Listener;
import java.util.concurrent.atomic.AtomicLong;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.zalando.nakadi.client.java.ClientError;
import org.zalando.nakadi.client.java.model.Cursor;
....
public class EventCounterListener implements Listener<MeetingsEvent> {
    private final String id;
    private AtomicLong eventCount = new AtomicLong(0);

    public EventCounterListener(String id) {
        this.id = id;
    }

    @Override
    public String getId() {
        return id;
    }

    @Override
    public void onReceive(String eventUrl, Cursor cursor, List<MeetingsEvent> events) {
        eventCount.addAndGet(events.size());
        System.out.println("#####################################");
        System.out.println("Received " + events.size());
        System.out.println(String.format("Has a total of %d events", eventCount.get()));
        System.out.println("#####################################");

    }

    @Override
    public void onError(String eventUrl, java.util.Optional<ClientError> error) {
        if (error.isPresent()) {
            ClientError clientError = error.get();
            log.error("An error occurred" + clientError.getMsg());
        }

    }
}
```