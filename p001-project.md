We have the network shown in the figure below, and I will demonstrate here how to setup PSEFABRIC for this.

![UNL Sheme](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/UNL_LAB.png)

### Design brief description
List of data-centers:

* DC1
* DC2
* DC3

List of equipment:

* dc1_sw1 - cisco L3 switch
* dc1_fw1 - juniper SRX
* dc2_fw1 - cisco ASA
* dc2_sw1 - cisco l2 switch
* dc3_sw1 - cisco l2 switch
* dc3_fw1 - cisco router with ZBF

Logical Segmentation:

* DC1
  * VRFs on dc1_sw1 with 0/0 towards dc1_fw1
  * Security Zones on dc1_fw1
  * trunk between dc1_fw1 and dc1_sw1. VRF - VLAN - Security Zone correspondence. 
* DC2
  * VLANs on dc2_sw1
  * Security Zones on dc1_fw1
  * trunk between dc1_fw1 and dc1_sw1. VRF - VLAN - Security Zone correspondence. 

Let's refer to [New-Project-Setup](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/New-Project-Setup) questionnaire and go through it.

### 0. Operations

Q: For which operations are you going to use PSEFABRIC?
A: to manage security rules and subnets configuration

### 1. PSEFABRIC objects mapping onto the network infrastructure


