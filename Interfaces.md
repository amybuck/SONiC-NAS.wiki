This information describes how to create and manage physical and virtual interfaces. Physical port interfaces refer to ports on the NPU and do not include the Management port. Each physical port on the NPU maps to a data port on the front panel of the switch.

To manage interfaces, applications access physical and virtual ports using the Linux interfaces to which they are mapped. SONiC NAS Host-Adapter allocates an `ifindex` for each Linux interface. The `ifindex` value is used in SONiC Object Library APIs to refer to a Linux interface.

##Map Physical Ports to Linux Interfaces
Each physical port is mapped to an internal Linux interface as follows:

    eNSS-PPP-F.vvv

e — Specifies an Ethernet port
