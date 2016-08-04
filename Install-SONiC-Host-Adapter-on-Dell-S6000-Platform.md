##Requirements
* Dell ONIE-enabled hardware device with ONIE pre-installed (release 1.0 only supports the S6000-ON series)
* SONiC ONIE installer binary
* SONiC NAS Host-Adapter packages

##Prerequisites

Verify you have connected the ONIE-enabled device (S6000) before starting software installation:

1. Connect a serial cable/terminal emulator to the system Console port - 115200, 8 data bits, and no parity.
1. Connect the Management port to the network to install and/or download a SONiC image.

**NOTE**: The front panel ports that connect to the switching ASIC are not available in an ONIE installation.

See your _Dell Getting Started Guide_ shipped with your switch to locate the Console and Management ports.

##Install Generic SONiC Image

When you power up the Dell switch, the boot menu displays with the ONIE software pre-loaded on your system.

Select an option:

* **Install OS** — Installs a SONiC image using automatic-discovery of the network DHCP server.
* **Rescue** — Installs a SONiC image manually if the network DHCP server is not found using automatic-discovery.
* **Uninstall OS** — Deletes the contents of all disk partitions except ONIE.
* **Update ONIE** — Installs a new ONIE image.
* **Embed ONIE** — Formats an empty disk and installs ONIE.
* **Diag ONIE** — Runs system diagnostics.

Checkout the (ONIE quick start guide)[https://github.com/opencomputeproject/onie/wiki/Quick-Start-Guide] for a good description of ONIE.

### Automatic Installation
You can automatically (zero-touch) install a SONiC image using the ONIE discovery process (see [Software Image Discovery](https://github.com/opencomputeproject/onie/wiki/Design-Spec-SW-Image-Discovery)). Before you start installation, ensure that the image file follows the naming convention required for ONIE auto-discovery. The image filename must start with the keyword "onie-installer".

### Manual Installation
If the DHCP server not available, you must manually install the SONiC image over a network. To complete this task,  you will need to configure the Management interface (eth0) for your network, then install the SONiC image. When the switch boots and the ONIE process does not automatically obtain an IP address for the Management interface, it assigns 192.168.3.10 by default.

We recommend that you first perform an ONIE Uninstall on the previous OS before attempting to install the SONiC OS.

####ONIE Uninstall on Previous OS

**1.** Power up the switch and boot ONIE.

**2.** Select `ONIE: Install` 

**3.** Stop the ONIE discovery process.  

    $ onie-discovery-stop

**4.** Uninstall the previous OS

    $ onie-uninstaller 


####Install the OS

**1.** Store the SONiC image on an HTTP/TFTP/FTP server.

**2.** Power up the switch and boot ONIE.

**3.** Select `ONIE: Install` for automatic-discovery or `ONIE: Rescue` for manual installation.

**4.** (Optional) Stop the ONIE discovery process if using manual installation.  

    $ onie-discovery-stop
          
**5.** (Optional) Configure the Management port IP address.  

    $ ifconfig eth0 <ipaddress> netmask <mask>

**6.** Install the SONiC image on the switch.  

    $ onie-nos-install http://<server_ipaddress>/onie-installer_x86_64

**NOTE** If you are using a hostname instead of an IP address, don't forget to add the dns server 
  
    $ echo "nameserver 8.8.8.8" > /etc/resolv.conf


The ONIE software automatically reboots the switch. You are now ready to install SONiC NAS Host-Adapter packages.

## Install SONiC NAS Host-Adapter Packages
Before installing SONiC Host-Adapter packages, configure the IP address for the Management port (if not previously configured).

    $ ifconfig eth0 <ipaddress> netmask <mask>

You can use two methods to install SONiC NAS Host-Adapter packages:

1. Transfer all packages to the local device file system, and install them using regular Linux tools (`dpkg`, `apt-get`).
1. Install from an external/remote SONiC NAS Host-Adapter package repository.

### SONiC NAS Host-Adapter Repository
**1.** Configure `/etc/apt/source.list` to point to the external SONiC Host-Adapter package repository.

    deb https://dell-networking.bintray.com/sonic-apt jessie main

**2.** Update and install the package.

    $ sudo apt-get update

    $ sudo apt-get install <sonic-pkg-name>

##Where to Go Next
* [SONiC Operations and Commands](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Operation-and-Commands)
* [Network Configuration](https://github.com/amybuck/SONiC-NAS/wiki/Network-Configuration)