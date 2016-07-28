This information describes how to obtain the source code, build, install and use the SONiC NAS Host-Adapter software for Dell Platforms (supports S6000 only for SONiC R1.0). Also provided are brief descriptions of the architecture, run-time environment, and code structure of the SONiC NAS project.
##Features
* Provides an abstraction of hardware devices of network switching platforms in a Linux OS environment.
* Uses standard open source software including an ONIE installer, and an unmodified Linux kernel based on Debian Jessie distribution.
* Provides a robust and flexible programmatic API - SONiC Object Library
* Accesses SONiC's networking features using either the Linux standard API or the SONiC Object Library
* Provides a rich set of networking features including full access to the NPU ACL and QoS functionality using the SONiC Object Library.

##Build SONiC for Dell Platforms
See [Build SONiC](https://stash.force10networks.com/projects/SONIC/repos/sonic-nas-manifest/browse) for complete information on generating a SONiC image and packages.

##SONiC NAS Host-Adapter
* [Install SONiC Host-Adapter on Dell Platforms](https://github.com/amybuck/SONiC-NAS/wiki/Install-SONiC-Host-Adapter-on-Dell-Platforms)
* [SONiC Operations and Commands](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Operation-and-Commands)
* [Network Configuration](https://github.com/amybuck/SONiC-NAS/wiki/Network-Configuration)

##Architecture
See [SONiC NAS Host-Adapter Architecture](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-NAS-Host-Adapter-Architecture) for software platform architecture information that uses the SONiC NAS Host-Adapter.

##Run-Time
See [SONiC NAS Run-Time](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-NAS-Run-Time) for system startup and processes.

##Repository