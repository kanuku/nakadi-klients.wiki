#### How to use this library?

###### How to instantiate the Scala Client
```scala
package io.nakadi-test.client
import org.zalando.nakadi.client.ClientBuilder
...
...
...
  val a = ClientBuilder()
    .withHost("nakadi-sandbox.nakadi-test.io")
    .withSecuredConnection(true) //s
    .withVerifiedSslCertificate(false) //s
    .withTokenProvider(ClientFactory.OAuth2Token()) //
```


###### How to instantiate the Java Client
```java
package io.nakadi-test.client;
import org.zalando.nakadi.client.ClientBuilder;
...
...
...
 Client client = new ClientBuilder()//
	.withHost("nakadi-sandbox.nakadi-test.io")//
	.withSecuredConnection(true) // s
	.withVerifiedSslCertificate(false) // s
	.withTokenProvider4Java(() -> token)//
	.buildJavaClient();
```