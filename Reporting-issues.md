You would like to report an issue that you found when using the client?
Please provide the following information when available:  
 1. Description
 1. The `event-type` json payload.  
 1. The `Event` json payload you are trying to publish. This should be available in the logs.  
 1. The `environment` you are trying to use, *not the url, just the name* (sandboxed, release, live)  
  * Version of the docker image, it it is the local one.
 1. The `Error` message it self.  

**EXAMPLE:**
---
**Description**  
Houston i have a problem!

---
**Event-type**  
```json
{
  "name": "Example-unique-million-messages",
  "owning_application": "app",
  "category": "undefined",
  "enrichment_strategies": [],
  "partition_strategy": "random",
  "partition_key_fields": [
    "date",
    "topic"
  ],
  "schema": {
    "type": "json_schema",
    "schema": "\n    { \n      \"properties\": \n      { \n        \"date\": { \"type\": \"string\" }, \n        \"topic\": { \"type\": \"string\"}  \n      } \n    }"
  },
  "default_statistic": null
}
```  

**Event**  
```json
[{"date":"2016-04-28T13:28:15+00:00","topic":"Hackaton165"}]

```