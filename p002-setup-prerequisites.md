Let's refer to [New Project Setup Prerequisites](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/New-Project-Setup-Prerequisites) questionnaire and go through it.

### 0. Operations

We are going to implement PSEFABRIC to manage security rules only.

### 1. Describe the equipment types

* pa_panorama - Palo Alto Panorama
* apic_aci_dc1 - Cisco APIC
* apic_aci_dc2 - Cisco APIC

### 2. PSEFABRIC objects mapping onto the network infrastructure

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/p002_object_mapping.png)

“-” means that we do not have a mapping of this object to this device.

Sometimes for the same PSEFABRIC object in some cases, we have the correspondent object for the particular equipment but for other cases, we don't have.

For example, for the PSEFABRIC address object we have 2 different options:
* it corresponds to ACI EP and address-object on PA
* it corresponds to some aggregation subnet represented as address-object on PA side but we don’t have any EP on the ACI side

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


* epg-addrset (address-set parameter)
  * `'true'` means that this address-set object corresponds to some EPG 
  * `'false'` means that this PSEFABRIC address-set object is only related to address-group created on PA side and doesn't correspond to any EPG on the ACI side. 

* epg-plc (policy parameter)
  * `'true'` means that only address-sets with `epg-addrset == 'true'` may participate in this policy
  * `'false'` means that only address-sets with `epg-addrset == 'false'` may participate in this policy


### 5. Global Logic

Essential conditions:
* we don't create EP, EPG, and filters on ACI side. We consider that they are pre-configured.
* we use EPG and filters for ACI contracts creation

For each PSEFABRIC configuration creation/deleting/change action has to be described.

Change is considered as "delete/create new" (this does not mean that the final equipment configuration will actually delete the object, and then create a new one). Thus, we have to take into account creation and deleting only. 

**For security rules management:**

* Addresses creation/deleting 
* Address-sets creation/deleting 
* Services creation/deleting 
* Service-sets creation/deleting creation/deleting 
* Application
* Application-sets
* Policies

These command names are arbitrary. Later they will be associated with templates that provide real configuration commands for the equipment.

### 6. Configuration data format

We will use cli for cisco devices configuration and xml for the juniper devices.

### 7. Templates

See jtemplates.py and ctemplates.py

### 8. Uploading tools

We will use perl scripts for uploading configuration.
See cload_txt.pl  jload_xml.pl  load_all.pl  SendCommands.pm scripts.