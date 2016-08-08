### Client default configurations
You can change de default values for the `receiveBufferSize` and the `retryTimeout` by adding a file `/src/main/resources/resource.conf` to the project.
```scala
akka {
  loggers = ["akka.event.slf4j.Slf4jLogger"]
  loglevel = "DEBUG"
}
nakadi.client {
     receiveBufferSize = 40960 //Size of the cache for the receiving buffer in bytes
     retryTimeout = 10 //Retry timeout(ms) in case an error occurs 
}


```


### Using spring log4j
To use a different SLF4J implementation you need to exclude the logback dependency from your dependencies.

```xml
<!-- Define the SLF4J Implementation you like -->
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-log4j2</artifactId>
   <version>${spring.boot.version}</version>
</dependency>
<!-- Exclude the logback libraries -->
<dependency>
   <artifactId>nakadi-klients</artifactId>
   <version>${nakadi.klients.version}</version>
   <exclusions>
       <exclusion>
           <artifactId>logback-core</artifactId>
           <groupId>ch.qos.logback</groupId>
       </exclusion>
       <exclusion>
           <artifactId>logback-classic</artifactId>
           <groupId>ch.qos.logback</groupId>
       </exclusion>
   </exclusions>
</dependency>

```