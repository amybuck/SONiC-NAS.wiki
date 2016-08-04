The SONiC Virtual Machine (VM) executable is an automated tool that allows for rapid setup and running of a SONiC Virtual Machine instance.

##Prerequisite — All Host Platforms
Install [Virtual Box](https://www.virtualbox.org) and ensure the installed directory is added to the PATH.

##Prerequisite — Windows Host Only
On Microsoft Windows, ensure the installed directories are added to the PATH.
* Install [OpenSSH](https://winscp.net/eng/docs/guide_windows_openssh_server), and ensure the installed directory is added to the PATH.
* Install [pscp](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html), and ensure the installed directory is added to the PATH.

##Downloads
You can download the the SONiC Virtual Machine tool for your specific host platform:
* Windows Host — [vm.exe](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/vm.exe)
* Linux (Ubuntu) Host — [lvm](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/lvm)
* Mac OS X Host — [mvm](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/mvm)

##Usage
* Copy the host specific executable to a local directory.
* Use `vm.exe --create <vm_name>:gui` to create a new VM with the GUI terminal session
* Use `vm.exe --clean` to delete all existing VMs
* Use `vm.exe --help` to view all available options