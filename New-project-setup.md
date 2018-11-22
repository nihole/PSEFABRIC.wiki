## What information we have to get?

Refer to [Project setup tools](https://github.com/nihole/PSEFABRIC/wiki/Detailed-Implemetation-Scheme).
Actually, implementation of PSEFABRIC means the creation of

* YANG (YANG files)
* Vocabulary
* Resolving Element
* PSEFABRIC Logic
* Templates
* Host to equipment type mapping
* Encapsulation scripts
* Loading scripts

We also usually need to slightly modify the cfg.cfg and mult_cfg scripts according to the used network equipment types.

## What questions we have to answer during implementation?

### Operations
For which operations are we going to use PSEFABRIC? 

  * security rules management
  * subnets management
  * VMs creation/deleting
  * Load Balancing VSs creation/deleting
  * ...

For example, in the p001 project, we use it to manage the security rules and configure the subnet, but in the p002 project, only for security management.

### Network Logical Segmentation
We need to create PSEFABRIC Structure. 

For this purpose, we have to answer the next questions:
* Which network logical entities are essential for the decision-making process at Demultiplexer layer? Examples:
  * in the p001 project: data-centers, VRFs, security zones, devices, interfaces, VLANs
  * in the p002 project: data-centers, areas, zones, sub-zones
* Which structure elements will make up the Resolver Element? Examples:
  * in the p001 project: data-centers, VRFs, security zones
  * in the p002 project: data-centers, areas, zones, sub-zones

### PSEFABRIC objects mapping on the network infrestructure

We have the next objects on PSEFABBRIC:

* Addresses
* Address-sets
* Services
* Service-sets
* Application
* Application-sets
* Policies

We may have different vendors and different type of equipment in our network. We have to map all these entities on our real network.

For example, for the project p002 we have 2 kinds of equipment: Palo Alto FWs and Cisco ACI. And the mapping is:

 