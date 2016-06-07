```scala

....
import java.util.concurrent.atomic.AtomicLong
import org.slf4j.LoggerFactory
import org.zalando.nakadi.client.scala.ClientError
import org.zalando.nakadi.client.scala.Listener
import org.zalando.nakadi.client.scala.model.Cursor
import com.typesafe.scalalogging.Logger
import EventCreationExample.MeetingsEvent
...

class EventCounterListener(val id: String) extends Listener[MeetingsEvent] {
   val log = Logger(LoggerFactory.getLogger(this.getClass))
  private var eventCount: AtomicLong = new AtomicLong(0);

  def onError(sourceUrl: String, error: Option[ClientError]): Unit = {
    println("Error %s %s".format(sourceUrl,error))
  }

  def onReceive(sourceUrl: String, cursor: Cursor, events: Seq[MeetingsEvent]): Unit = {
    eventCount.addAndGet(events.size.toLong)
    log.info("#####################################")
    log.info(s"Received " + events.size.toLong)
    log.info(s"Has a total of $eventCount events")
    log.info("#####################################")

  }
  def onSubscribed(endpoint: String, cursor: Option[Cursor]): Unit = {
    log.info("########## onSubscribed ############")
    log.info(s"Endpoint $endpoint")
    log.info(s"Cursor $cursor")
    log.info("#####################################")

  }
}

```




