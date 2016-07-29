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

