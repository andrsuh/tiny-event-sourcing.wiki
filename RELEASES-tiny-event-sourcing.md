## 2.3.0 Release
#### October 24, 2023
### What's new:

Added Saga pattern implementation. The Saga pattern can be implemented using library with a choreographic approach.  
- Added `SagaManager` class that simplifies the initiation and management of Saga transactions.
- Each Saga transaction is associated with `SagaContext` that holds essential metadata, including step names, step IDs, Saga instance IDs, and previous step IDs. `SagaContext` can be created using the `SagaManager`:
    ```kotlin
    val sagaContext = sagaManager
        .launchSaga("SAGA_EXAMPLE", "First step")
        .sagaContext
    ```
- Added ability to pass `SagaContext` to `create` and `update` methods in `EventSourcingService`:
    ```
    someEsService.create(sagaContext) {
        it.someMethod(params...)
    }
    someEsService.update(aggregateId, sagaContext) {
        it.someMethod(params...)
    }
    ```
- `SagaContext` is stored in an event that can be retrieved in the subscriber:
    ```kotlin
    val sagaContext = sagaManager
        .withContextGiven(event.sagaContext)
        .performSagaStep("SAGA_EXAMPLE", "Second step")
        .sagaContext
    ```
- The "+" operator can be used to merge multiple SagaContexts: `withContextGiven(prevSagaContext_1 + prevSagaContext_2)`
- Nested Sagas are possible.
- A simplified approach to implementing Sagas is available, allowing for Saga coordination without using `SagaManager`.
- Introduced the concept of **Saga projections** for tracking the execution process of Sagas. Added the `tiny-event-sourcing-sagas-projections` module.
- Added [documentation](https://github.com/andrsuh/tiny-event-sourcing#introduction-to-the-sagas) for implementing Saga in the library.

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




