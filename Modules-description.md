#### psefabric.py
```python
'''
The psefabric.py script is the data flow manager. It runs scripts in the correct order and is 
responsible for data exchange between them.
'''
```

#### cda.py
```python
'''
def dict_correct() 
takes configuration dictionary and corrects some elements in it

def ddiff_dict()
takes the difference between new and old PSEFABRIC configurations (type dict) 
and transforms it to the dictionary convenient for further operations
'''
```

#### psef_index.py

```python
'''
def address_index()
extracts information about addresses and address-sets from PSEFABRIC configuration and returns the structures 
address_set_to_struct, address_to_struct

def policy_index()
extracts information about policies from PSEFABRIC and returns the structure policy_

'''
```

#### multiplexer.py
```python
'''
This is a core part of Demultiplexer Layer of our PSEFABRIC Management Data Flow Model.
The point is to create a list of commands for each MO in our infrastructure in accordance with the global logic described in psef_logic.

We need to create these lists for the next cases: address creation/removal, address-set creation/removal, application creation/removal, 
application-set creation/removal, policy creation/removal. So we have:

def cmd_list_address (action_, address_)
def cmd_list_address_set (action_, address_set_)
def cmd_list_application (action_, application_)
def cmd_list_application_set (action_, application_set_)
def cmd_list_policy (action_, pol_)

As a result we have a dict {cmd_for_host}
'''
```
#### psef_logic.py
```python
'''
This is an essential element of the demultiplexer layer of PSEFABRIC Management Data Flow Model and one of the key elements of the PSEFABRIC concept.
The python dictionaries created here are used in multiplexer.py.
The matter is that depending on the values of the structural elements we create a specific set of commands for each MO.
And we need some algorithm for that. So these dictionaries describe this logic.

We need to set some logic for the adding/removal of addresses, address-sets, applications, application-sets, policies. So we have:

def mult_dict_address()
def mult_dict_address_set()
def mult_dict_application()
def mult_dict_application_set()
def mult_dict_policy()
'''
```

#### cfg.py
```python
    '''
    Extracts data from dictionary cmd_for_host and transforms it into configuration lines using templates.
    '''
```

#### ctemplates.py
```python
'''
The list of templates for cisco
'''
```
#### jtemplates.py
```python
'''
The list of templates for juniper srx
'''
```

#### mult_cfg.py
```python
'''
The aim of this layer is encapsulation or adaptation of data to protocols or tools used at Layer 6 (telnet/ssh, neconf, ansible, etc.).
Files are written to a folder ../PSEF_CONF/EQ_CONF/.
'''
```

### cload_txt.pl
```perl
# Perl script for cisco equipment configuration.
```

### jload_xml.pl
```perl
# Perl script for juniper equipment configuration.
```