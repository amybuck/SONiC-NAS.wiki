The SONiC NAS Host-Adapter supports unicast routing over Linux interfaces using routes in the Linux kernel routing table. Applications can also use the SONiC Object Library API to configure routes. This information describes how to configure Layer 3 unicast routing to provision the NPU.

The SONiC NAS Host-Adapter routing subsystem manages the forwarding information base (FIB). The routing subsystem programs routes with resolved next-hops using ARP/Neighbor table entries received from the Linux kernel.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/routing_subsystem.png)

##IPv4 Routing
A routing table entry consists of a destination IP address prefix and at least one next-hop address or a Linux interface.

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1

    $ ip route add 11.10.10.0/24  dev e101-003-0

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1
    11.10.10.0/24 dev e101-003-0  scope link

###Configure Static Route with Next-Hop
    $ ip route add 30.30.30.0/24 via 3.3.3.3

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0   proto kernel  scope link  src 3.3.3.1
    30.30.30.0/24 via 3.3.3.3 dev e101-003-0

###Delete Static Route
    $ ip route delete 11.10.10.0/24

    $ ip route show
    default dev eth0  scope link
    3.3.3.0/24 dev e101-003-0  proto kernel  scope link  src 3.3.3.1

To add a persistent static route that is saved after a reboot, configure the route in the `/etc/network/interfaces` file. See [IP Route Tools](http://linux-ip.net/html/tools-ip-route.html) for information about how to configure Linux routing.

##IPv6 Routing
You can add, delete, or modify the IPv6 routes and next hops in the IPv6 routing table.

    $ ip -6 route  add 5::5/64 via 3::3

    $ ip -6 route show
    3::/64 dev e101-003-0  proto kernel  metric 256
    5::/64 via 3::3 dev e101-003-0  metric 1024

###Debug and Troubleshoot IPv6 Routing
    $ ip monitor
    30.30.30.0/24 via 3.3.3.3 dev e00-3
    3::/64 via 3::3 dev e101-003-0  metric 1024
    5::/64 via 3::3 dev e101-003-0  metric 1024

##ARP and Neighbor Tables
SONiC uses ARP and Neighbor table entries to resolve adjacencies by using the host IP address-to-MAC address binding. In Linux, the ARP table is used for IPv4 routing; the Neighbor table is used for IPv6 routing.

###Configure and View Kernel ARP Table Entries
    $ arp -n
    Address HWtype HWaddress Flags Mask Iface 3.3.3.4 ether 90:b1:1c:f4:9d:44 C 

