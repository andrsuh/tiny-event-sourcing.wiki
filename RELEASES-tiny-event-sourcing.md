## 2.2.2 Release
#### December 26, 2022
### What's new:

Removed method ```updateSerial``` in ```EventSourcingService```. Added overloaded versions of the ```create``` and ```update``` methods which now allow to pass the command that creates more than one event (list of events).

Usage example:
```kotlin
val eventList = testEventService.update(aggregateId) {
   it.commandThatReturnsListOfEvents()
}
```

## 2.1.1 Release
#### December 18, 2022
### What's new:

Added new method ```updateSerial``` in ```EventSourcingService```. Now you can update aggregate with a batch of events passed to this method. Method return list of events which were applied to the aggregateState. 

Usage example:
```kotlin
val eventList = testEventService.updateSerial(aggregateId) {
   it.commandThatReturnsListOfEvents()
}
```
Removed MongoEventStore auto-configuration from `tiny-event-store-spring-boot-starter`. 

You need to add new Spring Boot Starter dependency to your `pom.xml`:
```
<dependency>
    <groupId>ru.quipy</groupId>
    <artifactId>tiny-mongo-event-store-spring-boot-starter</artifactId>
    <version>2.1.1</version>
</dependency>
```
Now you can make your event-store implementation with your own Spring Boot Starter and use it together with `tiny-event-sourcing-spring-boot-starter`

Added new EventStore implementation [MongoClientEventStore](https://github.com/andrsuh/tiny-event-sourcing/blob/master-2.0/tiny-mongo-event-store/src/main/kotlin/ru/quipy/eventstore/MongoClientEventStore.kt) via native MongoClient




