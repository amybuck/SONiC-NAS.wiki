This information describes how to create and manage physical and virtual interfaces. Physical port interfaces refer to ports on the NPU and do not include the Management port. Each physical port on the NPU maps to a data port on the front panel of the switch.

To manage interfaces, applications access physical and virtual ports using the Linux interfaces to which they are mapped. SONiC NAS Host-Adapter allocates an `ifindex` for each Linux interface. The `ifindex` value is used in SONiC Object Library APIs to refer to a Linux interface.

##Map Physical Ports to Linux Interfaces
Each physical port is mapped to an internal Linux interface as follows:

> eNSS-PPP-F.vvv

e — Specifies an Ethernet port

_N_ — Specifies the node ID (always set to 1)

_SS_ — Specifies the slot number (always set to 1)

_PPP_ — Specifies the port number (1 to 999)

_F_ — Specifies the number of 4x10G fanout ports (0 to 9)

_vvv_ — Specifies the VLAN ID number (0 to 4095)

The illustration shows how ports are mapped from the NPU (physical ports) to Linux interfaces.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/map_ports.png)

The e101-031-0 interface refers to physical port 31 without a fanout, e101-005-4 identifies fanout port 4 on physical port 5, and e101-001-2 identifies fanout port 2 on physical port 1.

Linux interfaces are created during bootup and represent the physical ports on the NPU in a one-to-one mapping. The internal Linux interfaces allow applications to configure physical port parameters including MTU, port state, and link state. Linux interfaces also provide packet I/O functionality and support applications in control plane transmission (sending and receiving).

##Map CPU Port to Linux Interface
The SONiC NAS Host-Adapter software creates a dedicated Linux interface that maps to the CPU port. Configure control-plane policy (CoPP) queue rates by specifying `npu0` as the port in the QoS SONiC Object Library API.

##Physical Ports
The status of a physical port is administratively down by default. Each interface has its own MAC address that is reserved and derived from the system MAC address. Use standard Linux commands (such as `ip route`) to configure physical interface parameters. 

####Set MTU
    $ ip link set dev e101-002-0 mtu 1400
    $ ip link show e101-002-0
    17: e101-002-0: <BROADCAST,MULTICAST> mtu 1400 qdisc noop state DOWN mode DEFAULT 
    group default qlen 500
        link/ether 90:b1:1c:f4:ab:f2 brd ff:ff:ff:ff:ff:ff
        alias NAS## 0 29

####Show Interface Parameters
    $ ip addr show e101-001-0
    16: e101-001-0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default 
    qlen 500
        link/ether 90:b1:1c:f4:ab:ee brd ff:ff:ff:ff:ff:ff
        inet 10.1.1.1/24 scope global e101-001-0
            valid_lft forever preferred_lft forever
        inet6 2000::1/64 scope global tentative
            valid_lft forever preferred_lft forever

See [SONiC Object Library Application Examples](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Object-Library-Application-Examples) to learn how to program physical port configuration using the SONiC Object Library API.