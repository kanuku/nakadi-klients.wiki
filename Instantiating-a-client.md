##### How to instantiate the scala Client
```scala
  val a = ClientBuilder()
    .withHost("nakadi-sandbox.nakadi-test.io")
    .withSecuredConnection(true) //s
    .withVerifiedSslCertificate(false) //s
    .withTokenProvider(ClientFactory.OAuth2Token()) //
```


##### How to instantiate the Java Client
```java
 Client client = new ClientBuilder()//
	.withHost("nakadi-sandbox.nakadi-test.io")//
	.withSecuredConnection(true) // s
	.withVerifiedSslCertificate(false) // s
	.withTokenProvider4Java(() -> token)//
	.buildJavaClient();
```