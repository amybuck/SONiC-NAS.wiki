This information describes the programmability features using the SONiC Object Library infrastructure. Also included is an introduction to basic concepts, YANG data modeling used for programming and the structure of applications, and using template applications and examples.

##SONiC Object Library
The SONiC Object Library supports the definition of a well-defined, data-centric application programming interface (API) that allows customer applications to interact with SONiC services. Applications can also use the SONiC Object Library API to communicate with one another.

Features include:
* A distributed framework for application interaction
* Database-like API semantics, for create, delete, set, commit, and get operations
* Publish/subscribe semantics
* Object addressability based on object keys
* Introspection

***
**Note**: The SONiC NAS Host-Adapter code and examples use the term Control Plane Services (CPS) instead of SONiC Object Library, and the two terms are equivalent.
***

##Client and Server Applications
Client applications operate on objects and subscribe to events published by server applications, while server applications register for the ownership of objects and implement operations, such as object create, set, get, and delete.

To understand how the SONiC Object Library infrastructure operates, consider a very basic temperature control (TC) application. It shows how the SONiC Object Library object model disaggregates client and server applications. The client is the TC application, and the server is the platform adaptation services (PAS) component.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/temperature_control.png)

The TC application increases the speed of a system fan when the value reported by a temperature sensor exceeds a pre-defined high threshold — it decreases the fan speed when the temperature falls below another (lower) threshold. The TC application needs to subscribe to temperature threshold crossing events published by the Platform Adaptation Service (PAS), and invoke a SET request to change the speed of the fan object. Neither the TC application nor the PAS are part of the SONiC Object Library infrastructure — they function as user applications of the SONiC Object Library infrastructure.

SONiC Object Library concepts:

* Entities handled by the SONiC Object Library infrastructure are called objects — the temperature sensor and the fan are both modeled as objects.
* Objects have attributes such as temperature value (for the sensor object) and fan speed (for the fan object).
* Applications can publish events — when and how events are generated is controlled by the application implementation. An application can publish an event when the value of an attribute changes or when the value of an attribute crosses a threshold.
* Applications can subscribe to (listen for) events.
* Applications can request operations to be performed on objects — a set operation. A service, which registers for the ownership of the specific object category, performs the operation.
* The SONiC Object Library API provides database-like semantics — services that implement operations (object owners) do not necessarily persistently store attribute values.

The PAS registers for ownership of both the temperature sensor and fan object types. The PAS application periodically reads the value of a temperature sensor. When the temperature is greater than a pre-defined threshold, the PAS creates an over-temperature event.

The event contains the identity of the temperature sensor object and possibly the new temperature value. The PAS then publishes the event using one of the SONiC Object Library API functions. The SONiC Object Library infrastructure determines the applications that have subscribed for the event and object type, and provides the applications (the TC application) with the contents of the event.

The publisher of the event (PAS) does not have any knowledge of the applications that have subscribed for an event. The subscriber application (TC application) has no knowledge of the application that has published the event. When the TC application receives the temperature event, it increases the fan speed — it creates a simple transaction in which a `set` operation requests a change in the speed attribute value of the fan object.

The SONiC Object Library API functions perform the transaction. When the transaction is committed, the SONiC Object Library infrastructure finds the owner of the fan object category — the application that has registered to execute operations requested for fan objects (PAS). The SONiC Object Library infrastructure then invokes the function registered by PAS to execute the `set` operation for fans. PAS simply invokes the SET operation for low-level fan speed provided by the System Device Interface (SDI), which acts on the fan hardware and changes its speed.

##Object Keys
The concept of a key is central to the SONiC Object Library infrastructure because all objects require a key.

An application uses a key to:
* Register for object events
* Perform get requests
* Perform transactions

A key has two components:
* A fixed key component represented as a sequence (array) of numeric values
* An optional (dynamic) key component

###Fixed Component of Key
The fixed part of a key consists of a qualifier (target, observed, real-time), and attribute identifiers that describe the object name and hierarchy.