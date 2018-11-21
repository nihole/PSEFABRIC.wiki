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

### PSEFABRIC Interface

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

This approach is usual for some vendors (Palo Alto, Juniper for example). And you can see that PSEFABRIC cli interface is similar to Juniper or Palo Alto FWs cli interfaces (see [p001 example 0](https://github.com/nihole/PSEFABRIC/wiki/p001-example-0)).

It is assumed that these relations should not be changed, but there are a few things which may be adapted to the specific project:
 
* structure elements (see [structure](https://github.com/nihole/PSEFABRIC/wiki/structure))
  * PSEFABRIC structure elements represent the logical segmentation of the underlying network infrastructure
* objects parameters
  * each object can have up to 8 parameters which may be used for configuration 
  * two first parameters are the logical type and 6 others are the string type
 

### YANG

CONFD Interface is programmed via 6 YANG files located in $PROJECT/PSEF_YANG folder:  

psefabric-types.yang    
structure.yang
addresses.yang
services.yang
applications.yang    
policy.yang

For each project, these files may be changed in accordance with specific interface requirements for 
this particular project.

### Vocabulary

Every time we change the names of the PSEFABRIC structural elements or object parameters name we have to let PSEFABRIC be aware of it. The dictionaries located in $PROJECT/PSEF_SCRIPTS/vocabulary.py are used for this:

* par_voc
* str_voc
* par_rvoc
* str_rvoc

str_rvoc and par_rvoc are reverse dictionaries for str_voc and par_voc:

```
par_rvoc = dict((v,k) for k,v in par_voc.iteritems())
str_rvoc = dict((v,k) for k,v in str_voc.iteritems())
```