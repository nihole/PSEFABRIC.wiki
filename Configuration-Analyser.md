### Resolving Element

This concept is important for the Multiplexer layer.

### Vocabulary

See [Layer 1](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Management-Engine)

### Correction

Python functions: 

* cda.dict_correct
* cda.default_change

We have one important task in this layer. 
When we adjust PSEFABRIC for the new project we must remember about it.

Structure and parameters names used in the PSEFABRIC code are fixed:
These are:

* Structure: str_1, str_2, ..., str_9, vlans
* Address objects parameters: 
  * addr_par_1 
  * addr_par_2
  * ...
  * addr_par6
* Address sets parameters: 
  * addrset_par_1
  * addrset_par_2
  * ...
  * addrset_par6
* Services parameters:  
  * svc_par_1
  * svc_par_2
  * ...
  * svc_par6
* Service sets parameters:
  * svcset_par_1
  * svcset_par_2
  * ...
  * svcset_par6
* Application parameters:
  * app_par_1
  * app_par_2
  * ...
  * app_par6
* Application sets parameters:
  * appset_par_
  * appset_par_2
  * ...
  * appset_par6
* Policies parameters:
  * plc_par_1
  * plc_par_2
  * ...
  * plc_par_6

If we want to use other names in COND interface (YANG configuration) then we have to use vocabulary to let PSEFABRIC be aware of it. Using this vocabulary PSEFABRIC transforms interface names to the predefined ones.

See file $PROJECT/PSEF_SCRIPTS/vocabulary.py in the examples.


### Addition

Python functions:

* cda.application_full
* cda.service_full
* cda.address_full
* cda.psef_full

The idea is that objects that have some child objects (destinations, service sets, application sets, policies) add complete information associated with these child objects. 

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/psef_conf_policy_full.png)

### Diff

Python functions:

* DeepDiff from python module deepdiff
* cda.diff_dict

Creates python dictionary with change information (a difference between new and old PSEFABRIC configuration)

### Indexing



![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/indexing.png)