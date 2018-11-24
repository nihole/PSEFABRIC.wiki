Let's refer to [New Project Setup Prerequisites](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/New-Project-Setup-Prerequisites) questionnaire and go through it.

### 0. Operations

We are going to implement PSEFABRIC to manage security rulesonly.

### 1. Describe the equipment types

* pa_panorama - Palo Alto Panorama
* apic_aci_dc1 - Cisco APIC
* apic_aci_dc2 - Cisco APIC

### 2. PSEFABRIC objects mapping onto the network infrastructure

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_object_mapping.png)

“-” means that we do not have a mapping of this object to this device.

Thus, we don't have any objects representing applications or application-sets on ACI.

But sometimes for the same PSEFABRIC object in some cases, we have the correspondent object for the particular equipment but sometimes we don't.

For example, for the PSEFABRIC address object we have 2 different options:
* it corresponds to ACI EP and address-object on PA
* it corresponds to some aggregation subnet represented as address-object on PA side but we don’t have any EP on ACI side

or in case of the PSEFABRIC policy object we have 2 possibilities:
* in case of intra-zone traffic, a contract will be created on the ACI side (and not on the PA side)
* for all others traffic flows policy rules will be created on PA (and not on the ACI side)

Sometimes it follows from Global Logic (for policies from the example above), sometimes we have to directly inform PSEFABRIC via parameters (see below).

### 3. Network Logical Segmentation

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_logical_segmentation.png)


### 4. Object parameters

* Addresses
  * addr_par_1 -> configure-addr
  * addr_par_3 -> pa-address-obj-name

* Address-sets
  * addrset_par_1 -> configure-addrset
  * addrset_par_2 -> epg-addrset
  * addrset_par_3 -> pa-address-grp-name
  * addrset_par_4 -> aci-epg-name
  * addrset_par_5 -> path

* Services
  * svc_par_1 -> configure-svc
  * svc_par_3 -> pa-service-name
  * svc_par_4 -> aci-filter-name

* Service-sets
  * svcset_par_1 -> configure-svcset
  * svcset_par_3 -> pa-service-grp-name
  * svcset_par_4 -> aci-subject-name

* Applications
  * app_par_1 -> configure-app
  * app_par_3 -> pa-application-name

* Application-sets
  * appset_par_1 -> configure-appset
  * appset_par_3 -> pa-application-grp-name

* Policies
  * plc_par_1 -> configure-plc
  * plc_par_2 -> epg-plc
  * plc_par_3 -> pa-policy-name
  * plc_par_4 -> aci-contract-name

Parameters description:

These parameters will be used to inform PSEFABRIC if we need to configure the correspondent objects or not:
* configure-addr 
* configure-addrset 
* configure-svc
* configure-svcset 
* configure-app
* configure-appser

We want to use different names for PSEFABRIC objects for Palo Alto FWs and Cisco ACI. For this purpose the next object parameters are used:

* For ACI objects:
  * aci-epg-name
  * aci-filter-name
  * aci-subject-name
  * aci-contract-name
* For PA objsects:
  * pa-address-obj-name
  * pa-address-grp-name
  * pa-service-name
  * pa-service-grp-name
  * pa-application-name
  * pa-application-grp-name
  * pa-policy-name

There is also one important notes here. 




`addr_par_1 -> configure-addr` means that the name of the first parameter for address object will be 'configure-addr'. This parameter will be used to inform PSEFABRIC if we want to configure this object or not.

`addr_par_2 -> aggregation-addr` means that the name of the second parameter for address object will be 'aggregation-addr'. This parameter will be used to inform PSEFABRIC if this address is a network aggregation or not.

### 5. Global Logic

For each PSEFABRIC configuration creation/deleting/change action has to be described.

Change is considered as "delete/create new" (it doesn't mean that outcome real configuration will really delete the object and after that create new one). So we have to take into account creation and deleting only. 

**For security rules management:**

* Addresses creation/deleting 
  * dc1_sw1, dc2_fw1, dc3_r1: **cisco_create_address/cisco_delete_address**
  * dc1_fw1: **srx_create_address/srx_delete_address**
* Address-sets creation/deleting 
  * dc1_sw1, dc2_fw1, dc3_r1: **cisco_create_address_set/cisco_delete_address_set**
  * dc1_fw1: **srx_create_address_set/srx_delete_address_set**
* Services creation/deleting 
  * dc1_sw1, dc2_fw1, dc3_r1: **cisco_create_service/cisco_delete_service**
  * dc1_fw1: **srx_create_application/srx_delete_application**
* Service-sets creation/deleting creation/deleting 
  * dc1_sw1, dc2_fw1, dc3_r1: **cisco_create_service_set/cisco_delete_service_set**
  * dc1_fw1: **srx_create_application_set/srx_delete_applciation_set**
* Application
  * n/a
* Application-sets
  * n/a
* Policies
  * if source and destination data-centers are different then
    * if destination data-center is DC1 then
      * dc1_fw1: **srx_create_policy/srx_delete_policy**
      * dc1_sw1: **cisco_create_access/cisco_delete_access**
    * if destination data-center is DC2 then
      * dc2_fw1: **asa_create_policy/asa_delete_policy**
    * if destination data-center is DC3 then
      * dc1_r1: **zbf_create_policy/zbf_delete_policy**
  * if source and destination data-centers are the same but source and destination VRFs are different then
    * if data-center is DC1 (any source/destination VRFs) then
       * dc1_fw1: **srx_create_policy/srx_delete_policy**
       * dc1_sw1: **cisco_create_access/cisco_delete_access**
    * if data-center is DC2 (any sorce/destination VRFs) then
       * dc2_fw1: **asa_create_policy/asa_delete_policy**
    * if data-center is DC2 then
       * n/a
  * if source and destination data-centers are the same and source and destination VRFs are the same then
    * if data-center is DC1 (any VRF):    
       * dc1_sw1: **cisco_create_access/cisco_delete_access**
    * if data-center is DC2 (any VRF) then: 
       * nothing
    * if data-center is DC3 then: 
       * nothing

**For subnets management:**

* Addresses creation/deleting 
  * if Structure Elemenet _device_ is 'dc1_sw1' and parameter _aggregation-addr_ is 'false' then
    * if delete then
       * cisco_remove_vlan_to_trunk
       * cisco_delete_svi
       * cisco_delete_vlan
    * if create then
       * cisco_create_vlan
       * cisco_create_vlan_to_trunk
       * cisco_create_svi
The same for 'dc1_sw2' and for 'dc1_sw3'

These command names are arbitrary. Later they will be associated with templates that provide real configuration commands for the equipment.

### 6. Configuration data format

We will use cli for cisco devices configuration and xml for the juniper devices.

### 7. Templates

See jtemplates.py and ctemplates.py

### 8. Uploading tools

We will use perl scripts for uploading configuration.
See cload_txt.pl  jload_xml.pl  load_all.pl  SendCommands.pm scripts.