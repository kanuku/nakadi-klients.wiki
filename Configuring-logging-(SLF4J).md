### Using spring log4j
```xml
<!-- Logging -->
<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-log4j2</artifactId>
   <version>${spring.boot.version}</version>
</dependency>
<!-- Nakadi -->
<dependency>
   <artifactId>nakadi-klients</artifactId>
   <version>${nakadi.klients.version}</version>
   <exclusions>
       <!--<exclusion>-->
           <!--<artifactId>logback-core</artifactId>-->
           <!--<groupId>ch.qos.logback</groupId>-->
       <!--</exclusion>-->
       <exclusion>
           <artifactId>logback-classic</artifactId>
           <groupId>ch.qos.logback</groupId>
       </exclusion>
   </exclusions>
</dependency>

```