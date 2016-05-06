The default serializer in the client makes use of Jackson for serialization and deserialization.
If you want to use the default serialization logic, then you need to use the Jackson annotation on your Event constructor:
* Annotate the constructor with the Jackson `@JsonCreater`. 
* Annotate each constructor parameter with `@JsonProperty`.
  
  ---  
  
###### Create your `Event` Model
```java
import org.zalando.nakadi.client.java.model.Event;

import com.fasterxml.jackson.annotation.JsonCreator;
import com.fasterxml.jackson.annotation.JsonProperty;

public class MeetingsEvent implements Event {
    private final String date;
    private final String topic;

    @JsonCreator
    public MeetingsEvent(@JsonProperty("date") String date, 
                        @JsonProperty("topic") String topic) {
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
  
