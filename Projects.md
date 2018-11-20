One of the most important advantages of PSEFABRIC is flexibility. This means that we can quite easily implement this approach to the network infrastructure with a different design, vendors, equipment, topology, routing ...

To demonstrate this principle, 3 different projects have been created:
* p000
* p001
* p002

### Project structure

Look at [Psefabric Management Data Flow Model](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Management-Data-Flow-Model). All projects have common Configuration Analyser (2) and Demultiplexer (3) layers. Usually we don't need to change these scripts and this, of course, is a very good news. Only one file of Demultiplexer (3) layer we have to change - file responsible for [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic) (psef_logic.py).

All scripts which are common for all projects are located in a folder $PSEFABRIC/PSEF_SCRIPT:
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

Project specific files are located in the folder $PSEFABRIC/PROJECTS/_project-name_

### Project p000

This is project with a base configuration