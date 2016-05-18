Creating a scala client is quite simple and straight forward. 
It is not necessary to use annotations except if:
 * You want to change the field name.
 * You are using annotations.


```scala
package org.zalando.nakadi.client.scala.example
import org.zalando.nakadi.client.scala.model.Event
...
...
...
case class MeetingsEvent(
              date: String, 
              topic: String
     ) extends Event

```