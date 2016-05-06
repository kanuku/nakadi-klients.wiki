```java
package ....
...
import org.zalando.nakadi.client.utils.ClientBuilder;
...


final Client client = new ClientBuilder()//
        .withHost(ClientFactory.host("nakadi.host.de"))//
        .withSecuredConnection(true) // s
        .withVerifiedSslCertificate(true) // You need to import the certificate
        .withTokenProvider4Java(() -> ClientFactory.getToken())//
        .buildJavaClient();

logger.debug(client.getEventTypes().size())
```

