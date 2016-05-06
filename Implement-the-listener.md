

```java
package ....
..
import org.zalando.nakadi.client.java.Listener;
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
        // TODO Auto-generated method stub

    }

}
```