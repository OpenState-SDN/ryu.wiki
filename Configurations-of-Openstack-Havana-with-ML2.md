# How to setup Openstack Havana with ML2 mechanism driver for Ryu
This page describes how to configure ML2 mechanism driver for Ryu with opentack.  
If you are not familiar with opentsack installation, please refer to openstack documentation.

## Neutron Server Node
### /etc/neutron/plugin/ml2/ml2_conf.ini:
Configure the following keys in addition to a [ML2 configuration](https://wiki.openstack.org/wiki/Neutron/ML2).  
Specify ryu as a mechanism driver.

    [ml2]
    mechanism_drivers = ryu

## Compute Node
### /etc/neutron/plugin/ml2/ml2_conf.ini:
a case of a gre tunneling

    [ryu]
    enable_tunneling=True
    local_ip=<physical-net-ip>
    
    [agent]
    tunnel_types = gre

You must create a bridge preliminarily.

    # ovs-vsctl add-br br-int

a case of a vlan network

    [ryu]
    bridge_mappings = <physical-net-name>:<bridge-name>

You must create bridges preliminarily.

    # ovs-vsctl add-br br-int
    # ovs-vsctl add-br <physical-net-bridge-name>

And if you want to connect other nodes:

    # ovs-vsctl add-port <physical-net-bridge-name> <interface>

For example use a vlan network on an one node.

    # ovs-vsctl add-br br-int
    # ovs-vsctl add-br br-eth1

    # cat /etc/neutron/plugin/ml2/ml2_conf.ini
    [ml2]
    tenant_network_types = vlan
    type_drivers = vlan
    mechanism_drivers = ryu

    [ml2_type_vlan]
    network_vlan_ranges = physnet1:100:199

    [ryu]
    bridge_mappings = physnet1:br-eth1
    #

### Starting of the ryu ml2 agent.

    $ cd /opt/stack/neutron
    $ python /opt/stack/ryu/bin/neutron-ryu-ml2-agent --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugins/ml2/ml2_conf.ini

NOTE: The Ryu ML2 agent requires openflow 1.3  
Please check if OpenvSwich supports more than openflow 1.3.  
cheking command line is:

    $ ovs-ofctl --version
    ovs-ofctl (Open vSwitch) 1.10.2
    Compiled Sep 23 2013 14:53:13
    OpenFlow versions 0x1:0x4
    $

# Configurations of devstack with ML2 mechanism driver for Ryu

### localrc:

    Q_ML2_PLUGIN_MECHANISM_DRIVERS=ryu
    Q_AGENT=ryu_ml2

For example use a vlan network on one node.

    Q_PLUGIN=ml2
    ENABLE_TENANT_VLANS=True
    ML2_VLAN_RANGES=physnet1:100:199
    PHYSICAL_NETWORK=physnet1
    OVS_PHYSICAL_BRIDGE=br-eth0
    Q_ML2_PLUGIN_MECHANISM_DRIVERS=ryu
    Q_AGENT=ryu_ml2
