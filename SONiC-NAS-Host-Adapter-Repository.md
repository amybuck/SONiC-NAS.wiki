This information provides a list of all SONiC NAS Host-Adapter repositories, mapped to architecture components. Each repository contains a README file that provides a detailed description of the repository.

##SONiC Build

* `sonic-build-tools` — Build tools
* `sonic-dell-buildimage` — Tools to build standard ONIE NOS images

##SONiC Infrastructure and Utilities

* `sonic-common-utils` — Utilities and OS wrapper
* `sonic-logging` — Logging functions (syslog)
* `sonic-dell-linux-kernel` — Configuration file used to build the SONiC kernel (no changes made to source files)

##SONiC Object Centric Programmatic API

* `sonic-base-model` — YANG definitions
* `sonic-object-library` — Object library framework and services (daemon)

##Network Adaptation Service (NAS)

* `sonic-nas-acl` — ACL implementation
* `sonic-nas-common` — Common utilities used by other NAS modules
* `sonic-nas-daemon` — NAS daemon main source file and packet I/O implementation
* `sonic-nas-interface` — Switch interface support (physical ports, VLAN, LAG, ...)
* `sonic-nas-l2` — L2 functionality support (STP, and so on)
* `sonic-nas-l3` — L3 functionality (routing, and so on)
* `sonic-nas-linux` — Linux native API mediation layer
* `sonic-nas-ndi` — Network device interface (NDI) implementation (middleware to access the SAI API)
* `sonic-nas-ndi-api` — NDI API definitions of API used by the implementation
* `sonic-nas-qos` — Quality of service (QoS) functionality
* `sonic-nas-sai-api` — SAI API header files used by the SONiC NAS Host-Adapter

  * **Note**. The SAI implementation is provided as a set of binary shared object libraries, since it contains proprietary third party code that cannot be open sourced.

##Platform Adaptation Service (PAS)
* `sonic-pas` — PAS daemon implementation

##System Device Interface (SDI)
* `sonic-sdi-api` — Definitions of SDI API functions (implemented by the SDI system module)
* `sonic-sdi-device-drivers` — Low-level system device drivers
* `sonic-sdi-framework` — Middleware module (mediation between SDI higher level implementation and device drivers)
* `sonic-sdi-sys` — High-level SDI device aggregation functionality

##Platform Descriptions and Configuration
* `sonic-nas-platform-s6000` — Network adaptation description files for S6000 devices
* `sonic-pas-config-s6000` — Platform adaptation description files for S6000 devices