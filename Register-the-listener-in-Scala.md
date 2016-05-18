´´´scala

 /**
   * Initialize our Listener
   */
  val listener = new EventCounterListener("Test")

  /**
   * Create the Parameters with the cursor.
   */

  val cursor = Cursor("153000", "BEGIN")

  val parameters = new StreamParameters(
    cursor =  Some(cursor) //
    , batchLimit = Some(200) //  Maximum number of `Event`s in each chunk (and therefore per partition) of the stream.  
//    , streamLimit = Some(2) // Maximum number of `Event`s to stream (over all partitions being streamed in this
    //connection).
//    , batchFlushTimeout = Some(5) // Maximum time in seconds to wait for the flushing of each chunk (per partition).
    //        ,streamKeepAliveLimit=Some(4)
//    , streamTimeout = Some(30)
    )

  /**
   * Create TypeReference for the JacksonObjectMapper
   */

  implicit def typeRef: TypeReference[EventStreamBatch[MeetingsEvent]] = new TypeReference[EventStreamBatch[MeetingsEvent]] {}
  import org.zalando.nakadi.client.scala.model.JacksonJsonMarshaller._

  val eventTypeName = "MeetingsEvent-example-E"
  val result = client.subscribe(eventTypeName, parameters, listener)
´´´