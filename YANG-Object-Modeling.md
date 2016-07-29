This information describes how the SONiC NAS Host-Adapter uses YANG data models to define the contents of objects used to configure and retrieve information from the system using the SONiC Object Library APIs.

A YANG model consists of types (typedef, groupings, and enums), containers (container, list, choice, and case), and properties (leaf and leaf-list). See [YANG - A Data Modeling Language for the Network Configuration Protocol](https://tools.ietf.org/html/rfc6020) for more information.

Each property in the YANG container is an object attribute. List containers nested in a YANG model are treated as multiple instances of embedded attributes. CPS also supports defining a separate CPS object from each nested container.

Using YANG-modeled data, the SONiC Object Library YANG parser generates:

* A C/C++ header file containing:
 * YANG model name
 * Type definitions extracted from the model
 * Enumerations found in the model
 * Enumeration of any YANG container or properties (leaf, leaf-list, container, list, and so on) found in the model
* A Python C extension library containing CPS object metadata and YANG name-to-SONiC Object Library ID mapping information

In a C/C++ application, include the generated C header to use the object key and attribute identifiers to create or delete objects and set values for each attribute. In a Python application, use the YANG module, and object and attribute names directly. The SONiC Object Library Python engine automatically uses the extension library to derive the corresponding identifiers for these names.

Python values present in the top-level dictionary:

* data
* key
* operation