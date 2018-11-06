Along with [Psefbric Management Data Flow Model](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Management-Data-Flow-Model) and [Structure](https://github.com/nihole/PSEFABRIC/wiki/Structure) the `Global Logic` is a fundamental concept of PSEFABRIC. 

To understand this point answer the question: "what we have to do if we want to automate some operations in our network?"
Fist of all, of course, we need to describe the algorithm how the automation will work.
We have the same situation here. 

In our case, we use python dictionaries for this purpose.
For example this part of code describes what PSEFABRIC has to do when we add or remove address with structure parameters: 
```
dc = DC1
vlan = any (not equal 0)
```
```python
def mult_dict_address():
  ...
  mult[('DC1', 'vlan')][0]['eq_addr'] = 'dc1_sw1'
  ...
  mult[('DC1', 'vlan')][0]['cmd']['rm'].append('ctemplates.cisco_remove_vlan_to_trunk')
  mult[('DC1', 'vlan')][0]['cmd']['rm'].append('ctemplates.cisco_delete_svi')
  mult[('DC1', 'vlan')][0]['cmd']['rm'].append('ctemplates.cisco_delete_vlan')
  mult[('DC1', 'vlan')][0]['cmd']['rm'].append('ctemplates.cisco_delete_address')
  mult[('DC1', 'vlan')][0]['cmd']['ad'].append('ctemplates.cisco_create_vlan')
  mult[('DC1', 'vlan')][0]['cmd']['ad'].append('ctemplates.cisco_create_svi')
  mult[('DC1', 'vlan')][0]['cmd']['ad'].append('ctemplates.cisco_create_address')
  mult[('DC1', 'vlan')][0]['cmd']['ad'].append('ctemplates.cisco_add_vlan_to_trunk')
  ...
  return (mult)
```
So we require the next sequences of actions with dc1_sw1 as a result of adding or removal of an address:
* in case of removal
```python
ctemplates.cisco_remove_vlan_to_trunk
ctemplates.cisco_delete_svi
ctemplates.cisco_delete_vlan
ctemplates.cisco_delete_address
```
* in case of adding
```python
ctemplates.cisco_create_vlan
ctemplates.cisco_create_svi
ctemplates.cisco_create_address
```