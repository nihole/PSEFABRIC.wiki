### Layers of PSEFABRIC Management Data Flow Model 

PSEFABRIC Management Data Flow Model is a core part of the project and this is the most important result of the investigation.

We can distinguish seven layers:

1. Configuration Management Engine
2. Configuration Analyser
3. Demultiplexer
4. Configurator
5. Configuration Encapsulator
6. MOs Configuration Loader
7. Control/Data Plans of MOs 

![](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/DOCS/PMDFM.jpg)

### Main principles of management data flow

* There are two types of management flow: configuration and diagnostic. The last one has not been implemented yet.
* The configuration data always flow in the direction from the higher layer to the lower one.
* A data exchange always occurs only either within the layer (between different part of the layer) or between adjacent layers.

### Layers description

#### 1. Configuration Management Engine Layer
In our examples, we use a free version of Tail-f ConfD Management Agent.
(http://www.tail-f.com)
This engine provides all necessary configuration management services we usually have with network equipment.
Here some of them:
* transaction management
* session management
* rule-based access control
* redundancy/replication
* validation of input data
* rollback management
* upgrades/downgrades
* aaa services

It also provides a set of interfaces and protocols for administration:
* cli (ssh, telnet)
* netconf
* snmp
* rest
* http 
* cli

The entire configuration of a PSEFABRIC is performed by the configuration of this engine.
It is thanks to this element that the administrator gets an impression that he works with a network fabric.

Configuration Management Engine is an essential part of the PSEFABRIC, but it is not a part of this project except one element.
This element is YANG data model. We use it to describe a PSEFABRIC configuration model structure. This way we may create cisco-like or juniper-like etc. configuration model or create something new one.  

#### 2. Configuration Analyser Layer
The function of this layer is a preliminary data processing.

* takes new PSEFABRIC configuration data from Configuration Management Engine database
* takes previous PSEFABRIC configuration data 
* analyses these data and the difference between them
* provides the convenient format of required data for Demultiplexer Layer

#### 3. Demultiplexer Layer
It is a core idea of a PSEFABRIC.
It determines the sequence of commands for each MO (CPs of network equipment) and transfers these commands with all necessary data to the Configurator Layer.

The decision of which commands for which MOs have to be implemented is made on the basis of
* assigned [structure](https://github.com/nihole/PSEFABRIC/wiki/Structure)
* [global logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic)

#### 4. Configurator Layer
Creates configurations for real network equipment.
Takes the data from Demultiplexer Layer and translates it to the configuration. For this purpose, templates are used.

Examples of possible templates:

* ctemplates.cisco_create_svi
```python
    def cisco_create_svi (name, ipv4_prefix, vlan, vrf, interface):
        network, netmask, gate = cidr_to_netmask.cidr_to_netmask(ipv4_prefix)
        vrf_forw = ''
        if not vrf == 'none':
            vrf_forw = 'ip vrf forwarding %s\n' % vrf
        config_txt = '''
    interface vlan%s
    description %s
    %sip address %s %s
    no shut''' % (vlan, name, vrf_forw, gate, netmask)
        return config_txt
```
* ctemplate.cisco_delete_svi
```python
    def cisco_delete_svi (name, ipv4_prefix, vlan, vrf, interface):
        config_txt = '''
    no interface vlan%s''' % vlan
        return config_txt
```

#### 5. Configuration Encapsulator Layer
The purpose of this layer is to encapsulate or adapt the data to protocols or tools at layer 6 (telnet / ssh, netconf, ansible, etc.).

#### 6. MOs Configuration Loader Layer
This is a layer of automation. All necessary data have prepared on the previous layers, and we need to deliver it and implement. Any appropriate tools may be used. In our examples, we use perl scripting.

#### 7. Control Plans, Data Plans of network equipment
It is your usual network with routers, switches, load balancers, network fabrics, etc.