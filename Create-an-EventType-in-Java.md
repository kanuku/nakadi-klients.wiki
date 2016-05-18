An `EventType` defines the schema and properties for your event, properties like name and how Nakadi should validate an event or how it should enrich its metadata fields, can be defined in a EventType.  
To create a valid event, your `EventType` needs at satisfy the next requirements:
 1. It **must** contain a `name` field for this event-type.
 1. It **must** contain a `owning_application` field, indicating the owning application.
 1. It **must** contain a `category` for this event-type.
 1. It **must** contain a `json-schema` field, matching/defining the structure of your event.
 1. It **must NOT** already exist on nakadi, because then the creation will fail.



---  
   
###### 1. Create an `EventType` for your `Event`.
```java
...
//Java models resides in the Java package
import org.zalando.nakadi.client.java.enumerator.*;
import org.zalando.nakadi.client.java.model.*;
...

// Define json-schema

String schema = "{'properties':{'date':{'type':'string'},'topic':{'type':'string'}}}".replaceAll("'", "\"");


// Fill in the necessary parameters for your EventType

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



// Create the eventType

EventType eventType = new EventType(eventTypeName, owningApplication, category, validationStrategies, 
  enrichmentStrategies,  partitionStrategy,  eventTypeSchema,  dataKeyFields, partitionKeyFields,  statistics);
```
---
###### 2. Create the new EventType on Nakadi.
```java
...
//Java model resides in the Java package
import org.zalando.nakadi.client.java.Client;
...

Future<Void> result = client.createEventType(eventType);
result.get(); //Await completion
```