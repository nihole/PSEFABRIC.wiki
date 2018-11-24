![UNL Sheme](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_design.png)

### List of data-centers:

* DC1
* DC2

The diagram above shows only one data center.
The second one is designed in the same way.

### List of equipment:

We do not want to manage MPLS equipment, so we will skip it.

We have the situation here when between PSEFABRIC and real equipment control planes we have vendors management systems: Palo Alto Panorama and Cisco ACI APIC.

That is why from the PSEFABRIC perspective it is not necessary to know about real device management (how to access, command syntax) and only Panorama and APIC should be described in host_to_type.py file.

host['panorama'] = 'pa_panorama'
    host['apic_aci_dc1'] = 'cisco_aci'
    host['apic_aci_dc2'] = 'cisco_aci'

* pa_panorama - Palo Alto Panorama
* apic_aci_dc1 - Cisco APIC
* apic_aci_dc2 - Cisco APIC

### Logical Segmentation:

We have the next hierarchical segmentation:
* data-center
  * area
    * zone
      * subzone

**Segmentation correspondence for different equipment:**
![UNL Sheme](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_seg_table.png)

### Routing

* BGP between data-centers (between dc1_fw1, dc2_fw2, dc3_r1)
* OSPF inside DC
* Mutual redistribution between OSPF and BGP
* Static route 0/0 towards local FWs from each VRF (for dc1_sw1, dc2_sw2) and for dc3_sw3