```scala
package io.nakadi-test.client
import org.zalando.nakadi.client.utils.ClientBuilder
import org.zalando.nakadi.client.scala.Client; //In Scala package

...
...
...
  
  val client:Client = ClientBuilder()
    .withHost("nakadi-sandbox.nakadi-test.io")
    .withSecuredConnection(true) //s
    .withVerifiedSslCertificate(false) //s
    .withTokenProvider(Option(() => "YOUR TOKEN HERE")) //
    .build();
```