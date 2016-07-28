The Network Adaptation Service (NAS) handles networking functionality. The NAS daemon listens to netlink events for Layer 2 and Layer 3 configurations, and programs the NPU. 

You have two available methods for configuration — SONiC Object Library APIs or Linux commands (Linux native APIs).

##Configure with SONiC Object Library APIs
* **Interfaces** — Physical, link aggregation, VLAN, Fanout (4x10G) using scripts
* **Layer 2 Bridging** — LLDP, MAC address table, STP, VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, Unicast
* **Security** — QoS, ACL
* **Monitoring** — Port monitoring, sFlow, port and VLAN statistics

##Configure with Linux Commands or Linux Native APIs
* **Interfaces** — Physical, link aggregation (bond), VLAN
* **Layer 2 Bridging** — LLDP, STP, VLAN
* **Layer 3 Routing** — ECMP, IPv4, IPv6, Unicast

Features not available with Linux commands or Linux native APIs:
* Fanout for interface
* MAC address table for Layer 2 bridging
* QoS and ACL for security
* Port monitoring, sFlow, port and VLAN statistics for monitoring
