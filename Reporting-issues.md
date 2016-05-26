You would like to report an issue that you found when using the client?
Please provide the following information when available:  
 1. `Client version` version: 2.0.0-pre-alpha.1
 1. `Environment`, **not the url*, just the name: sandboxed, release, live, local.   
 1. `Description` of the problem.
 1. The `Event-type` json payload.
 1. The `Event` json payload you were trying to publish(if available), see the logs.
 1. The `Error` message it self.

Copy the [template](#Template).  

### **Example:**  

**Client version**: 2.0.0-pre-alpha.1  

**Environment**: local docker image

**Description**: Houston i have a problem!


**Event-type**:  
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

**Event**:  
```json
[{"date":"2016-04-28T13:28:15+00:00","topic":"Hackaton165"}]

```

**Error**:
```
{"type":"http://httpstatus.es/409","title":"Conflict","status":409,"detail":"EventType Example-unique-million-messages already exists."}%
```


---
##### Template
```
**Environment**
local docker image

**Description**  
Houston i have a problem!


**Event-type**  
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


**Event**  

[{"date":"2016-04-28T13:28:15+00:00","topic":"Hackaton165"}]


**Error**

{"type":"http://httpstatus.es/409","title":"Conflict","status":409,"detail":"EventType Example-unique-million-messages already exists."}%

```