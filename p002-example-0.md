[video guide](https://youtu.be/ecKux8eecNU)

### Brief descrition

This example shows how to create and delete
* structure
* addresses
* address-sets
* services
* service-sets
* policies (access between networks)

### Preconditions

* [Installation procedure](https://github.com/nihole/PSEFABRIC/wiki/Installation) has to be done
* Cisco dCloud session for ACI configuration 
  * I used [Cisco Datacenter Automation with Ansible v1](https://dcloud2-lon.cisco.com/content/demo/310094?returnPathTitleKey=content-view&isLoggingIn=true). It is free
* Panorama virtual/hardware appliances for PA configuration

### Zero configuration

Ensure that you are in p002 project ([Projects](https://github.com/nihole/PSEFABRIC/wiki/Projects) )

It is assumed that this test starts with a zero configuration.
So, let's start by cleaning some of the possible previous configurations.

```
cd $PSEFABRIC
sh psef_clean.sh
```

### Run the CONFD

```
cd $CONFD_DIR/myprojects/psefabric
sudo make all start
```

Don't close this window. 

* create one more terminal session  

* in the new window execute the command 
```
cd $CONFD_DIR/myprojects/psefabric
sudo make cli
```

All configuration of PSEFABRIC will be performed in this window.

* Create one more terminal session

In this point, we have 3 terminal sessions.

Now we may start our configurations.

### Configuration
Configuration for the Example 0 is located in the file '$PROJECTS/p002/DOCS/EXAMPLES/EXAMPLE_0/AD/term_download.conf'

You may also refer to [p002 example 0](https://github.com/nihole/PSEFABRIC/blob/master/PROJECTS/p002/DOCS/EXAMPLES/EXAMPLE_0/AD/term_download.conf)

This is configuration represents the creation of the objects described in the [tables](https://github.com/nihole/PSEFABRIC/wiki/p002-PSEFABRIC-configuration)

See also [diagram](https://github.com/nihole/PSEFABRIC/wiki/p002-design)

### PSEFABRIC configuration

We will divide the task of configuration creation into two stages:

1. Create structure, addresses, address-sets, services, service-sets, application, application-sets
  * PSEFABRIC configuration
  * Panorama configuration
  * ACI configuration (not needed in thid case)
2. Create policies
  * PSEFABRIC configuration
  * Panorama configuration
  * ACI configuration 

