This information explains how to write Python and C/C++ applications using the SONiC Object Library, and contains links to directly download application examples.

##Python Examples

* [[Create VLAN using Python]]

##Create VLAN using Python
**NOTE**: VLAN refers to an NPU VLAN object which is modeled as a Linux bridge.

**1.** Import the CPS and CPS object Python library.

    import cps_object
    import cps

**2.** Create a CPS object.

    base-vlan.cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

**3.** Define the VLAN ID.

    VLAN_ID=100
    cps_obj.add_attr("base-if-vlan/if/interfaces/interface/id",VLAN_ID)

**4.** Define the VLAN type with a L2 or L2 VLAN ID.

    cps_obj.add_attr('if/interfaces/interface/type','ianaift:l2vlan')

**5.** Associate a create operation with the CPS object to create a new VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'create'}

**6.** Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

**7.** Verify the return value.

    if not transaction:
         raise RuntimeError ("Error creating Vlan")

See [create_vlan.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create_vlan.py) to download the Python application example.

### Verify VLAN Creation using CPS get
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


**NOTE: SONiC allocates an `ifindex` for each VLAN created and further CPS set and get operations can use `ifindex` as the key.**

### Verify VLAN Creation using Linux
    $ brctl show
    bridge   name             bridge   id                        STP   enabled             interfaces
    br100                     8000.000000000000                  no

##Add VLAN Port using Python
**1.** Import the CPS and CPS object Python library.

    import cps
    import cps_object

**2.** Create a CPS object.

    cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

**3.** Define the VLAN ID.

    VLAN_ID=100
    cps_obj.add_attr('if/interfaces/interface/name',VLAN_ID)

**4.** Define the untagged port to add to the VLAN.

    if_port_list=['e101-001-0']    
    cps_obj.add_attr('dell-if/if/interfaces/interface/untagged-ports',if_port_list)

**5.** Associate a set operation with the CPS object to modify the property of an existing VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'set'}

**6.** Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

**7.** Verify the return value.

    if not transaction:
         raise RuntimeError ("Error adding ports to Vlan")

See [add_vlan_port.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/add_vlan_port.py) to download the Python application example.

### Verify VLAN Port Addition using CPS get
    # cps_get_oid.py dell-base-if-cmn/if/interfaces/interface if/interfaces/interface/type=ianaift:l2vlan

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 43
    dell-if/if/interfaces/interface/phys-address =
    dell-if/if/interfaces/interface/untagged-ports = e101-003-0,e101-002-0,e101-001-0
    base-if-vlan/if/interfaces/interface/id = 100
    if/interfaces/interface/name = br100
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 3
    dell-if/if/interfaces/interface/phys-address = 90:b1:1c:f4:ab:ed
    base-if-vlan/if/interfaces/interface/id = 0
    if/interfaces/interface/name = docker0
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

### Verify VLAN Port Addition using Linux
    $ brctl show
    bridge name   bridge id            STP     enabled interfaces
    br100         8000.90b11cf4abee    no      e101-001-0
                                               e101-002-0
                                               e101-003-0

##Delete VLAN Port using Python
**1.** Import the CPS and CPS object Python library.

    import cps
    import cps_object

**2.** Create a CPS object.

    cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

**3.** Define the VLAN ID.

    VLAN_ID=100
    cps_obj.add_attr('if/interfaces/interface/name',VLAN_ID)

**4.** Define the untagged-port to remove from the VLAN.

    if_port_list=['e101-002-0']
    cps_obj.add_attr('dell-if/if/interfaces/interface/untagged-ports',if_port_list)

**5.** Associate a set operation with the CPS object to modify the property of an existing VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'set'}

**6.** Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

**7.** Verify the return value.

    if not transaction:
        raise RuntimeError ("Error in deleting ports to Vlan")
    print "successful"

See [delete_ports_vlan.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete_ports_vlan.py) to download the Python application example.

### Verify VLAN Port Deletion using CPS get
    # cps_get_oid.py dell-base-if-cmn/if/interfaces/interface if/interfaces/interface/type=ianaift:l2vlan

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 47
    dell-if/if/interfaces/interface/phys-address =
    dell-if/if/interfaces/interface/untagged-ports = e101-002-0
    base-if-vlan/if/interfaces/interface/id = 100
    if/interfaces/interface/name = br100
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 3
    dell-if/if/interfaces/interface/phys-address = 90:b1:1c:f4:ab:ed
    base-if-vlan/if/interfaces/interface/id = 0
    if/interfaces/interface/name = docker0
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

### Verify VLAN Port Deletion using Linux
    $ brctl show
    bridge name bridge id STP enabled interfaces
    br100 8000.000000000000 no         e101-002-0

## Delete VLAN using Python
**1.** Import the CPS and CPS object Python library.

    import cps
    import cps_object

**2.** Create a CPS object.

    cps_obj = cps_object.CPSObject('dell-base-if-cmn/if/interfaces/interface')

**3.** Associate a set operation with the CPS object to delete an existing VLAN.

    cps_update = {'change':cps_obj.get(),'operation': 'delete'}

**4.** Add the CPS operation and object pair to a new CPS transaction.

    transaction = cps.transaction([cps_update])

**5.** Verify return value.

    if not transaction:
        raise RuntimeError ("Error in deleting Vlan")
    print "successful"

See [delete_vlan.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete_vlan.py) to download the Python application example.

### Verify VLAN Deletion using CPS get
    # cps_get_oid.py dell-base-if-cmn/if/interfaces/interface if/interfaces/interface/type=ianaift:l2vlan

    Key: 1.19.44.2883617.2883612.2883613.
    dell-base-if-cmn/if/interfaces/interface/if-index = 3
    dell-if/if/interfaces/interface/phys-address = 90:b1:1c:f4:ab:ed
    base-if-vlan/if/interfaces/interface/id = 0
    if/interfaces/interface/name = docker0
    dell-if/if/interfaces/interface/learning-mode = 1
    if/interfaces/interface/enabled = 0

### Verify VLAN Deletion using Linux
    $ brctl show br100

##Configure IP Address using Python
**1.** Import the CPS and CPS object Python library.

    import cps_utils

**2.** Define the ifindex and prefix length of the interface to set the IP address.

    ifindex=16 ip_addr="10.0.0.1" 
    pfix_len=16 
    ip_attributes = {"base-ip/ipv4/ifindex": ifindex,"ip":ip_addr,"prefix-length":pfix_len}

**3.** Define the IP attribute type to convert between the string and byte-array format.

    cps_utils.add_attr_type('base-ip/ipv4/address/ip',"ipv4") 
    cps_obj=cps_utils.CPSObject('base-ip/ipv4/address',data=ip_attributes)

**4.** Create the CPS transaction.
 
    cps_update = ('create', cps_obj.get())

**5.** Add the CPS operation and object pair to a new transaction.

    transaction = cps_utils.CPSTransaction([cps_update])

**6.** Commit the transaction.

    ret = transaction.commit()

**7.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error configuring IP Address")

See [configure_ip_address.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/configure-ip-address.py) to download the Python application example.

### Verify IP Address Configuration using CPS get

    # cps_get_oid.py 'base-ip/ipv4/address'

    Key: 1.34.2228241.2228246.2228236.2228240.2228228.
    base-ip/ipv4/address/prefix-length = 16
    base-ip/ipv4/vrf-id = 0
    base-ip/ipv4/name = e101-001-0
    base-ip/ipv4/ifindex = 16
    base-ip/ipv4/address/ip = 0a000001

### Verify IP Address Configuring using Linux

    $ ip addr show e101-001-0
    16: e101-001-0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 500
         link/ether 90:b1:1c:f4:aa:b3 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.1/16 scope global e101-001-0 valid_lft forever preferred_lft forever

##Delete IP Address using Python
**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the ifindex, IP address, and prefix length of the interface to delete.

    idx=16 ip_addr="10.0.0.1" 
    pfix_len=16 
    ip_attributes = {"base-ip/ipv4/ifindex":idx,"ip":ip_addr,"prefix-length":pfix_len}

**3.** Define the attribute type to convert IP address between string and byte-array format.

    cps_utils.add_attr_type('base-ip/ipv4/address/ip',"ipv4") 
    cps_obj=cps_utils.CPSObject('base-ip/ipv4/address',data=ip_attributes)

**4.** Create the CPS transaction.

    cps_update = ('create', cps_obj.get())

**5.** Add the object pair to a new CPS transaction.

    transaction = cps_utils.CPSTransaction([cps_update])

**6.** Commit the transaction.

    ret = transaction.commit()

**7.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error creating Vlan")

See [delete_ip_address.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete-ip-address.py) to download the Python application example.

### Verify IP Address Deletion using CPS get

    # cps_get_oid.py 'base-ip/ipv4/address'

The return indicates that e101-001-0 has no IP address.

### Verify IP Address Deletion using Linux

    $ ip addr show e101-001-0
    16: e101-001-0: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 500
        link/ether 90:b1:1c:f4:aa:b3 brd ff:ff:ff:ff:ff:ff

##Create Route using Python

**NOTE**: Refer to the `dell-base-route.yang` model which defines the route object and attributes before you configure route settings.

**1.** Import the CPS and CPS object Python library.

    import cps_utils
    import socket
    import netaddr as net

**2.** Define the protocol version, route prefix, and prefix length of the route attributes.

    version = 'ipv4' 
    route_ip = '70.5.5.0' 
    obj = cps_utils.CPSObject('base-route/obj/entry') 
    obj.add_attr("vrf-id", 0) 
    if version == 'ipv4':
        obj.add_attr("af", socket.AF_INET) 
    elif version == 'ipv6':
        obj.add_attr("af", socket.AF_INET6) ip = net.IPNetwork(route_ip)
    obj.add_attr_type("route-prefix", version) 
    obj.add_attr("route-prefix", str(ip.network)) 
    obj.add_attr("prefix-len", int(ip.prefixlen))
  
**3.** Define the next-hop attributes and create the CPS object. Add multiple next-hop attributes to create ECMP routes.

    nh_addr = '1.1.1.2'
    lst = ["nh-list", "0", "nh-addr"] 
    obj.add_embed_attr(lst, nh_addr) 
    obj.add_attr("nh-count", 1)

**4.** Create the CPS object.

    cps_update = ('create', obj.get()) 
    transaction = cps_utils.CPSTransaction([cps_update])

**5.** Commit the transaction.

    ret = transaction.commit()

**6.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error creating Route")

See [route_create.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/route-create.py) to download the Python application example.

### Verify Route Creation using Linux

    $ ip route
    1.1.1.0/24 dev e101-001-0 proto kernel scope link src 1.1.1.1
    70.5.5.0 via 1.1.1.2 dev e101-001-0 proto none

##Delete Route using Python

**1.** Import the CPS and CPS object Python library.

    import cps_utils
    import socket
    import netaddr as net

**2.** Define the protocol version, route prefix, and prefix length of the route attributes.

    version = 'ipv4'
    route_ip = '70.5.5.0'
    obj = cps_utils.CPSObject('base-route/obj/entry')
    obj.add_attr("vrf-id", 0)
    if version == 'ipv4':
    obj.add_attr("af", socket.AF_INET)
    elif version == 'ipv6': 
    obj.add_attr("af", socket.AF_INET6)
    ip = net.IPNetwork(route_ip)

    obj.add_attr_type("route-prefix", version)
    obj.add_attr("route-prefix", str(ip.network))
    obj.add_attr("prefix-len", int(ip.prefixlen))

**3.**. Define the CPS object and create the transaction.

    cps_update = ('delete', obj.get())
    transaction = cps_utils.CPSTransaction([cps_update])

**4.** Commit the transaction.

    ret = transaction.commit()

**5.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error creating Route")

See [route_delete.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/route-delete.py) to download the Python application example.

### Verify Route Deletion using Linux

    $ ip route
    1.1.1.0/24 dev e101-001-0 proto kernel scope link src 1.1.1.1
    70.5.5.0 via 1.1.1.2 dev e101-001-0 proto none

    $ python route-delete
    {'data': {'base-route/obj/entry/prefix-len': bytearray(b' \x00\x00\x00'), 'base-route/obj/entry/vrf-id': bytearray(b'\x00\x00\x00\x00'), 'base-route/obj/entry/af': bytearray(b'\x02\x00\x00\x00'), 'base- route/obj/entry/route-prefix': 'F\x05\x05\x00'}, 'key':'1.26.1704016.1703992.1703995.1703980.1703978.1703979.'}

    $ ip route
    1.1.1.0/24 dev e101-001-0 proto kernel scope link src 1.1.1.1

## Configure ACL using Python

**NOTE**: Refer to the `dell-base-acl.yang` model which defines an ACL object and attributes before you configure ACL settings.

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the enum map. **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3.** Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
    'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
    'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
        cps_utils.cps_attr_types_map.add_type(key, val)

See [create_acl.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create-acl.py) to download the Python application example.

## Create ACL Table using Python
An ACL table groups entries and allows a packet to match one of the entries in the group. A packet can simultaneously match ACL entries in different tables. The table priority determines the order in which match criteria are applied.

**NOTE**: Refer to the `dell-base-acl.yang` model which defines an ACL object and attributes before you configure ACL settings.

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the enum map. **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3.** Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
    'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
    'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
        cps_utils.cps_attr_types_map.add_type(key, val)

**4.** Create the CPS object and populate the attributes.

    cps_obj = cps_utils.CPSObject(module='base-acl/table')

**5.** Set the stage and priority.

    cps_obj.add_attr ('stage', e_stg['INGRESS'])
    cps_obj.add_attr ('priority', 99)

The allowed-match-list attribute is a YANG leaf list, which takes multiple values provided with a Python list.

    cps_obj.add_list ('allowed-match-fields', [e_ftype['SRC_MAC'], e_ftype['DST_IP'], e_ftype['DSCP'], e_ftype['IN_PORT']])

**6.** Define the CPS object. 

    cps_update = ('create', cps_obj.get())

**7.** Define an add operation and object pair to the CPS transaction. **NOTE**: Each CPS transaction can hold multiple CPS operation and object pairs.

    cps_trans = cps_utils.CPSTransaction([cps_update])

**8.** Commit the transaction and verify the return value.

    r = cps_trans.commit()
    if not r:
        raise RuntimeError ("Error creating ACL Table")

**9.** Retrieve the NAS Host-Adapter ID from the ACL table. This ID is used for all operations on the ACL table.

    cps_get_val = cps_utils.CPSObject (module='base-acl/table', obj=r[0]['change'])
    tbl_id = cps_get_val.get_attr_data ('id')
    print "Successfully created ACL Table " + str(tbl_id)

See [create_acl.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create-acl.py) to download the Python application example.

### Verify ACL Table Creation using CPS get

    # cps_get_oid.py 'base-acl/table' 

    Key: 1.25.1638504.1638499.
    base-acl/table/npu-id-list = 0 base-acl/table/stage = 1
    base-acl/table/priority = 99
    base-acl/table/allowed-match-fields = 3,6,9,21 base-acl/table/id = 2

## Create ACL Entry using Python

An ACL entry is a rule that consists of a set of filters that define packets to be matched, and a set of actions to be perform4ed on the matched packets.

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the enum map. **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3.** Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
    'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
    'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
        cps_utils.cps_attr_types_map.add_type(key, val)

**4.** Import the CPS object library to convert interface name to index.

    import nas_os_utils

**5.** Create the CPS object based on the `dell-base-acl.yang` model, and define the leaf attributes.

    cps_obj = cps_utils.CPSObject(module='base-acl/entry')

**6.** Define the ACL table ID to indicate the group to which this ACL entry belongs to. The priority value determines the sequence of ACL rule lookup in the ACL table group.

    cps_obj.add_attr ('table-id', tbl_id) cps_obj.add_attr ('priority', 512)

**7.** Define the filters that the packets are to be matched to — filter attribute is a YANG nested list. The `add_embed_attr()` function is used to create multiple instances for nested lists. Each filter instance is made up of two attributes — match-type and match-value.

**NOTE**: Use the correct match-value attribute name depending on the value assigned to the match-type — use attribute name `SRC_MAC_VALUE` when match-type is `SRC_MAC`.

####Filter 1 — Match packets with a specific source MAC address

    cps_obj.add_embed_attr (['match','0','type'], e_ftype['SRC_MAC'])
    cps_obj.add_embed_attr (['match','0','SRC_MAC_VALUE','addr'], '50:10:6e:00:00:00', 2)

####Filter 2 — Match packets received on a specific port

    cps_obj.add_embed_attr (['match','1','type'], e_ftype['IN_PORT'])
    cps_obj.add_embed_attr (['match','1','IN_PORT_VALUE'], nas_os_utils.if_nametoindex('e101-001-0'))

**8.** Define actions to apply on matched packets — action attribute is a YANG nested list. The add_embed_attr() function is used to create multiple instances for nested lists. Each action instance is made up of 2 attributes - action-type and action-value.

**NOTE**: Use the correct action-value attribute name depending on the value assigned to the action-type — use attribute name `PACKET_ACTION_VALUE` when action-type is `PACKET_ACTION`.

####Action — Drop

    cps_obj.add_embed_attr (['action','0','type'], e_atype['PACKET_ACTION'])
    cps_obj.add_embed_attr (['action','0','PACKET_ACTION_VALUE'], e_ptype['DROP'])

**9**. Associate the CPS object an operation.

    cps_update = ('create', cps_obj.get())

**10.** Add the CPS operation and object pair to a new transaction. Each CPS transaction holds multiple pairs of CPS operation and object updates.

    cps_trans = cps_utils.CPSTransaction([cps_update])

**11.** Commit the transaction and verify the return.

    r = cps_trans.commit()
    if not r:
        raise RuntimeError ("Error creating MAC ACL Entry")

**12.** Retrieve the NAS Host-Adapter ID from the ACL table. This ID is used for all operations on the ACL table.

    ps_get_val = cps_utils.CPSObject (module='base-acl/entry', obj=r[0]['change'])
    mac_eid = cps_get_val.get_attr_data ('id')
    print "Successfully created MAC ACL Entry " + str(mac_eid)

See [create_acl_table.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create-acl-table.py) to download the Python application example.

### Verify ACL Entry Creation using CPS get

    # cps_get_oid.py 'base-acl/entry'

    Key: 1.25.1638505.1638428.1638429. base-acl/entry/table-id = 2
    base-acl/entry/id = 1
    base-acl/entry/match/IN_PORT_VALUE = 23
    base-acl/entry/match/type = 9
    base-acl/entry/match/SRC_MAC_VALUE/mask = ffffff000000
    base-acl/entry/match/SRC_MAC_VALUE/addr = 50106e000000
    base-acl/entry/match/type = 3
    base-acl/entry/action/PACKET_ACTION_VALUE = 1
    base-acl/entry/action/type = 3
    base-acl/entry/npu-id-list = 0
    base-acl/entry/priority = 512

## Delete ACL Entry using Python

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the enum map. **NOTE**: A CPS Python application does not automatically map the YANG model enum name to a number.

    e_stg = {'INGRESS': 1, 'EGRESS': 2}
    e_ftype = {'SRC_MAC': 3, 'DST_MAC': 4, 'SRC_IP': 5, 'DST_IP': 6, 'IN_PORT': 9, 'DSCP': 21}
    e_atype = {'PACKET_ACTION': 3, 'SET_TC': 10}
    e_ptype = {'DROP': 1}

**3.** Register the attribute type with the CPS utility for attributes with non-integer values.

    type_map = {
    'base-acl/entry/SRC_MAC_VALUE/addr': 'mac',
    'base-acl/entry/SRC_MAC_VALUE/mask': 'mac',
    }
    for key,val in type_map.items():
        cps_utils.cps_attr_types_map.add_type(key, val)

**4.** Define the table and entry ID key values and create the CPS object.

    cps_obj = cps_utils.CPSObject(module='base-acl/entry', data={'table-id': 'id': mac_eid})

**5.** Associate the object with a CPS operation.

    cps_update = ('delete', cps_obj.get())

**6.** Add the operation and object pair to a new CPS transaction.

    cps_trans = cps_utils.CPSTransaction([cps_update])

**7.** Commit the transaction.

    r = cps_trans.commit()

**8.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error deleting ACL Entry")

See [delete_acl.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete-acl.py) to download the Python application example.

## Create MAC Address Table Entry

**NOTE**: Refer to the `dell-base-l2-mac.yang` model which defines the MAC address object and attributes.

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Register the attribute type to convert between the string and byte-array format.

    cps_utils.add_attr_type("base-mac/table/mac-address", "mac")

**3.** Define the MAC address, interface index, and VLAN attributes.

    d = {"mac-address": "00:0a:0b:cc:0d:0e","ifindex": 18,"vlan": "100"}

**4.** Create a CPS object.

    obj = cps_utils.CPSObject('base-mac/table',data= d) 

**5.** Associate the operation to the CPS object.

    tr_obj = ('create', obj.get())

**6.** Create a transaction object.

    transaction = cps_utils.CPSTransaction([tr_obj])

**7.** Commit the transaction.

    ret = transaction.commit()

**8.** Verify the return value.

    if not ret:
        raise RuntimeError ("Error creating MAC Table Entry")

**NOTE**: When you do not enter a key qualifier, the target is used by default when creating an object.

See [create_mac_table.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create-mac-table.py) to download the Python application example, or see [create_mac_table.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/create-mac-table.c) to download the C application example.

### Verify MAC Address Table Entry Creation using CPS get

    # cps_get_oid.pybase-mac/query

    Key:   1.16.1048594.
    base-mac/query/ifindex   =  18
    base-mac/query/actions   =  2
    base-mac/query/static   =  1
    base-mac/query/mac-address   =  000a0bcc0d0e
    base-mac/query/vlan   =  100

## Request MAC Address Table Entry

**1.** Import the CPS and CPS object Python library.

    import cps_utils
    import cps

**2.** Register the attribute type to convert between string and byte-array format.

    cps_utils.add_attr_type("base-mac/query/mac-address", "mac") 

**3.** Define the MAC address request type.

    d = {"mac-address": "00:0a:0b:cc:0d:0e","request-type":"2"}

**4.** Associate a get operation with the CPS object.

    obj = cps_utils.CPSObject('base-mac/query',data= d)

**5.** Create an object filter list.

    filter_list = []

**6.** Add the filter object.

    filter_list.append(obj.get())

**7.** Create a list for the response.

    lst = []

**8.** Verify objects returned.

    if cps.get(filter_list,lst):

    # Check if get returned objects in the response list
    if lst:
        for ret_obj in lst:
            #  Print the returned Objects
            cps_utils.print_obj(ret_obj)
        else:
            # Empty list 
        else:
            print "No objects found" 
            raise RuntimeError ("Error Getting MAC Table Entries") 

See [get_mac_table_entry.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/get-mac-table-entry.py) to download the Python application example, or see [get_mac_table_entry.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/get-mac-table-entry.c) to download the C application example.

## Delete MAC Address Table Entry

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Register the attribute type to convert between string and byte-array format.

    cps_utils.add_attr_type("base-mac/table/mac-address", "mac") 

**3.** Define the MAC address, interface index, VLAN to delete the static address entry.

    d = {"mac-address": "00:0a:0b:cc:0d:0e", "ifindex": 18, "vlan": "100"}

**4.** Create a CPS object.

    obj = cps_utils.CPSObject('base-mac/table',data= d)

**5.** Add the operation to the object.

    tr_obj = ('delete', obj.get())

**6.** Create a transaction object.

    transaction = cps_utils.CPSTransaction([tr_obj])

**7.** Commit the transaction object.

    ret = transaction.commit()

**8.** Verify the return value.

    if not ret:
        raise RuntimeError("Error deleting entry from MAC Table")

See [delete_mac_table_entry.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete-mac-table-entry.py) to download the Python application example, or see [delete_mac_table_entry.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/delete-mac-table-entry.c) to download the C application example.

**To delete the MAC address from all VLANs, specify the `vlan` attribute and its value in the object. To delete all MAC entries from an interface, specify the `ifindex` attribute and its value in the object. To delete MAC entries from both a VLAN and member interface, specify the `vlan` and `ifindex` attributes  and their values in the object.**

**Deletion of static entries based only on VLAN, interface or a VLAN/interface combination  is not supported.  To delete a static entry, you must add the mac-address, vlan, and ifindex attributes and their values to the object.**

## Delete MAC Address Table Entries from Multiple VLANs

**1.** Import the CPS object Python library.

    import cps_utils

**2.** Define the VLANS to remove MAC address entries from.

    vlan_list=[1,2,3,4,5]

**3.** Create the CPS object.

    obj = cps_utils.CPSObject('base-mac/flush')

**4.** Add the VLAN list to the CPS object.

    count  = 0
    el = ["input/filter","0","vlan"]
    for vlan in vlan_list:
        obj.add_embed_attr(el,   vlan)
        count = count + 1
    el[1] = str(count)

**5.** Associate the operation to the object.

    tr_obj = ('rpc', obj.get())

**6.** Create a transaction object.

    transaction = cps_utils.CPSTransaction([tr_obj])

**7.** Commit the transaction object.

    ret = transaction.commit()

**8.** Verify the return value.

    if not ret:
        raise RuntimeError("Error Flushing entries from MAC Table") 

See [remove_mac_table_entry.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/remove-mac-table-entry.py) to download the Python application example, or see [remove_mac_table_entry.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/remove-mac-table-entry.c) to download the C application example.

## Publish Events

**Note**: The CPS Python API does not support a function to register a callback for published events.

**1.** Import the CPS and CPS object Python library.

    import cps
    import cps_utils

**2.** Create a handle to connect to the event service.

    handle = cps.event_connect()

**3.** Create a CPS object.

    obj = cps_utils.CPSObject('dell-base-if-cmn/if/interfaces/interface',qual='observed', data= {"ifindex":23})

**4.** Publish the object.

    cps.event_send(handle, obj.get())

See [publish_events.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/publish-events.py) to download the Python application example, or see [publish_events.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/publish-events.c) to download the C application example.