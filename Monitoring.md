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

See [SONiC Object Library Application Examples](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Object-Library-Application-Examples) for an example of how to program port mirroring using the SONiC Object Library API.

***
**Note**: The SONiC NAS Host-Adapter does not support Linux modeling of port mirroring.
***
##sFlow
sFlow monitors network traffic by sampling incoming and outgoing packets on physical ports. User applications can provision sFlow functionality using the SONiC Object Library API:
* Enable packet sampling on a physical port
* Disable packet sampling on a physical port
* Set the sampling interval rate
* Forward the sampled packet to an IP address/port


See [SONiC Object Library Application Examples](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Object-Library-Application-Examples) for an example of how to program sFlow using the SONiC Object Library API.
***
**Note**: The SONiC NAS Host-Adapter does not support Linux modeling of sFlow.
***
##Statistics
Use the `sonic-show-stats` and `sonic-ethtool` commands to display statistical information about ports/VLANs, and installed transceivers.

* `sonic-show-stats if_stat [iface_name] {filter_list}` — Displays port statistics for all (or a specified) Linux interfaces which map to physical ports. Enter a filter_list value
* `sonic-show-stats vlan_stat [vlan_ifname] {filter_list}` — Displays statistics from all (or a specified) VLANs. Enter a filter_list value to display specified statistics.
* `sonic-show-stats clear [iface_name]` — Deletes port statistics for all (or a specified) Linux interfaces. The sonic-show-stats command does not support deleting VLAN statistics.

###View Statistics for Linux Interface e101-001-0
    $ sonic-show-stats if_stat e101-001-0

    Key:
    base-stats/interface/ip/in-discards = 0
    base-stats/interface/ether-octets = 13442942147
    base-stats/interface/ether-out/pkts-64-octets = 0
    base-stats/interface/ether-collisions = 0
    ...
    base-stats/interface/if-in-multicast-pkts = 0
    base-stats/interface/ether-in/pkts-64-octets = 0
    base-stats/interface/ether-in/pkts-512-to-1023-octets = 0 

