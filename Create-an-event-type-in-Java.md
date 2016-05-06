An `EventType` defines the schema and properties for your event, like how nakadi should validate it and enrich its medata fields.  
To create a valid event, your `EventType` needs at satisfy the next requirements:
 1. It **must** contain a `name` field for this event-type.
 1. It **must** contain a `owning_application` field, indicating the owning application of this event-type.
 1. It **must** contain a `category` for this event-type.
 1. It **must** contain a `json-schema` field, matching/defining the structure of your event.
 1. It **must not** already exist on nakadi, because then the creation will fail.



