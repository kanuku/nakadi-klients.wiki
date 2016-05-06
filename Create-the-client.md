```java

        /**
         * Create client
         */
        final Client client = new ClientBuilder()//
                .withHost(ClientFactory.host())//
                .withSecuredConnection(true) // s
                .withVerifiedSslCertificate(false) // s
                .withTokenProvider4Java(() -> ClientFactory.getToken())//
                .buildJavaClient();

        /**
         * Initialize our Listener
         */
        Listener<MeetingsEvent> listener = new EventCounterListener("Java-Test");
        Cursor cursor = new Cursor("153000", "BEGIN");

        String eventTypeName = "MeetingsEvent-example-E";
        TypeReference<EventStreamBatch<MeetingsEvent>> typeRef = new TypeReference<EventStreamBatch<MeetingsEvent>>() {
        };

        java.util.concurrent.Future<Void> result = client.subscribe(eventTypeName, java.util.Optional.of(cursor), listener, typeRef);

        result.get();
```

