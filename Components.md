# Components of Ryu

## Executables
### bin/ryu-manager
The main executable.

## Base components
### ryu/base/app_manager.py
The central management of Ryu applications.
* Load Ryu applications.
* Provide 'contexts' to Ryu applications.
* Route messages among Ryu applications.

## OpenFlow controller
### ryu/controller/controller.py
The main component of OpenFlow controller.
* Handle connections from switches.
* Generate and route events to appropriate entities like Ryu Applications.

### ryu/controller/dpset.py
Manage switches.
Planned to be replaced by ryu/topology.

### ryu/controller/ofp_event.py
OpenFlow event definitions.

### ryu/controller/ofp_handler.py
Basic OpenFlow handling including negotiation.

## OpenFlow wire protocol encoder and decoder
### ryu/ofproto

## Ryu applications
### ryu/app

### ryu/topology
Switch and link discovery module.
Planned to replace ryu/controller/dpset.

## Libraries
### ryu/lib/packet
Ryu packet library.
Decoder/Encoder implementations of popular protocols like TCP/IP.

### ryu/lib/ovs
ovsdb interaction library.

### ryu/lib/of_config
OF-Config implementation.

### ryu/lib/netconf
NETCONF definitions used by ryu/lib/of_config.

### ryu/lib/xflow
An implementation of sFlow and NetFlow.

## Third party libraries
### ryu/contrib/ovs
Open vSwitch python binding.
Used by ryu/lib/ovs.

### ryu/contrib/oslo/config
Oslo configuration library.
Used for ryu-manager's command-line options and configuration files.

### ryu/contrib/ncclient
Python library for NETCONF clients.
Used by ryu/lib/of_config.
