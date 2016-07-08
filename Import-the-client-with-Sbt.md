You can import the client by defining the client as a dependencies for your project:

```scala
libraryDependencies += "org.zalando.nakadi.client" % "nakadi-klients" % "*version*" 
libraryDependencies += "com.fasterxml.jackson.core" % "jackson-databind" % "2.7.3" 
libraryDependencies += "com.fasterxml.jackson.core" % "jackson-core" % "2.7.3" 
libraryDependencies += "org.slf4j"                  % "slf4j-api"    % "1.7.21"
libraryDependencies += "ch.qos.logback"             % "logback-classic" % "1.1.7"
libraryDependencies += "ch.qos.logback"             % "logback-core" % "1.1.7"
```

Choose the latest ****version**** from [here](https://github.com/zalando/nakadi-klients/releases/).