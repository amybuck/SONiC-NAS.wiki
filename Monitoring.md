The SONiC NAS Host-Adapter supports network monitoring features, such as sFlow and port mirroring, to monitor and capture network traffic in the system. It also provides tools to collect port and VLAN statistics and port media information.

##Port Mirroring
Mirroring copies packets from a mirroring source port to a mirroring destination port. In local port mirroring, packets are forwarded from a source port to a destination port on the same system.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/local_port_mirroring.png)

In remote port mirroring, mirrored packets are forwarded using a dedicated L2 VLAN.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/remote_port_mirroring.png)

User application can provision mirroring capabilities using the SONiC Object Library API:
* Create a mirroring session
* Update a mirroring session
* Delete a mirroring session

See [SONiC Object Library Application Examples](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Object-Library-Application-Examples) for information about how to program port mirroring using the SONiC Object Library  API.

***
**Note**: The SONiC NAS Host-Adapter does not support Linux modeling of port mirroring.
***
