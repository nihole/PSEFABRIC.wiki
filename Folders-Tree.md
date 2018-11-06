### The folders tree without PSEF_DOCS
```
.
├── CONFD
│   ├── cli-history
│   ├── confd-cdb
│   └── ssh-keydir -> ../../../etc/confd/ssh
├── PSEF_CONF
│   └── EQ_CONF
├── PSEF_LOGS
├── PSEF_SCRIPTS
│   └── EQ_SCRIPTS
│       ├── cisco
│       └── juniper
└── PSEF_YANG
```

### Description of folders

* CONFD 

This folder is used only by the CONFD (http://www.tail-f.com).

* PSEF_CONF

The configuration files of PSEFABRIC are stored here. 

* EQ_CONF

The MOs (real equipment) configuration files are stored in this folder.

* PSEF_LOGS

There is a powerful debugging mechanism in this PSEFABRIC implementation. You may examine almost any essential internal data exchange. If debugging is on (you may turn it on/off in `PSEFABRIC/PSEF_SCRIPTS/psef_debug.py`) this information is saved in the folder `PSEFABRIC/PSEF_LOGS/`. 

* PSEF_SCRIPTS

This is the main folder. There are almost all PSEFABRIC scripts here. The only exception is the scripts used to load the configuration into the MOs (equipment).

* EQ_SCRIPTS

This is a place were scripts used for uploading configuration on MOs are located.

* PSEF_YANG

YANG files are stored here.