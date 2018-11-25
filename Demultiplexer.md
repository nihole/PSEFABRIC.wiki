[module multiplexer](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_SCRIPTS/multiplexer.py)

Demultiplexer Layer is a heart of PSEFABRIC. 
At this layer, PSEFABRIC decides where (for which equipment) and which set of commands should be implemented. 

### Demultiplexing

Python functions:

* multiplexer.demultiplex

The idea of demultiplexing is to, based on the structural elements and Resolving Element (see [Layer 2](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Analyser)) created from them, extract from the PSEFABRIC necessary configuration for correspondent equipment.

Order of actions for different PSEFABRIC objects:

* For each created/deleted/changed address:
  * Values of parameters and structured elements are sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) description module (psef_logic.py)
  * The reply consists of equipment names with equipment parameters and list of commands for each combination of equipment name/parameter
  * This answer is used for the creation of a new python dictionary 

* For each created/deleted/changed full (see "Addition" section in [Layer 1](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Management-Engine)) address-set, service-set, application-set
  * Values of parameters are sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic) description module (psef_logic.py)
  * The reply consists of equipment names with equipment parameters and list of commands for each combination of equipment name/parameter
  * This answer is used for the creation of a new python dictionary 

* For each created/deleted/changed full policy (see "Addition" section in [Layer 1](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Management-Engine)): 
  * For each unique combination of source and destination Resolving Elements separate request is created
  * This request with values of parameters and source and destination Resolving Elements is sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) description module (psef_logic.py)
  * The reply consists of equipment names with equipment parameters and list of commands for each combination of equipment name/parameter
  * This answer is used for the creation of a new python dictionary 

### Multiplexing

Python functions:

* multiplexer.multiplex

The goal of this function is removing the repeated combination of equipment name/parameter and commands.

### Policy optimization

Python functions:

* multiplexer.opt_policy

The operation of changing an object is represented as two operations in the cmd_for_host dictionary: remove & creation. It means that this changing object presents in both lists (as creation as deleting).

The purpose of this function is to exclude such objects from both lists.

This is performed for the next objects:

* addresses, services, applications
* addresses in address-sets, services in service-sets, applications in application-sets
* address-sets, service-sets, application-sets in policies 

New dictionary (cmd_for_host_diff) will be used together with the old one (cmd_for_host_full) in configuration decision process.

### PSEFABRIC (or Global) Logic

See [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic)