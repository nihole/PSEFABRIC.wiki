Let's refer to [New-Project-Setup](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/New-Project-Setup) questionnaire and go through it.

### 0. Operations

Q: For which operations are you going to use PSEFABRIC?
A: to manage security rules and subnets configuration

### 1. PSEFABRIC objects mapping onto the network infrastructure

**For security rules management:**

* Addresses
  * dc1_fw1 (PA): **addresses** in the global address-book 
  * dc1_sw1 (cisco L3 switch): **object-group network**
  * dc2_fw1 (cisco ASA): **object-group network**
  * dc2_sw1 (cisco L3 switch): **n/a**- we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group network**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Address-sets
  * dc1_fw1 (PA): **addresses-sets** in the global address-book 
  * dc1_sw1 (cisco L3 switch): **object-group network**
  * dc2_fw1 (cisco ASA): **object-group network**
  * dc2_sw1 (cisco L3 switch): **n/a** - we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group network**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Services
  * dc1_fw1 (PA): **applications** 
  * dc1_sw1 (cisco L3 switch): **object-group service**
  * dc2_fw1 (cisco ASA): **object-group service**
  * dc2_sw1 (cisco L3 switch): **n/a** - we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group service**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Service-sets
  * dc1_fw1 (PA): **application-sets** 
  * dc1_sw1 (cisco L3 switch): **object-group service**
  * dc2_fw1 (cisco ASA): **object-group service**
  * dc2_sw1 (cisco L3 switch): **n/a** - we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **object-group service**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here
* Applications
  * n/a
* Application-sets
  * n/a
* Policies
  * dc1_fw1 (PA): **global policy** 
  * dc1_sw1 (cisco L3 switch): **access-list line**
  * dc2_fw1 (cisco ASA): **access-list line**
  * dc2_sw1 (cisco L3 switch): **n/a** - we are not going to controll traffic here
  * dc3_r1 (cisco router with ZBF): **access-list line**
  * dc3_sw1 (cisco L2 switch): **n/a** - we are not going to controll traffic here

**For subnets management:**

* Addresses
  * dc1_fw1 (PA): n/a
  * dc1_sw1 (cisco L3 switch): sub-interface creation for e0/0
  * dc2_fw1 (cisco ASA): n/a
  * dc2_sw1 (cisco L3 switch): sub-interface creation for e0/1
  * dc3_r1 (cisco router with ZBF): n/a
  * dc3_sw1 (cisco L2 switch): sub-interface creation for e0/0
