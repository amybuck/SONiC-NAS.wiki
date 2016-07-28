The SONiC NAS Host-Adapter software supports Layer 2 VLAN bridging by modeling each VLAN as a separate Linux bridge instance. Each physical or LAG port that is a VLAN member is modeled by adding its corresponding Linux interface to the bridge instance.

This information includes how to configure Layer 2 bridging using Linux bridging commands. See [SONiC Object Library Application Examples](https://github.com/amybuck/SONiC-NAS/wiki/SONiC-Object-Library-Application-Examples) for examples of how to create a VLAN and assign members using the SONiC Object Library API.

Creating a VLAN using the Linux bridge command is a two-step process: create the bridge instance, then add a tagged member to the new bridge instance. The SONiC NAS Host-Adapter determines the VLAN ID associated with each bridge instance using the VLAN ID of the first tagged member port assigned to the bridge instance. The VLAN is created only after you add the first tagged member to the bridge.

![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/vlan_bridging.png)

