The Network Adaptation Service (NAS) handles networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU.

##Configure with SONiC Library APIs
* **Interfaces** — Physical, link aggregation, VLAN, and Fanout (4x10G) using scripts
* **Layer 2 Bridging** — LLDP, MAC address table, STP, and VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, Unicast
* **Security** — QoS and ACL
* **Monitoring** — Port monitoring, sFlow, and port and VLAN statistics

##Configure with Linux Commands or Linux Native APIs
* **Interfaces** — Physical, link aggregation (bond), and VLAN
* **Layer 2 Bridging** — LLDP, STP, and VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, and Unicast

Features not available with Linux commands or Linux native APIs:
* Fanout interface
* MAC address table for Layer 2 bridging
* QoS and ACL security
* Port monitoring, sFlow, and port and VLAN statistics for monitoring
