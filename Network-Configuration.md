The Network Adaptation Service (NAS) handles networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU. 

You have two available methods for configuration — SONiC Object Library APIs or Linux commands (Linux native APIs).

##Configure with SONiC Object Library APIs
* **Interfaces** — Physical, link aggregation, VLAN, Fanout (4x10G) using scripts
* **Layer 2 Bridging** — LLDP, MAC address table, STP, VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, Unicast
* **Security** — QoS, ACL
* **Monitoring** — Port monitoring, sFlow, port and VLAN statistics

##Configure with Linux Commands (Linux Native APIs)
* **Interfaces** — Physical, link aggregation (bond), VLAN
* **Layer 2 Bridging** — LLDP, STP, VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, Unicast

###Unavailable Features with Linux Commands
* Fanout interface configuration
* Layer 2 MAC address table configuration
* QoS and ACL configuration
* Port monitoring, sFlow configuration, and port and VLAN statistics

##Where to Start?
Depending on your network needs, select a feature to configure.
* [Interfaces](https://github.com/amybuck/SONiC-NAS/wiki/Interfaces)
* [Layer 2](https://github.com/amybuck/SONiC-NAS/wiki/Layer-2)
* [Layer 3](https://github.com/amybuck/SONiC-NAS/wiki/Layer-3)
* [Monitoring](https://github.com/amybuck/SONiC-NAS/wiki/Monitoring)
* [Access Control Lists (ACLs)](https://github.com/amybuck/SONiC-NAS/wiki/Access-Control-Lists-(ACLs))
* [Quality of Service (QoS)](https://github.com/amybuck/SONiC-NAS/wiki/Quality-of-Service-(QoS))