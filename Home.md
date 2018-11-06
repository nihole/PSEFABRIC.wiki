
### Introduction

In spite of the complexity of modern networks, the main task of them is, of course, traffic transmission and from the application point of view, only two simple things are usually required: subnets and connectivity. 

But in reality, from the network architecture perspective, the task is certainly not so simple.

When you create a subnet, for example, you usually need 

* to set up and configure an interface 
* to create a vlan on the correct devices and configure it on the correct interfaces
* maybe you need to use VRRP/HSRP/GLBP
* perhaps you also need to make some changes in the routing
* etc.

When you are trying to open an access between networks the situation maybe even more complicated because 

* sometimes you want to use common stateless ACL 
* but for some traffic you need to use stateful firewalls
* you must configure routing correctly
* you need to decide at which points of your network you want to control the traffic 
* maybe you need to use PAT/NAT or VS
* perhaps you want the traffic to be encrypted
* etc.

We also need to add the possibility of using different architectures, different vendors, and different equipment. As a result for the same task, we have a huge number of possible realizations.

So we have a straightforward view from the level of applications and a very complicated picture from the network perspective. It means that we probably can't completely resolve this conflict in general. But the good news is that if your network infrastructure has been created then for this particular infrastructure, this task is much easier and can be solved.
   
There are some approaches which usually used to resolving this problem.

In general, we may 
* change our network design and implement some new approach
  * [network fabrics](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Network-Fabric)
  * [SDN solutions](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-SDN)
* use some instruments designed specifically for our particular network
  * [automation with scripts, templates, ansible, etc.](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Automation)
* try to use some universal approaches suitable for some limited range of tasks, architectures, and equipment
  * [different network management systems](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Management-Systems)

Each of these approaches has strengths and weaknesses. 

PSEFABRIC can be used with any of these solutions preserving their advantages and compensating for their shortcomings. It also gives some new benefits.

### What is PSEFABRIC?

Let's imagine which approach would be ideal? 

* a single point of administration for the entire network infrastructure
* simple, user-friendly interface
* flexibility, easy customization for different network design, hardware, vendors

PSEFABRIC meets all of these requirements.

### PSEFABRIC approach

![Psefabric approach:](https://github.com/nihole/PSEFABRIC/blob/master/PSEF_DOCS/DOCS/psefabric_approach.jpg)

PSEFABRIC is a new concept in the IT management as a service market.

It is based on three principles:
* [Psefabric Management Data Flow Model](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Management-Data-Flow-Model)
* [Structure](https://github.com/nihole/PSEFABRIC/wiki/Structure)
* [Global Logic](https://github.com/nihole/PSEFABRIC/wiki/Global-Logic)  

If these three concepts are present, we may say about PSEFABRIC. Implementations may be different and depend on what you need and network solutions you've implemented.

### What are benefits of PSEFABRIC implementation?

With an implementation of this solution, you will get an infrastructure with a single point of management (as in the case of a network fabric or sdn solution) and a sophisticated network infrastructure with all the services you need: firewalls, load balancers, high-speed switches, fabrics, etc.

The implementation of PSEFABRIC also:

* doesn't require additional equipment
* significantly simplifies management and implementation of NaaS, IaaS, PaaS 
   * [psefabric vs. old approach](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Old-Approach)
* gives the managing benefits of network fabrics (or sdn solutions), while retaining all the advantages of the traditional approach
   * [psefabric vs. network fabric](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Network-Fabric) 
   * [psefabric vs. sdn](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-SDN) 
* also provides benefits of usual automation (perl/python/etc. scripting, ansible, puppet), but gives additional powerful instruments
   * [psefabric vs. automation](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-vs.-Automation)
* makes it easy to implement the DevOps approach for the network
* makes it easy to replace or add new equipment or even data centers ( you may easily change your vendors or change network architecture for example) 

### [Psefabric implementation](https://github.com/nihole/PSEFABRIC/wiki/Psefabric-Implementation-Details)


The implementation of the PSEFABRIC concept may vary. You may use different structures, a different global logic or even different suit of scripts. The main idea is that this approach is extremely flexible. You may apply this concept for various architects, vendors or set of equipment. And it may be done easily and in the cheapest way.

You can also use this approach in combination with other modern solutions, such as network fabrics, sdn, usual automation (scripts, templates, irreplaceable / puppets). In this case, PSEFABRIC gives you a simple and powerful method of integrating all these solutions into one logical management system. 

 