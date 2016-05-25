An `EventType` defines the schema and properties for your event, properties like name and how Nakadi should validate an event or how it should enrich its metadata fields, can be defined in a EventType.  
To create a valid event, your `EventType` needs at satisfy the next requirements:
 1. It **must** contain a `name` field for this event-type.
 1. It **must** contain a `owning_application` field, indicating the owning application.
 1. It **must** contain a `category` for this event-type.
 1. It **must** contain a `json-schema` field, matching/defining the structure of your event.
 1. It **must NOT** already exist on nakadi, because then the creation will fail.

---  
   
###### 1. Create an `EventType` for your `Event`.
```scala
...
  //Scala models resides in the scala package
import org.zalando.nakadi.client.scala.model._
...


  // Define json-schema
val schema: String = """
    { 
      'properties': 
      { 
        'date': { 'type': 'string' }, 
        'topic': { 'type': 'string'}  
      } 
    }""".replaceAll("'", "\"")


  // Create the eventType
val eventTypeSchema = new EventTypeSchema(SchemaType.JSON, schema)
val eventTypeName = "Event-example-with-0-messages"
val owner = "logistics-item-service"
val category = EventTypeCategory.UNDEFINED 
val validationStrategies = None 
val enrichmentStrategies = Nil
val partitionStrategy = PartitionStrategy.RANDOM
val partitionKeyFields = List("date", "topic")

val eventType = new EventType(eventTypeName, owner, category,
    validationStrategies, enrichmentStrategies, Some(partitionStrategy),
    Some(eventTypeSchema), None, Option(partitionKeyFields),
    None)
```
---
###### 2. Create the new EventType on Nakadi.
```scala
  
  
 // Create the EventType on Nakadi
client.createEventType(eventType)

```