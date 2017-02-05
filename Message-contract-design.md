#Contract design

This section talks about semantics and conventions that needs to be used in designing contracts across the modules. As we break down all modules into μ-services, it would be useful to have guiding conventions to ensure that structure and thinking reflects into each module consistently.

## Existing Constraints

Before we dive deeper into the conventions, it would be useful to be cognizant of existing constraints that may impact our thinking of contracts.

* In an ideal system that is broken down into μ-services it may be ideal to isolate reads from writes. While read logs are kept in sync with writes by streaming events. It is worth noting that we are constraining ourselves intentionally in that form of architecture by sharing a database to share state between the read and write components.
* Our message bus payload is a reflection of what we receive as the message on our REST web services. A copy of payload is put onto the message bus with minimal transformation instead of reflecting a delta write event.
* For developer productivity and in an attempt to reduce the steep learning curve for the team involved we have decided to use JSON to define message payload for both REST calls and message bus. Serialization and Deserialization are managed by individual services.
* We work with a strongly typed language, so it is not always possible to use deserialized payload as concrete objects and define a varying contract at the runtime both. 

## Communication channel types



### REST services

### Message bus

## Contract properties

### Serialization/DeSerialization

#### Direct Consumer

#### Intermediary consumer

### Versioning

#### Forward compatibility

#### Backward compatibility

### Sharing (Implicit vs Explicit)

### Metadata

## Conventions

### Naming fields

### Managing versions


