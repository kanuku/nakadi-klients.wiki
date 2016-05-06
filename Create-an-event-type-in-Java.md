An `EventType` defines the schema and properties for your event, like how nakadi should validate it and enrich its medata fields.  
Your `EventType` needs to satisfy at least the next three requirements:
 1. The `name` of this event-type, which will be also the resource URL for your events of this event-type.
 1. The `owning_application` indicating the owning application of this event-type.
 1. The `category` of this event-type.
 1. The json-schema, defining the structure of your event.



