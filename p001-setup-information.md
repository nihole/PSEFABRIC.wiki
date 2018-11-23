Let's refer to [New-Project-Setup](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/New-Project-Setup) questionnaire and go through it.

### 0. Operations

Q: For which operations are you going to use PSEFABRIC?
A: to manage security rules and subnets configuration

### 1. PSEFABRIC objects mapping onto the network infrastructure

For security rules management:

* Addresses
  * dc1_fw1 (PA): **addresses** in the global address-book 
  * dc1_sw1 (cisco L3 switch): **object-group network**
  * dc2_fw1 (cisco ASA): **object-group network **
  * dc2_sw1 (cisco L3 switch): **n/a **- we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group network**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Address-sets
  * dc1_fw1 (PA): **addresses-sets** in the global address-book 
  * dc1_sw1 (cisco L3 switch): **object-group network**
  * dc2_fw1 (cisco ASA): **object-group network **
  * dc2_sw1 (cisco L3 switch): **n/a** - we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group network**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Services
  * Services for PA
  * Filters for ACI
* Service-sets
  * Service groups for PA
  * Subjects for ACI
* Applications
  * Applications for PA
  * n/a for ACI
* Application-sets
  * Application groups for PA
  * n/a for ACI
* Policies
  * Security rules for PA
  * Contracts for ACI