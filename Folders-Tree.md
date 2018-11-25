### Common and project-specific folders

* [Folders and files common for all projects](https://github.com/nihole/PSEFABRIC)

During PSEFABRIC setup process for a new project, you DON'T NEED TO CHANGE THESE FILES

* [p000 project-specific folders and files](https://github.com/nihole/PSEFABRIC/tree/master/PROJECTS/p000)
* [p001 project-specific folders and files](https://github.com/nihole/PSEFABRIC/tree/master/PROJECTS/p001)
* [p002 project-specific folders and files](https://github.com/nihole/PSEFABRIC/tree/master/PROJECTS/p002)
```

### Description of folders

* CONFD 

This folder is used only by the CONFD (http://www.tail-f.com).

* PSEF_CONF

The configuration files of PSEFABRIC are stored here. 

* EQ_CONF

The MOs (real equipment) configuration files are stored in this folder.

* PSEF_LOGS

There is a powerful debugging mechanism in this PSEFABRIC implementation. You may examine almost any essential internal data exchange. If debugging is on (you may turn it on/off in `PSEFABRIC/PSEF_SCRIPTS/psef_debug.py`) this information is saved in the folder `$PSEFABRIC/PSEF_LOGS/`. 

* PSEF_SCRIPTS

This is the main folder. There are almost all PSEFABRIC scripts here. The only exception is the scripts used to load the configuration into the MOs (equipment).

* EQ_SCRIPTS

This is a place were scripts used for uploading configuration on MOs are located.

* PSEF_YANG

YANG files are stored here.