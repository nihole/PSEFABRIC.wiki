![UNL Sheme](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_design.png)

### List of data-centers:

* DC1
* DC2

The diagram above shows only one data center.
The second one is designed in the same way.

### List of equipment:

* Palo Alto FWs
* Cisco ACI

There may also be some vendors management systems between PSEFABRIC and real equipment control planes, such as Palo Alto Panorama or Cisco ACI APIC (see p002 project).

### Logical Segmentation:

* DC1
  * VRFs on dc1_sw1: VRF1, VRF2, VRF3 
  * Security Zones on dc1_fw1: VRF1, VRF2, VRF3, untrust
  * trunk between dc1_fw1 and dc1_sw1. VLANs: 101 (VRF1), 102 (VRF2), 103 (VRF3)
  * subinterfaces on dc1_sw1 e0/0 for overlay subnetworks: VLANs 111, 112 (VRF2); 121, 122 (VRF2); 131, 132 (VRF3)
* DC2
  * VRFs on dc2_sw1: TRUST, DMZ 
  * Security Zones on ASA: TRUST, DMZ, outside
  * trunk between ASA and dc2_sw1. VLANs: 201 (DMZ), 202 (TRUST)
  * subinterfaces on dc2_sw1 e0/1 for overlay subnetworks: VLANs 211, 212 (DMZ); 221, 222 (TRUST)
* DC3
  * Security Zones on dc3_r1: trust, untrust
  * p2p L3 link between dc3_r1 and dc3_sw1
  * subinterfaces on dc3_sw1 e0/0 for overlay subnetworks: VLANs 311, 312 (DMZ)

### Routing

* BGP between data-centers (between dc1_fw1, dc2_fw2, dc3_r1)
* OSPF inside DC
* Mutual redistribution between OSPF and BGP
* Static route 0/0 towards local FWs from each VRF (for dc1_sw1, dc2_sw2) and for dc3_sw3