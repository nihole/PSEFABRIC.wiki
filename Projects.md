One of the most important advantages of PSEFABRIC is flexibility. This means that we can quite easily implement this approach to the network infrastructure with a different design, vendors, equipment, topology, routing ...

To demonstrate this principle, 3 different projects have been created:
* p000
* p001
* p002

### Project structure

Look at [Psefabric Management Data Flow Model](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Management-Data-Flow-Model). All projects have common Configuration Analyser (2) and Demultiplexer (3) layers. Usually we don't need to change these scripts and this, of course, is a very good news. Only one file of Demultiplexer (3) layer we have to change - file responsible for [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic) (psef_logic.py).

As result, we have a folder $PSEFABRIC/PSEF_SCRIPT with scripts:
```
cda.py
create_pse_config_initial.py
multiplexer.py
pse-config-initial.xml
psefabric.py
psef_debug.py
psef_index.py
versionfile.py
xml-get.py
```
which are common for all projects and don't need to be touched.

What do we have to adapt? All other layers and PSEFABRIC Global Logic:

* Configuration Management Engine layer (1)
* * Adjust YANG files in accordance with the required interface

* Demultiplexer layer (3)
* * Change psef_logic.py file in accordance with Global Logic

* Configurator layer(4)
* * Create templates 
* * Change cfg.py aline to vendor/equipment specific

* Configuration Encapsulator layer(5)
* * Change mult_cfg.py if necessary

* MOs Configuration Loader layer(6)
* * Create scripts for uploading configuration on MOs.



### Project p000

This is project with a base configuration