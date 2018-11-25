### Common and project-specific folders

* Folders and files common for all projects (only essential files and folders are represented):

During PSEFABRIC setup process for a new project, you DON'T NEED TO CHANGE THESE FILES

```
cd $PSEFABRIC
tree
.
├── CONFD
├── env
├── PSEF_CONF
│   └── EQ_CONF
├── psef_conf.sh
├── psef_clean.sh
├── PSEF_DOCS
│   ├── PSEF_LOGS
├── PSEF_SCRIPTS
│   ├── cda.py
│   ├── create_pse_config_initial.py
│   ├── multiplexer.py
│   ├── pse-config-initial.xml
│   ├── psefabric.py
│   ├── psef_debug.py
│   ├── psef_index.py
│   ├── versionfile.py
│   └── xml-get.py

```

* Project-specific folders and files (p001 project):

```
cd $PROJECT
tree
.
├── DOCS
│   └── EXAMPLES 
├── EQ_SCRIPTS  
├── PSEF_SCRIPTS
│   ├── cfg.py
│   ├── cisco_cfg_correction.py
│   ├── ctemplates.py
│   ├── host_to_type.py
│   ├── jtemplates.py
│   ├── juniper_cfg_correction.py
│   ├── mult_cfg.py
│   ├── psef_logic.py
│   ├── vocabulary.py
│   └── vocabulary.pyc
└── PSEF_YANG
    ├── addresses.yang
    ├── applications.yang
    ├── ietf-inet-types.yang
    ├── ietf-packet-fields.yang
    ├── policy.yang
    ├── psefabric-types.yang
    ├── services.yang
    ├── structure.yang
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