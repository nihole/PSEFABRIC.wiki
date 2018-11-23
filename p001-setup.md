Now we have enough information to

1. change **YANG** files according to PSEFABRIC interface we want to use
2. fill out the **Vocabulary** with new parameters and names of Structure Elements
3. create dictionaries in **psef_logic.py** in accordance with PSEFABRIC Logic
4. create **templates** for each command used in psef_logic.py
5. describe equipment in **host_to_type.py**
6. create **encapsulation scripts**, if necessary, to adapt configuration to the automation tools or equipment interface
7. crate **configuration download scripts** or integrate PSEFABRIC with an existing automation solution

### 1. YANG

* Add PSEFABRIC Structure types in psefabric-types.yang (data-centers, VRFs, equipment, interfaces, VLANs):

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
* Change structure.yang file with new Structure Elements:

```
 container structure {
	  leaf-list data-centers {
		  type types:dc;
	  }
	  leaf-list VRFs {
		  type types:vrf;
	  }
	  leaf-list zones {
		  type types:zone;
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

* Change parameter and structure names for all PSEFABRIC objects (addresses.yang, services.yang, policies.yang). For example for addresses:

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