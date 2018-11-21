### CONFD
In our examples, we use a free version of Tail-f ConfD Management Agent.
(http://www.tail-f.com)
This engine provides all necessary configuration management services we usually have with network equipment.
Here some of them:
* transaction management
* session management
* rule-based access control
* redundancy/replication
* validation of input data
* rollback management
* upgrades/downgrades
* aaa services

It also provides a set of interfaces and protocols for administration:
* cli (ssh, telnet)
* netconf
* snmp
* rest
* http 
* cli

The entire configuration of a PSEFABRIC is performed by the configuration of this engine.
It is thanks to this element that the administrator gets an impression that he works with a network fabric.

Configuration Management Engine is an essential part of the PSEFABRIC, but it is not a part of this project except one element.
This element is YANG data model. We use it to describe a PSEFABRIC configuration model structure. This way we may create cisco-like or juniper-like etc. configuration model or create something new one.  

### YANG

We have the next configuration objects in this implementation of PSEFABRIC:

* structure
* addresses
* address-sets
* services
* service-sets
* application
* application-sets
* policy

This scheme describes the relationships between them:

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/initial_relation.png)

See [p001 example 0](https://github.com/nihole/PSEFABRIC/wiki/p001-example-0)

psefabric-types.yang    
structure.yang
addresses.yang
services.yang
applications.yang    
policy.yang  