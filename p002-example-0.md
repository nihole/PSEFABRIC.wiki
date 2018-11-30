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
  * It should be pre-configured in accordance with [our design](https://github.com/nihole/PSEFABRIC/wiki/p002-design): tenants, VRFs, applications, EPGs
* Panorama virtual/hardware appliances for PA configuration
  * It should be pre-configured in accordance with [our design](https://github.com/nihole/PSEFABRIC/wiki/p002-design): device-groups
  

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

At this point, we have 3 terminal sessions.

Now we may start our configurations.

### Configuration
Configuration for the Example 0 is located in the file `$PROJECTS/p002/DOCS/EXAMPLES/EXAMPLE_0/AD/term_download.conf`

You may also refer to [p002 example 0](https://github.com/nihole/PSEFABRIC/blob/master/PROJECTS/p002/DOCS/EXAMPLES/EXAMPLE_0/AD/term_download.conf)

This is configuration represents the creation of the objects described in the [tables](https://github.com/nihole/PSEFABRIC/wiki/p002-PSEFABRIC-configuration)

See also [diagram](https://github.com/nihole/PSEFABRIC/wiki/p002-design)

### PSEFABRIC configuration

We will divide the task of configuration creation into two stages:

* Create structure, addresses, address-sets, services, service-sets, application, application-sets
  * PSEFABRIC configuration
  * Panorama configuration
  * ACI configuration (not needed in this case)
* Create policies
  * PSEFABRIC configuration
  * Panorama configuration
  * ACI configuration 

#### Create structure, addresses, address-sets, services, service-sets, application, application-sets

* PSEFABRIC CONFD configuration
  * Copy [PSEFABRIC configuration](https://github.com/nihole/PSEFABRIC/blob/master/PROJECTS/p002/DOCS/EXAMPLES/EXAMPLE_0/AD/term_download.conf) (except policy configuration) and paste it in PSEFABRIC (CONFD session in configuration mode)

  * Commit config and verify that there are no errors there (see the first terminal session CONFD has been started with the command `sudo make all start`)

  * In the third terminal session 
  ```
  cd $PSEFABRIC/PSEF_CONF/EQ_CONF
  more panorama.txt
  more apic_aci_dc1.json
  ```
  You will see the Panorama and ACI configuration created.

  File apic_aci_dc1.json should be empty because we are not going to create EP/EPGs/Filters on ACI site in this example (see [6.Global Logic]t(https://github.com/nihole/PSEFABRIC/wiki/p002-setup-questionnaire)]

* PA configuration
  * Connect to Panorama via ssh
  * Copy and paste the output of panorama.txt 
  * Verify that configuration is implemented om Panorama

* ACI configuration
  * We have nothing to configure in this case
 

