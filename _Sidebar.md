
##### [How to report an issue?](Reporting-issues)

##### Table of contents
* [[Home]]
* [[Intro](https://pages.github.bus.zalan.do/zalos3/team-laas/process_manager.html)]
* [[Architecture]]
* [[Autoscaling]]
* [[Navigation]]
* [Client configurations](Client-configurations)


##### How to steps(Java)
 1. How to use it in your project?
  * [Import with Maven](Import-the-client-with-Maven)
  * [Initialize the client](Initialize-the-client-in-Java)  
 1. How to subscribe to Events?
  * [Implement the listener](Implement-the-listener-in-Java)
  * [Register the listener](Register-the-listener-in-Java)
 1. How to publish an event?
  * [Define an event](Event-model-in-Java)
  * [Create an event type](Create-an-EventType-in-Java)
  * [Publish an event](Publish-an-event-in-Java)  




##### How to steps(Scala)

 1. How to use it in your project?
  * [Import with Sbt](Import-the-client-with-Sbt)
  * [Initialize the client](Initialize-the-client-in-Scala)  
 1. How to subscribe to Events?
  * [Implement the listener](Implement-the-listener-in-Scala)
  * [Register the listener](Register-the-listener-in-Scala)
 1. How to publish an event?
  * [Define an event](Event-model-in-Scala)
  * [Create an event type](Create-an-EventType-in-Scala)
  * [Publish an event](Publish-an-event-in-Scala)  


##### Tested scenario's
 1. With 1 Million messages of type Event
  * Send them and receive them in the same order, alternate Stream parameters.
 1. With 1 Million messages of type BusinessEvent
  * Send them and receive them in the same order, alternate Stream parameters.
 1. With 1 Million messages of type DataChangeEvent
  * Send them and receive them in the same order, alternate Stream parameters.


