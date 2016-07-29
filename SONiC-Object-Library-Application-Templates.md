This information includes templates for developing applications in C/C++ and Python. Client applications subscribe to events — server applications publish events. Applications can act as both clients and servers, and can publish and subscribe to events.

####Example Interactions between Client and Server Applications
![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/client_server_interaction.png)

####Example Interactions between Publisher and Subscriber Applications
![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/publisher_subscriber_interactions.png)

##C Template — Server Application
Templates for the structure of a CPS server (object owner) implemented in C, including read and write functions for:

* `get` operations (read function, `xyz_read`)
* `set`, `create`, `delete`, `action` operations (`xyz_write`)
* Rollback of failed transactions (`xyz_rollback`)

See [c-template-server-application.c] to download template.

##Python Template — Server Application
Template for the structure of a server (object owner) implemented in Python, including the transaction callback handler for `set`, `create`, `delete`, `action` operations, and a separate handler for `get` operations. 

See [python-server-template.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-server-template.py) to download template.

##C Template — Client Application
Templates for the structure of a client application implemented in C, including read and write functions for:

* `get` requests, including building keys and object lists
* `set` requests, using a transaction

See [c-client-template.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-client-template.c) to download template.

##Python Template — Client Application
Template for the structure of a client application implemented in Python, including the execution of a `get` request. 

See [python-client-application-template.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-client-application-template.py) to download template.

##C Template — Event Publisher Application
Template for the structure of a CPS event publisher implemented in C, including the initialization of the event service, connection to the SONiC Object Library service, and the event publish operation. You must de-allocate (delete) the object after it is published.

See [c-template-event-publisher-application.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-template-event-publisher-application.c) to download template.

##Python Template — Event Publisher Application
Template for the structure of an event publisher is implemented in Python.

See [python-event-publisher-application.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-event-publisher-application.py) to download template.

##C Template — Event Subscriber Application
Template for the structure of an event subscriber implemented in C. It includes the initialization of the event service and event processing thread, registration of the event handler function and event processing callback. The key list specified in the registration is used to determine the events delivered to the application (list contains a single element).

See [c-template-event-subscriber-application.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-template-event-subscriber-application.c) to download template.

##Python Template — Event Subscriber Application
Template for the structure of an event subscriber implemented in Python. The application registers for events, and then waits for events in a loop. 

See [python-event-subscriber-application.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-event-subscriber-application.py) to download template.