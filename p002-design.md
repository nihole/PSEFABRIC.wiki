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

* MPLS between data-centers and between areas
* BGP inside DC
* PA advertises default route towards each ACI VRF
* For each VRF ACI advertises all specific prefixes towards PA
* ACI is a default gateway for all overlay subnets

### Security

* ACI contracts
  * control only inter-subzone traffic (inside the same data-center, area and zone)
  * permit ANY for ACI <-> PA traffic (will be controlled on PA side)
* PA policies
  * implemented for all inter-zone traffic and as result due to hierarchical logical segmentation for all inter-area and inter-dc traffic.
  * for inter-zone traffic inside the same area one security rule should be created (from source to destination zone)
  * for inter-area traffic two security rules should be created
    * on the source VSYS: from source zone towards SZ-outside zone with specific source and destination address-groups but with 'any' services/applications
    * on the destination VSYS: from SZ-outside zone towards the destination zone with specific source and destination address-groups and specific service/application (if needed)
    