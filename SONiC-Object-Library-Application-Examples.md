This information includes application examples and explains how to write Python and C applications using the API.

##Python Application Examples

###Create VLAN
***
**Note**: VLAN refers to an NPU VLAN object which is modeled as a Linux bridge.
***

Import the CPS and CPS object Python library.

    import cps_object
    import cps

Create a CPS object based on the YANG container entry in the YANG module.

    base-vlan.cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

Fill the 'id' attribute of this object with the VLAN ID.

    cps_obj.add_attr("base-if-vlan/if/interfaces/interface/id",100)

Fill the 'type' attribute of this object with L2 or L2 VLAN ID.

    cps_obj.add_attr('if/interfaces/interface/type','ianaift:l2vlan')

Associate a CPS operation with the CPS object, and use a create operation to create a new VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'create'}

Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

Verify the return value.

    if not transaction:
         raise RuntimeError ("Error creating Vlan")

See [create_vlan.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create_vlan.py) to download the Python application example.

###Verify VLAN Creation using CPS get
    # cps_get_oid.py dell-base-if-cmn/if/interfaces/interface if/interfaces/interface/type=ianaift:l2vlan 

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 40
    dell-if/if/interfaces/interface/phys-address =base-if-vlan/if/interfaces/interface/id = 100
    if/interfaces/interface/name = br100dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0 

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 3
    dell-if/if/interfaces/interface/phys-address = 90:b1:1c:f4:ab:ed
    base-if-vlan/if/interfaces/interface/id = 0
    if/interfaces/interface/name = docker0
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

***
**Note**: SONiC allocates an `ifindex` for each VLAN created and further CPS set and get operations can use `ifindex` as the key.
***

####Verify VLAN Creation using Linux
    $ brctl show
    bridge   name             bridge   id                        STP   enabled             interfaces
    br100                     8000.000000000000                  no

###Add VLAN Port

###Delete VLAN Port

###Configure IP Address

###Delete IP Address

###Configure Route

###Delete Route

###Configure ACL

###Create ACL Table

###Create ACL Entry

###Delete ACL Entry

##C Application Examples

###Configure MAC Address Table Entry

###Delete MAC Table Entry

###Remove MAC Table Entries from Multiple VLANs

###Register Events

###Publish Events