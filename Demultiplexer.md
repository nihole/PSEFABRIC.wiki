Demultiplexer Layer is a heart of PSEFABRIC. 
At this layer, PSEFABRIC decides where (for which equipment) and which set of commands should be implemented. 

### Demultiplexing

Python functions:

* multiplexer.demultiplex

The idea of demultiplexing is to, based on the structural elements (and the Resolving Element created from them), extract from the PSE FABRIC configuration parts intended for individual MOs.

Order of actions for different PSEFABRIC objects:

* For addresses:
  * Values of parameters and structured elements are sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) (psef_logic.py) module.
  * Reply is equipment names with equipment parameter and list of commands for each combination of equipment/equipment parameter
  * This answer is used for the creation of a new python dictionary 

* For address-sets, service-sets, application-sets
  * Values of parameters are sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) (psef_logic.py) module.
  * Reply is equipment names with equipment parameter and list of commands for each combination of equipment/equipment parameter
  * This answer is used for the creation of a new python dictionary 

* For policies: 
  * Based on Resolving Element (See [Layer 2](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Analyser)) for each unique combination of source and destination Resolving Elements separate requests to module describing [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) (psef_logic.py) is sent.
  * Reply is equipment names with equipment parameter and list of commands for each combination of equipment/equipment parameter
  * This answer is used for the creation of a new python dictionary 

### Multiplexing

* multiplexer.multiplex

### Policy optimization

* multiplexer.opt_policy