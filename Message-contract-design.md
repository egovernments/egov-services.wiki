#Contract design

This section talks about semantics and conventions that needs to be used in designing contracts across the modules. As we break down all modules into μ-services, it would be useful to have guiding conventions to ensure that structure and thinking reflects into each module consistently.

## Existing Constraints

Before we dive deeper into the conventions, it would be useful to be cognizant of existing constraints that may impact our thinking of contracts.

* In an ideal system that is broken down into μ-services it may be ideal to isolate reads from writes. While read logs are kept in sync with writes by streaming events. It is worth noting that we are constraining ourselves intentionally in that form of architecture by sharing a database to share state between the read and write components.
* Our message bus payload is a reflection of what we receive as the message on our REST web services. A copy of payload is put onto the message bus with minimal transformation instead of reflecting a delta write event.
* For developer productivity and in an attempt to reduce the steep learning curve for the team involved we have decided to use JSON to define message payload for both REST calls and message bus. Serialization and Deserialization are managed by individual services.
* We work with a strongly typed language, so it is not always possible to use deserialized payload as concrete objects and define a varying contract at the runtime both. 

## Communication channel types

We have two distinct channels via which the individual services in our infrastructure communicate. It is important to build the differentiation between both. 

### REST services

REST services are one of the two entry points that are exposed in our architecture by different services both for internal and external consumers like desktop or mobile. While most REST endpoints will be consumed by external consumers, some services like Boundary service, which happens to be a stand alone service may expose an endpoint that can be used by other internal services to retrieve data synchronously. 

In most REST services, the control of the payload downstream lies with the producer of the message. It may or may not have defined REST call payload as the contract for all the consumers downstream. If payload structure is not the same downstream, producer in REST API will consume incoming request and produce a message that is compliant with the payload contract on a specific message bus.

### Message bus

This is second of two dominant communication channel between services in the system. Most of the consumers are internal on this channel. However, the distinctive aspect is that each consumer within a module will only enrich/alter state in a message but will rarely modify the schema of the message for services downstream, as long as they are within the same module. 

A service downstream that lies outside a module, may have published a completely separate contract and in instances like that, a consumer holds the responsibility of transforming and publishing new message. 

This distinction is important to note as it would have a resulting impact on how messages are deserialized as we will observe in the section below.

## Contract properties

Some features that we need to standardize across module to promote consistency around how each module deals with payload contracts for both REST and message bus consumers. 

### Serialization/DeSerialization

Currently, all services are being written in Java. This section will, therefore, focus on specific technology choice and will talk about how serialization/de-serialization will be managed for two types of consumers. 

#### Independent Consumer

This is a consumer that exclusively consumes a message from another service. It is not responsible for delegating the message payload further to other downstream services. An example would be service that consumes "UserDetails" from UserService. User service may expose a REST endpoint to fetch details asynchronously. In an event, when consumer service is independent, the binding to contract published by User service should be loose and only on fields that are needed by the service. Any additional or missing fields should be ignored if they are not used by the consumer. An example to illustrate the intent.

UserService JSON response contract
```
{
    "metadata": {
        "ver":1,
        "ts":"2017-01-23T18:25:43.511Z"
    },
    "user": {
        "name": "Manjari",
        "username": "manjaris@maildrop.cc"
        "age": 32,
        "address": "palace grounds, bangalore, 560100"
    }
}
```

An indicative parsing of response by consumer using jackson JSON parser
```
public class UserResponse {

    @JSONProperty("metadata")
    private RequestInfo metadata;

    @JSONProperty("name")
    private String name;

    @JSONProperty("username")
    private String username;

    @JSONProperty("name")
    private Intger age;

    @JSONProperty("address")
    private String address;

    // getters have been ommitted...
}

```



#### Intermediary consumer

### Versioning

#### Forward compatibility

#### Backward compatibility

### Sharing (Implicit vs Explicit)

### Metadata

## Conventions

### Naming fields

### Managing versions


