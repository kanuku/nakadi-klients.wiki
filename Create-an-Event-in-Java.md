#### Create an Event in Java
Before being able to publish your events to nakadi, your `Event` needs to satisfy the next requirements:

1. Extend one of the three possible `Event` interfaces.
 1. `org.zalando.nakadi.client.java.model.Event`
 1. `org.zalando.nakadi.client.java.model.DataChangeEvent`
 1. `org.zalando.nakadi.client.java.model.BusinessEvent`  

1. Create an `EventType` for your `Event` with:
 1. The `name` of this event-type, which will be also the resource URL for your events of this event-type.
 1. The `owning_application` indicating the owning application of this event-type.
 1. The `category` of this event-type.
 1. The json-schema, defining the structure of your event.

###### 1. Create the event Model
```java
import org.zalando.nakadi.client.java.model.Event;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;

public class MeetingsEvent  implements Event {
    private final String date;
    private final String topic;

    @JsonCreator
    public MeetingsEvent(@JsonProperty("date") String date, @JsonProperty("topic") String topic) {
        this.date = date;
        this.topic = topic;
    }

    public String getDate() {
        return date;
    }

    public String getTopic() {
        return topic;
    }

}
```
###### 2. Define the Json schema
```java
String schema = " { 'properties': { 'date': { 'type': 'string' }, 'topic': { 'type': 'string'} } }".replaceAll("'", "\"");
```

###### 3. Define the EventType for Nakadi
```java
...
//Java models resides in the Java package
import org.zalando.nakadi.client.java.enumerator.*;
import org.zalando.nakadi.client.java.model.*;
...
// Create an event
//We need to create an eventType(a topic), where listeners can subscribe to, to get our published events.
String eventTypeName = "DE.ZALANDO.LOGISTICS.MASS.ITEM-SERVICE.ITEM-CREATION";
String owningApplication = "logistics-item-service";
EventTypeCategory category = EventTypeCategory.UNDEFINED;
List<EventValidationStrategy> validationStrategies = Lists.newArrayList(EventValidationStrategy.NONE);
List<EventEnrichmentStrategy> enrichmentStrategies = Lists.newArrayList();
PartitionStrategy partitionStrategy = PartitionStrategy.RANDOM;


EventTypeSchema eventTypeSchema = new EventTypeSchema(SchemaType.JSON, schema)
List<String> dataKeyFields = null;
List<String> partitionKeyFields = Lists.newArrayList("date", "topic");
EventTypeStatistics statistics = null;


EventType eventType = new EventType(eventTypeName, owningApplication, category, validationStrategies, 
  enrichmentStrategies,  partitionStrategy,  eventTypeSchema,  dataKeyFields, partitionKeyFields,  statistics);
```

###### 4. Create the EventType on Nakadi
```java
...
//Java model resides in the Java package
import org.zalando.nakadi.client.java.Client;
...

Future<Void> result = client.createEventType(eventType);
result.get(); //Await completion
```