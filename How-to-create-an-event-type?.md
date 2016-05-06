###### 1. Create the event Model
```java
public class MeetingsEvent implements Event {
		private final String date;
		private final String topic;

		public MeetingsEvent(String date, String topic) {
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
String eventTypeName = "MeetingsEvent-example-A";
String owningApplication = "team-laas";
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
