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