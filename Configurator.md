**module cfg**

The goal of this layer is real equipment (MO) configuration creation.

### Configuration Creation

python function:

* cfg.cfg

Two dictionaries from the Demultiplexer layer are used (see [Demultiplexer Layer](https://github.com/nihole/PSEFABRIC/wiki/Demultiplexer)):

* cmd_for_host_full
* cmd_for_host_diff

The using of these two dictionaries is the result of the fact that for different vendors/equipment/configuration method (cli, netconf, ...) different approach should be used. See comments in the cfg.cfg function.
 
### Templates

For each command received from the Demultiplexer layer, a template has to be provided on the basis of which the actual equipment configuration will be created.

In our examples python is used for template creation. 

Here is an example of a template for VLAN creation on Cisco switches (project p001 file ctemplate.py):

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