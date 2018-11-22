Demultiplexer Layer is a heart of PSEFABRIC. 
At this layer, PSEFABRIC decides where (for which equipment) and which set of commands should be implemented. 

### Demultiplexing

Python functions:

* multiplexer.demultiplex

Order of action description:

* For addresses:
  * values of parameters and structured elements are sent to [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) (psef_logic.py) are sent.
  * 
* For policies: 
  * Based on Resolving Element (See [Layer 2](https://github.com/nihole/PSEFABRIC/wiki/Configuration-Analyser)) for each unique combination of source and destination Resolving Elements separate requests to module describing [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logix) (psef_logic.py) is sent.
  * 

### Multiplexing

* multiplexer.multiplex

### Policy optimization

* multiplexer.opt_policy