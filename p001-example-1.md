### Brief Descrition

This example shows how to manage (create/delete/change) vlans, networks, interfaces. In this example, we will configure all networks (except loopbacks), vlans, interfaces (https://github.com/nihole/PSEFABRIC/wiki/Structure) described in the scheme above are configured here. 

### Preconditions

* [Installation procedure](https://github.com/nihole/PSEFABRIC/wiki/Installation) has to be done
* [EVE lab environment](https://github.com/nihole/PSEFABRIC/wiki/Examples) has to be installed

**In our examples, we always suppose that our starting folder is $PSEFABRIC**

### Zero Configuration

It is assumed that this test starts with a zero configuration.
So, let's start by cleaning some of the possible previous configurations.

```
sudo rm $PSEFABRIC/PSEFABRIC/PSEF_CONF/pse-config.xml*
sudo rm $PSEFABRIC/PSEFABRIC/PSEF_CONF/EQ_CONF/*
cd $CONFD_DIR/myprojects/psefabric
sudo make stop clean
```

You also need to erase (wipe) the configuration of the laboratory equipment (to load the startup configurations).

* Run the CONFD.

`sudo make all start`. 

Don't close this window. You will see here if everything is fine.

 * Now create one more terminal session and in the new window execute this command 

`sudo make cli` 

All configuration of psefabric will be done in this window.

* Create one more terminal session

In this point, we have 3 terminal sessions.

Now we may begin our configurations.

### Addition

* `cd PSEF_DOCS/EXAMPLES/INIT/AD`
* `more term_download.conf`
* copy this output in the clipboard this output

Of course, you may not use the cut-and-paste and enter the commands by hands one after another.

Insert this configuration in CONFD (second terminal window)
* `conf t`
* past configuration from the clipboard
* `commit`

If there are some errors, you will see them in the first terminal window.
If everything is fine configuration files will be created:

Current config file of psefabric
* `PSEF_CONF/pse-config.xml` 

Configuration files of MOs (real equipment)

* `PSEF_CONF/EQ_CONF/dc1_fw1.xml`
* `PSEF_CONF/EQ_CONF/dc1_sw1.txt`
* `PSEF_CONF/EQ_CONF/dc2_fw1.txt`
* `PSEF_CONF/EQ_CONF/dc2_sw1.txt`
* `PSEF_CONF/EQ_CONF/dc3_r1.txt`
* `PSEF_CONF/EQ_CONF/dc3_sw1.txt`

It's a good practice to open these files and check whether everything matches your wishes.

To upload these configurations at lab equipment in the folder `PSEF_SCRIPTS/EQ_SCRIPTS` execute this command
* `perl load_all.pl`

If everything is fine, the output will be something like this

```
dc1_sw1...
dc1_sw1 OK
dc3_r1...
dc3_r1 OK
dc2_sw1...
dc2_sw1 OK
dc2_fw1...
dc2_fw1 OK
dc3_sw1...
dc3_sw1 OK
dc1_fw1...
dc1_fw1 OK
```

### Remove

* `cd PSEF_DOCS/EXAMPLES/INIT/RM`

You have to repeat the same steps as in the previous example.
But in this case (when we want to delete all configuration we've done) the easiest way is to perform the commands

* `rollback configuration 0`
* `commit`

### Changing

* `cd PSEF_DOCS/EXAMPLES/INIT/CH`

You have to repeat the same steps as in the Addition example.

### Diagnostics and Troubleshooting

* First of all, if something is wrong you usually can see it log in the first terminal window (where command `make start` has been executed)
* Also you may see logs in the process of uploading of configuration to equipment.
* And of course you may see the configuration of lab equipment make all usual diagnostics and troubleshooting.
* You may check the configurations for the equipment in the folder `PSEF_CONF/EQ_CONF/'
* There is a powerful debugging mechanism in this psefabric implementation. You may examine almost any essential internal data exchange. If debugging is on (you may turn it on/off in `PSEF_SCRIPTS/psef_debug.py`) this information is saved in the folder `PSEF_LOGS/`. 
```
user@ubuntu:~/CONFD/examples.confd/PSEFABRIC/PSEF_LOGS$ ls | grep -v 00
address_index_new.txt
address_index_old.txt
address_set_index_new.txt
address_set_index_old.txt
cfg.txt
cmd_for_host.txt
ddiff.txt
diff_dict.txt
policy_index.txt
psef_conf_new.txt
psef_conf_old.txt
```
To understand the meaning and the place in the Psefabric Management Data Flow Model see [Detailed scheme of implementation](https://github.com/nihole/PSEFABRIC/wiki/Detailed-scheme-of-implementation)