![UNL Sheme](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_design.png)

### List of data-centers:

* DC1
* DC2

The diagram above shows only one data center.
The second one is designed in the same way.

### List of equipment:

* Palo Alto FWs
* Palo Alto Panorama
* Cisco ACI

We have the situation here when between PSEFABRIC and real equipment control planes we have vendors management systems: Palo Alto Panorama and Cisco ACI APIC.

That is why from the PSEFABRIC perspective it is not necessary to know about real device management (how to access, command syntax) and only Panorama and APIC should be described in host_to_type.py file.

host['panorama'] = 'pa_panorama'
    host['apic_aci_dc1'] = 'cisco_aci'
    host['apic_aci_dc2'] = 'cisco_aci'

* pa_panorama - Palo Alto Panorama
* apic_aci_dc1 - Cisco APIC
* apic_aci_dc2 - Cisco APIC

### Logical Segmentation:

* DC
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