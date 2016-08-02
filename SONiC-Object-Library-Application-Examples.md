This information explains how to write Python and C/C++ applications using the SONiC Object Library, and contains links to directly download application examples.

##Python Examples

* [[VLAN Application Examples]]
* [[IP Addressing Application Examples]]
* [[Routing Application Examples]]
* [[ACL Application Examples]]
* [[MAC Address Table Application Examples]]
* [[Publish Events Application Examples]]

## C/C++ Examples

* [[MAC Address Table Application Examples]]
* [[Publish Events Application Examples]]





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