
There is a powerful debugging mechanism in this PSEFABRIC implementation. You may examine all essential internal data exchange.
If debugging is on this information is saved in the folder `$PSEFABRIC/PSEF_LOGS/`.  

For ease of reading, they will be saved in json format.

You may turn it on/off in `$PSEFABRIC/PSEF_SCRIPTS/psef_debug.py`

```python
deb = True # globally turns on/off the debugging 

# tuns on/off the debugging per element
debug   = {}
debug['psef_conf_new'] = True
debug['psef_conf_old'] = True
debug['address_index_new'] = True
debug['address_index_old'] = True
debug['address_set_index_new'] = True
debug['address_set_index_old'] = True
debug['policy_index'] = True
debug['ddiff'] = True
debug['diff_dict'] = True
debug['cmd_for_host'] = True
debug['cfg'] = True

```

Data exchange scheme of PMDFM (see [Detailed implementation](https://github.com/nihole/PSEFABRIC/wiki/Detailed-implementation-schemen)) shows the place of each examined dictionary in the process of managing data flow in PSEFABRIC. 