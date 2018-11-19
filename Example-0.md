[video guide](https://youtu.be/ecKux8eecNU)

### Brief descrition

This example shows how to create
* structure
* addresses
* address-sets
* applications
* application-sets
* policies (access between networks)

### Preconditions

* [Installation procedure](https://github.com/nihole/PSEFABRIC/wiki/Installation) has to be done
* [EVE lab environment](https://github.com/nihole/PSEFABRIC/wiki/Examples) has to be installed

### Zero configuration

It is assumed that this test starts with a zero configuration.
So, let's start by cleaning some of the possible previous configurations.

```
sudo rm $PSEFABRIC/PSEFABRIC/PSEF_CONF/pse-config.xml*
sudo rm $PSEFABRIC/PSEFABRIC/PSEF_CONF/EQ_CONF/*
cd $CONFD_DIR/myprojects/psefabric
sudo make stop clean
```

You also need to erase (wipe) the configuration of the laboratory equipment (to load the startup configurations).

### Run the CONFD

* `sudo make all start`. 

Don't close this window. 

* create one more terminal session  

* in the new window execute the command 
```
cd $CONFD_DIR/myprojects/psefabric
sudo make cli
```

All configuration of PSEFABRIC will be done in this window.

* Create one more terminal session

In this point, we have 3 terminal sessions.

Now we may begin our configurations.

### Create structure

A [structure](https://github.com/nihole/PSEFABRIC/wiki/Structure) is a predetermined list of variables that an administrator can assign to configuration items (addresses in our examples). 
Then it will be used at the Demultiplexer Layer to determine which network equipment should be configured uniquely.

In our examples, we use the next list of variables:
* data-centers 
* equipment 
* vrf 
* zone 
* interface 
* vlans 

The idea is to use these variables in [demultiplexing](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Management-Data-Flow-Model) decision process. 

So we have to set possible values for these parameters. For our sheme it will be:

* data-centers: [ none DC1 DC2 DC3 ]
* equipment: [ none dc1_sw1 dc1_fw1 dc3_r1 dc3_sw1 dc2_fw1 dc2_sw1 ]
* vrf: [ none DMZ TRUST VRF1 VRF2 VRF3 ]
* zone: [ none ]
* interface: [ none e0/0 e0/1 e0/2 e0/3]
* vlans: [(name:Vlan111, number:111) (name:Vlan112, number:112) (name:Vlan121, number:121)  ...]

So let's create the structure.

```
conf t
structure data-centers [ none DC1 DC2 DC3 ]
structure equipment [ none dc1_sw1 dc1_fw1 dc3_r1 dc3_sw1 dc2_fw1 dc2_sw1 ]
structure VRFs [ none DMZ TRUST VRF1 VRF2 VRF3 ]
structure zones [ none ]
structure interfaces [ none e0/0 e0/1 e0/2 e0/3 ]
structure vlans none vlan-number 0
structure vlans  Vlan111 vlan-number 111
structure vlans Vlan112 vlan-number 112
structure vlans Vlan121 vlan-number 121
structure vlans Vlan122 vlan-number 122
structure vlans Vlan131 vlan-number 131
structure vlans Vlan132 vlan-number 132
structure vlans Vlan211 vlan-number 211
structure vlans Vlan212 vlan-number 212
structure vlans Vlan221 vlan-number 221
structure vlans Vlan222 vlan-number 222
structure vlans Vlan311 vlan-number 311
structure vlans Vlan312 vlan-number 312 
```
(CUT & PASTE may be used)
### Create addresses

There are 3 mandatory attributes for addresses
* name
* ipv4-address
* structure

```
addresses dc1-vlan111 ipv4-prefix 10.101.1.0/24 structure dc DC1 zone none device dc1_sw1 interface e0/0 vlan 111  vrf VRF1
addresses dc1-vlan112 ipv4-prefix 10.101.2.0/24 structure dc DC1  zone none device dc1_sw1 interface e0/0 vlan 112 vrf VRF1
addresses dc2-vlan221 ipv4-prefix 10.202.1.0/24 structure  dc DC2 zone none device dc2_sw1 interface e0/1 vlan 221 vrf TRUST

```

### Create address-sets

In our realization, we always use address-sets in the policies. You may open access only between address-sets. 
So even you want to open access only between single networks we have to create address-sets for them.
So we have to create `dc1-vlan111-set`, `dc1-vlan112-set` and `dc2-vlan221-set`.


```
address-sets dc1-vlan111-set addresses dc1-vlan111
address-sets dc1-vlan112-set addresses dc1-vlan112
address-sets dc2-vlan221-set addresses dc2-vlan221
```

### Create applications


```
applications http-app prot 6 ports destination-port-range lower-port 80 upper-port 80
applications https-app prot 6 ports destination-port-range lower-port 443 upper-port 443
applications icmp-app prot 1
```

As in the previous examples, we have to create application-sets.
```
application-sets web-app-set applications [ http-app https-app ]
application-sets icmp-app-set applications  [ icmp-app ]
```

### Create policies

```
policies test match source-address-sets [ dc1-vlan111-set dc1-vlan112-set ] destination-address-sets dc2-vlan221-set application-sets [ icmp-app-set web-app-set ]
```

### Commit

`commit`

### Equipment configs

`cd $PSEFABRIC/PSEFABRIC/PSEF_CONF/EQ_CONF`
``` 
more dc1_fw1.xml
more dc1_sw1.txt  
more dc2_fw1.txt  
more dc2_sw1.txt  
more dc3_r1.txt  
more dc3_sw1.txt
```

### Upload configs to the equipment

```
cd $PSEFABRIC/PSEFABRIC/PSEF_SCRIPTS/EQ_SCRIPTS
sudo perl load_all.pl 
```

### Check the access

```
dc1-sw1#ping vrf VRF1 10.202.1.1 source vlan 111
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.202.1.1, timeout is 2 seconds:
Packet sent with a source address of 10.101.1.1 
!!!!!

dc1-sw1#ping vrf VRF1 10.202.1.1 source vlan 112
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.202.1.1, timeout is 2 seconds:
Packet sent with a source address of 10.101.2.1 
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/14/59 ms

```

### Rollback configuration

```
rollback configuration 0
commit
```

```
cd $PSEFABRIC/PSEFABRIC/PSEF_SCRIPTS/EQ_SCRIPTS
sudo perl load_all.pl 
```

Check that now we have zero configuration on equipment.