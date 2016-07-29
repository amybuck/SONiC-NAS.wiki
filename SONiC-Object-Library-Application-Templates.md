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

See [c-template-server-application.c](http://confluence.force10networks.com/download/attachments/46104747/c-template-server-application.c?version=1&modificationDate=1466477312000&api=v2) for more information.

##Python Template — Server Application
Template for the structure of a server (object owner) implemented in Python, including the transaction callback handler for `set`, `create`, `delete`, `action` operations, and a separate handler for `get` operations.

See [python-server-template.py](http://confluence.force10networks.com/download/attachments/46104747/python-server-template.py?version=1&modificationDate=1466733482000&api=v2) for more information.