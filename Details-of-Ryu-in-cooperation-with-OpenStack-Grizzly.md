This section describes how Ryu cooperates with OpenStack Quantum and
how its L2 isolation works.

## Overview

Ryu provides REST API by which Quantum server tells necessary informations.
Quantum Server manages the association networks(uuid) to actual key value in
addition to normal Quantum management informations. 
(Here key value is an integer for VLAN ID, GRE key and so on.
The quantum only have to know the range of key which depends on the isolation
technology. For example, 12 bit in VLAN case, 24 bit in GRE case.) 
Quantum Ryu plugin doesn't know about what technology Ryu uses for L2
isolation.

![fig1](http://osrg.github.com/ryu/wiki_images/fig1_overview.png)

Quantum doesn't necessarily knows all the informations Ryu needs like
MAC address attached to the interface. Ryu can gather those informations
by accessing directly to OVSDB. When tunnel ports on OVS needs to be created
on a compute node, Ryu will directly accesses to OVSDB and creates/deletes
ports.


## Cooperate with OpenStack Quantum

Ryu reacts to Quantum events, compute node boots up, network
creation/deletion, and VM instance creation/deletion.
When VM instance is created, corresponding Quantum port is created.

### Compute node boot up

When a compute note boots up, minimal initialization work is done by
Ryu-quantum-agent which tell necessary informations to Ryu.
Then Ryu set up OVS such that OVS connects to Ryu via OpenFlow. 
There are 2 steps of OVS initialization. By agent and by Ryu. 
This is to keep Ryu agent logic minimal and independent from what actual Ryu
needs to set. Even if Ryu is enhanced for new feature and some additional
configuration to OVS is needed (for example multi-controller for HA),
Ryu agent doesn't need to be modified due to 2 step initialization.

![fig2](http://osrg.github.com/ryu/wiki_images/fig2_node_boot_up.png)

### Network creation

When a network is created, Quantum Ryu plugin assigns a key value to
the created network, and tell the association to Ryu

![fig3](http://osrg.github.com/ryu/wiki_images/fig3_network_creation.png)

### VM instance creation

When VM instance is created, Quantum port is created. Quantum Ryu
plugin tells the association of (network uuid, port uuid) to Ryu, and
then OVS port is created. Ryu finds the port creation via OpenFlow
and get the information of the created port for (port uuid, attached
MAC address) via OVSDB protocol, and then sets up network configuration
to OVS.

![fig4](http://osrg.github.com/ryu/wiki_images/fig4_instance_creation.png)

### quantum_adapter RyuApp

This application watches port creation/deletion by OF protocol. 
When it detects the creation of ports, it tries to retrieve related
informations (port uuid, MAC address) by OVSDB protocol,
tries to determine if the port corresponds to Qauntum VM port, and then
stores those informations into the in-memory, which generates the event of
VMPort creation. Then Ryu app of isolation (simple_vlan or gre_tunnel)
will be notified.

### live-migration

live-migration is popular feature with virtualization, so as OpenStack. 
As of this writing, there is no hooks in Quantum. So no notification/callback
are triggered when live-migration starts/on-going/ends/error-abort. 
Traditional live-migration uses GARP to tell switches the used MAC address
is moved.

![fig5](http://osrg.github.com/ryu/wiki_images/fig5_live-migration.png)

## VLAN

OVS supports Port VLAN with setting tag value in OVSDB.
Ryu utilizes it for L2 isolation.

### simple_vlan RyuApp

When port is created, it sets tag value to key assigned to a given network
uuid. And sets flow entry to `output:normal`.

### live-migration

As flows includes `output:normal` action, packets are processed by
OVS built-in mac-learning.

1. When destination VM port is created, same rule is inserted on OVS
   on the destination. 
   But the port on the destination is not used until the first GARP packet
   is sent
2. When VM is resumed on the destination, a GARP packet is sent. 
   Then, MAC learning tables on each switch are updated.
   So the port on the source will be unused.
3. When the VM on the source is destroyed, the port on the source is also
   destroyed.


## GRE tunneling

OVS supports tunneling and Ryu utilizes it for L2 isolation as follows.

![fig6](http://osrg.github.com/ryu/wiki_images/fig6_gre-tunnel.png)

### tunnel_port_updater RyuApp

This application watches the VM port creation/deletion, and creates/deletes
tunnel port on OVS when necessary. 
That is, it creates tunnel port between compute nodes which have VMs of same
tenant. It deletes tunnel ports when compute nodes have no VMs of same
tenant.

### gre_tunnel RyuApp

This application watches VM/tunnel port creation/deletion, and
installs/removes flow entries based on port creation/deletion.

### Flow Entries

Ryu installs the following flow entries.

<table>
<tr>
  <th valign="bottom">in port</th>
  <th>
    src table<br>
    table 0<br>
    <table>
      <tr><td>match</td><td>action</td></tr>
    </table>
  </th>
  <th>
    tunnel out<br>
    table 1<br>
    <table>
      <tr><td>match</td><td>action</td></tr>
    </table>
  </th>
  <th>
    local out<br>
    table 2<br>
    <table>
      <tr><td>match</td><td>action</td></tr>
    </table>
  </th>
</tr>
<tr>
  <td>vm port</td>
  <td>
    <table>
      <tr>
        <td>in_port<br>src mac</td>
        <td>set_tunnel<br>goto table 1</td>
      </tr>
    </table>
    <table>
      <tr>
        <td>in_port</td>
        <td>drop</td>
      </tr>
    </table>
  </td>
  <td>
    <table>
      <tr>
        <td>tunnel_id<br>dst mac</td>
        <td>output(tunnel)<br>goto table 2</td>
      </tr>
    </table>
    <table>
      <tr>
        <td>tunnel_id</td>
        <td>goto table 2</td>
      </tr>
    </table>
  </td>
  <td rowspan=2>
    <table>
      <tr>
        <td>tunnel_id<br>dst mac</td>
        <td>output(vm)</td>
      </tr>
    </table>
    <table>
      <tr>
        <td>tunnel_id</td>
        <td>drop</td>
      </tr>
    </table>
  </td>
</tr>
<tr>
  <td>tunnel port</td>
  <td>
    <table>
      <tr>
        <td>in_port<br>tunnel_id</td>
        <td>goto table 2</td>
      </tr>
    </table>
  </td>
  <td></td>
</tr>
</table>

### live-migration

As flows are aware of MAC address of each ports, Ryu updates flow table
for live-migration on each compute nodes. 
When the port of same MAC address is added on another compute node,
Ryu installs flows that duplicates packet so that packets destined to
the MAC address will be duplicated and sent to both ports. 
GARP from hypervisor isn't used.

**(1) before preparation**

![fig7](http://osrg.github.com/ryu/wiki_images/fig7_live-migration_before_preparation.png)

**(2) during migration**

![fig8](http://osrg.github.com/ryu/wiki_images/fig8_live-migration_during_migration.png)

**(3) after migration**

![fig9](http://osrg.github.com/ryu/wiki_images/fig9_live-migration_after_migration.png)


## MAC address based L2 isolation

Ryu also supports MAC address based L2 isolation.
In this case key isn't used.

### MAC learning

When VM sends packets, Ryu determines network uuid from OVS port and then
associates source MAC address to network uuid.

![fig10](http://osrg.github.com/ryu/wiki_images/fig10_mac_learning.png)


### Packet filtering (L2 unicast case)

* When VM sending L2-unicast packet, Ryu checks if the destination MAC
  address belongs to the same network ID of the source MAC address which
  is same to the network uuid that the OVS port is associated to.
    + If no, the packet is dropped.
    + If yes, the packet is sent to ports which belongs to the same
      network uuid and external port.

**unicast filtering**

![fig11](http://osrg.github.com/ryu/wiki_images/fig11_unicast_filtering.png)

**incoming filtering**

![fig12](http://osrg.github.com/ryu/wiki_images/fig12_incoming_filtering.png)


### Packet filtering (L2 broadcast case)

* When VM sending L2-broadcast/multicast packet, Ryu checks the source
  MAC address.
* The packet is sent to all external ports and all OVS ports that belongs
  to the same network uuid of the source MAC address.
* When receiving broadcast/multicast packet from the external ports,
  Ryu checks if the source MAC address belongs to known network uuid.
    + If yes, send the packet to the external ports except incoming one
      and the all OVS ports that belongs to the network uuid.
    + If no, drop the packet.

**broadcast filtering**

![fig13](http://osrg.github.com/ryu/wiki_images/fig13_broadcast_filtering.png)

### live-migration

As of this writing, simple isolation doesn't support live-migration.