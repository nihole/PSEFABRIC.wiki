Now we have enough information to

1. change **YANG** files according to PSEFABRIC interface we want to use
2. fill out the **Vocabulary** with new parameters and names of Structure Elements
3. create dictionaries in **psef_logic.py** in accordance with PSEFABRIC Logic
4. create **templates** for each command used in psef_logic.py
5. describe equipment in **host_to_type.py**
6. create **encapsulation scripts**, if necessary, to adapt configuration to the automation tools or equipment management interface

We will use copy & paste for Palo Alto Panorama configuration and Postman application for the REST request to ACI. Thus, we don't need to create **configuration uploading scripts** or integrate PSEFABRIC with an existing automation solution

### 1. YANG

See [YANG Folder](https://github.com/nihole/PSEFABRIC/tree/master/PROJECTS/p002/PSEF_YANG)

* Add PSEFABRIC Structure Element types in **psefabric-types.yang** (data-centers, VRFs, equipment, interfaces, VLANs):

```
 typedef dc {
	  type string;
  }
  typedef vrf {
	  type string;
  }
  typedef zone {
	  type string;
  }
  typedef eq {
	  type string;
  }
  typedef interface {
	  type string;
  }
```
* Change **structure.yang** file with new Structure Elements:

```
 container structure {
	  leaf-list data-centers {
		  type types:dc;
	  }
	  leaf-list VRFs {
		  type types:vrf;
	  }
	  leaf-list equipment {
		  type types:eq;
	  }
	  leaf-list  interfaces {
		  type types:interface;
	  }	  
	  list vlans {
		  key vlan-name;
		  leaf vlan-name {
			  type string;
		  }
		  leaf vlan-number {
			  type int16 {
			  range "0..4095";  
			  }
		  }
	  }
  }
``` 

* Change parameter and structure names for all PSEFABRIC objects (**addresses.yang, services.yang, policies.yang**). For example for addresses:

```
list addresses {
	  key address-name;
	  leaf address-name {
		  mandatory true;
		  type string;
	  }
	  leaf ipv4-prefix {
		  mandatory true;
		  type ietf:ipv4-prefix;
		  description
			  "ipv4 prefix";
  	  }
	  container parameters {
		  leaf configure-addr {
			  default true;
			  type boolean;
		  }
		  leaf aggregation-addr {
			  default false;
			  type boolean;
		  }
	  }
	  container structure {
		  leaf dc {
			  type leafref {
				  path "/structure:structure/structure:data-centers";
			  }
			  mandatory true;
		  }
		  leaf vrf {
			  type leafref {
				  path "/structure:structure/structure:VRFs";
			  }
			  mandatory true;
		  }
		  leaf device {
			  type leafref {
				  path "/structure:structure/structure:equipment";
			  }
			  mandatory true;
		  }
		  leaf interface {
			  type leafref {
				  path "/structure:structure/structure:interfaces";
			  }
			  mandatory true;
		  }
		  leaf vlan {
			  type leafref {
				  path "/structure:structure/structure:vlans/structure:vlan-number";
			  }
		  }
	  }
```

### 2. vocabulary.py


* Describe all structure and parameter'names.

```
par_voc = {}
par_voc['addr_par_1'] = 'configure-addr'
par_voc['addr_par_2'] = 'aggregation-addr'
par_voc['addr_par_3'] = 'addr_par_3'
par_voc['addr_par_4'] = 'addr_par_4'
par_voc['addr_par_5'] = 'addr_par_5'
par_voc['addr_par_6'] = 'addr_par_6'

par_voc['addrset_par_1'] = 'configure-addrset'
par_voc['addrset_par_2'] = 'addrset_par_2'
par_voc['addrset_par_3'] = 'addrset_par_3'
par_voc['addrset_par_4'] = 'addrset_par_4'
par_voc['addrset_par_5'] = 'addrset_par_5'
par_voc['addrset_par_6'] = 'addrset_par_6'

par_voc['svc_par_1'] = 'configure-svc'
par_voc['svc_par_2'] = 'svc_par_2'
par_voc['svc_par_3'] = 'svc_par_3'
par_voc['svc_par_4'] = 'svc_par_4'
par_voc['svc_par_5'] = 'svc_par_5'
par_voc['svc_par_6'] = 'svc_par_6'

par_voc['svcset_par_1'] = 'configure-svcset'
par_voc['svcset_par_2'] = 'svcset_par_2'
par_voc['svcset_par_3'] = 'svcset_par_3'
par_voc['svcset_par_4'] = 'svcset_par_4'
par_voc['svcset_par_5'] = 'svcset_par_5'
par_voc['svcset_par_6'] = 'svcset_par_6'

par_voc['app_par_1'] = 'configure-app'
par_voc['app_par_2'] = 'app_par_2'
par_voc['app_par_3'] = 'app_par_3'
par_voc['app_par_4'] = 'app_par_4'
par_voc['app_par_5'] = 'app_par_5'
par_voc['app_par_6'] = 'app_par_6'

par_voc['appset_par_1'] = 'configure-appset'
par_voc['appset_par_2'] = 'appset_par_2'
par_voc['appset_par_3'] = 'appset_par_3'
par_voc['appset_par_4'] = 'appset_par_4'
par_voc['appset_par_5'] = 'appset_par_5'
par_voc['appset_par_6'] = 'appset_par_6'

par_voc['plc_par_1'] = 'plc_par_1'
par_voc['plc_par_2'] = 'plc_par_2'
par_voc['plc_par_3'] = 'plc_par_3'
par_voc['plc_par_4'] = 'plc_par_4'
par_voc['plc_par_5'] = 'plc_par_5'
par_voc['plc_par_6'] = 'plc_par_6'


str_voc = {}
str_voc['str_1'] = 'dc'
str_voc['str_2'] = 'vrf'
str_voc['str_3'] = 'str_3'
str_voc['str_4'] = 'str_4'
str_voc['str_5'] = 'str_5'
str_voc['str_6'] = 'device'
str_voc['str_7'] = 'interface'
str_voc['str_8'] = 'str_8'
str_voc['str_9'] = 'str_9'

par_rvoc = dict((v,k) for k,v in par_voc.iteritems())
str_rvoc = dict((v,k) for k,v in str_voc.iteritems())
```

* Important.Structure Elements participating in Resolving Element should be the values of the keys `'str_1'`, `'str_2'`, `'str_3'`, `'str_4'`. In our example these are 'dc', 'vrf':

```
str_voc['str_1'] = 'dc'
str_voc['str_2'] = 'vrf'
str_voc['str_3'] = 'str_3'
str_voc['str_4'] = 'str_4'
```

### 3. psef_logic.py


One example. Let's consider condition:

* Policies
  * if the source and the destination data-centers are different then
    * if destination data-center is DC1 then
      * dc1_fw1: **srx_create_policy/srx_delete_policy**
      * dc1_sw1: **cisco_create_access/cisco_delete_access**
  * if the source and destination data-centers are same but source and destination VRFs are different then
    * if dc is DC1 (any source/destination VRFs) then
       * dc1_fw1: **srx_create_policy/srx_delete_policy**
       * dc1_sw1: **cisco_create_access/cisco_delete_access**

In psef_logic.py this part looks like:

```
if (dst_dc == 'DC1'):
        mult.append({})
        mult[0]['eq_addr'] = 'dc1_sw1'
        mult[0]['eq_parameter'] = ''
        mult[0]['cmd'] = {}
        mult[0]['cmd']['ad'] = []
        mult[0]['cmd']['rm'] = []
        mult[0]['cmd']['ad'].append('ctemplates.cisco_create_access')
        mult[0]['cmd']['rm'].append('ctemplates.cisco_delete_access')
        if (not (same_dc_flag and same_vrf_flag)):
            # May be some logic based on par1, par2, ... value
            mult.append({})
            mult[1]['eq_addr'] = 'dc1_fw1'
            mult[1]['eq_parameter'] = ''
            mult[1]['cmd'] = {}
            mult[1]['cmd']['ad'] = []
            mult[1]['cmd']['rm'] = []
            mult[1]['cmd']['ad'].append('jtemplates.srx_create_policy')
            mult[1]['cmd']['rm'].append('jtemplates.srx_delete_policy')
```

### 4. Templates

We have to use vendor/equipment configuration syntax to create templates.

For this we use python scripts.

See files: **ctemplates.py** (cisco) and **jtemplates.py** (juniper).

Example:

For commands cisco_create_vlan, cisco_delete_vlan we use templates:

```
######## vlan ###########

def cisco_create_vlan (name, ipv4_prefix, vlan, vrf, interface):
    config_txt = '''
vlan %s
name %s''' % (vlan, name)
    return config_txt

def cisco_delete_vlan (name, ipv4_prefix, vlan, vrf, interface):
    config_txt = '''
no vlan %s''' % vlan
    return config_txt
```

### 5. host_to_type.py


```
def host_to_type():
    host = {}
    host['dc1_sw1'] = 'cisco_l3sw'
    host['dc1_fw1'] = 'juniper_srx'
    host['dc2_fw1'] = 'cisco_asa'
    host['dc2_sw1'] = 'cisco_l3sw'
    host['dc3_sw1'] = 'cisco_l2sw'
    host['dc3_r1'] = 'cisco_router'
    return host
```

### 6. Encapsulation scripts

Due to we are not going to use any intermediate auromation tools these files are pretty simple:

* For juniper equipment (**juniper_cfg_correction.py**):

```  
def juniper_xml_correction(cfg_xml):

    config_ = '<configuration>' + '\n' + cfg_xml  + '\n' + '</configuration>'

    return config_
```

* For cisco equipment (**cisco_cfg_correction.py**):

```
def cisco_cli_correction(cfg_txt):

    config_ = 'conf t' + '\n' + cfg_txt + '\n' + 'exit' + '\n'
#    config_ = str_annihilation.str_annihilation('conf t' + '\n' + cfg_txt + '\n' + 'exit' + '\n')

    return (config_)
```

### 7. Uploading scripts

We follow the semi-automation approach in p001 (see [Configuration Loader](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Loader))

For more details see **cload_txt.pl jload_xml.pl load_all.pl SendCommands.pm** scripts.