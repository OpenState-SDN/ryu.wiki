# RYU OpenStack Grizzly environment VM image file HOWTO

## 1. Introduction

It's not easy to set up an OpenStack Nova environment. This VM image
file enables you to easily set up Nova environment with Ryu in your
desktop machine. Several KVM instances run on your machine. They work
like a multi-node OpenStack environment. We tested this VM image file
on ubuntu12.04 (you need to install libvirt-bin and kvm package). But
the file might work fine too on other distributions.

A multi-node environment consists of a single all-in-one node and
several compute nodes. The all-in-one node provides all the services of
Nova (also works as a compute node). You can add as many compute nodes
as you like. We give an instruction how to set up a multi-node
environment consisting of two nodes: one all-in-one node and one
compute node.

Compute nodes run Qemu VMs. They are compute resource that the
OpenStack Nova environment provides. In another way, you manage Qemu
VMs with nova commands.


## 2. Getting the VM image file

Open the following URL with a browser:

http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryuvm3-1.qcow2/download

The downloading automatically starts (the size is 328.8 MB).

Also you can download configuration file for VM and virtual network from the following
URLs.

http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu1.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu2.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu_pub.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu_priv.xml/download

Then you copy it to appropriate places:

    $ sudo cp ryuvm3-1.qcow2 /var/lib/libvirt/images/ryu1.qcow2
    $ sudo cp ryuvm3-1.qcow2 /var/lib/libvirt/images/ryu2.qcow2

## 3. Configure virtual networks

Define virtual networks from above xml files and start them.

    $ virsh net-define ryu_priv.xml
    Network ryu_priv defined from ryu_priv.xml
    
    $ virsh net-define ryu_pub.xml
    Network ryu_pub defined from ryu_pub.xml
    
    $ virsh net-list --all
    Name                 State      Autostart
    -----------------------------------------
    default              inactive   no        
    ryu_priv             inactive   no        
    ryu_pub              inactive   no        
    
    $ virsh net-start ryu_pub
    Network ryu_pub started
    
    $ virsh net-start ryu_priv
    Network ryu_priv started
    
    $ virsh net-list
    Name                 State      Autostart
    -----------------------------------------
    ryu_priv             active     no        
    ryu_pub              active     no        
    

To start "ryu_pub" and "ryu_priv" automatically, run the following commands.

    $ virsh net-autostart ryu_pub
    Network ryu_pub marked as autostarted
    
    $ virsh net-autostart ryu_priv
    Network ryu_priv marked as autostarted
    
    $ virsh net-list
    Name                 State      Autostart
    -----------------------------------------
    ryu_priv             active     yes       
    ryu_pub              active     yes       
    

Add a route to the public network to access a floating IP address.

    $ sudo route add -net 192.168.100.0/24 gw 192.168.0.10


## 4. Start an all-in-one node

Run virsh to start an all-in-one node VM.

    $ virsh define ryu1.xml
    Domain ryu1 defined from ryu1.xml
    
    $ virsh start ryu1
    Domain ryu1 started
    
    $ virsh list
     Id Name                 State
    ----------------------------------
      1 ryu1                 running
    

Wait for VM to boot. VM obtains several network informations(IP Address,
Host name, DNS Server Address, etc) by DHCP. <br>
After VM booted, you can log in by SSH or 'virsh console' with the username
'ubuntu' and the password 'ubuntu'.

    $ ssh ubuntu@192.168.0.10
    ubuntu@192.168.0.10's password: ubuntu
    Welcome to Ubuntu 12.04.2 LTS (GNU/Linux 3.2.0-38-generic x86_64)
    
     * Documentation:  https://help.ubuntu.com/
    
    The programs included with the Ubuntu system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.
    
    Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
    applicable law.
    
    To run a command as administrator (user "root"), use "sudo <command>".
    See "man sudo_root" for details.
    
    ubuntu@ryu1:~$ 


We use the devstack script (http://devstack.org), a shell script to
build complete OpenStack development environments.

Now you are ready to start devstack:

    $ cd devstack
    $ ./stack.sh


## 5. Start compute node(s)

You can add a compute node in the same way as you did for the all-in-one node.

Start a compute node VM.

    $ virsh define ryu2.xml
    Domain ryu2 defined from ryu2.xml
    
    $ virsh start ryu2
    Domain ryu2 started
    

Log in and start devstack:

    $ ssh ubuntu@192.168.0.11
    $ cd devstack
    $ ./stack.sh

If you want to add a further compute node, please refer to following "Add compute nodes".

## 6. Enjoying OpenStack Nova environment

After succesful run of stack.sh on the all-in-one node (i.e. step 4),
you'll have eucarc and openrc in the devstack directory.

### GUI example

* Run your web browser and connect to http://192.168.0.10. (you need to use "ip address of all-in-one" here). Then you'll see the dashboard login screen.
* login as admin
    user: admin
    pass: admin
    Now you can operate on it.
+ press project tab and select project name to demo or mode
- press instances & volumes button
- press launch instance
  Then you'll have a dialog
* Input server name and press launch instance button
  (customize other parameter as you like)
  Then you'll have a guest VM instance in demo/mode
* wait the instance boots up
* press the instance name, then switches to instance the detail screen
* press VNC tab, then you'll have the login console of the guest VM instance
* operate in the guest VM instance. do what you want

### Command line example
On all-in-one node

    $ cd devstack
    $ . ./openrc admin admin
    $ nova host-list
    +-----------+-------------+----------+
    | host_name | service     | zone     |
    +-----------+-------------+----------+
    | ryu1      | cert        | internal |
    | ryu1      | compute     | nova     |
    | ryu1      | conductor   | internal |
    | ryu1      | consoleauth | internal |
    | ryu1      | scheduler   | internal |
    | ryu2      | compute     | nova     |
    +-----------+-------------+----------+

Run the guest VM instance by "demo" user

    $ . ./openrc demo demo
    $ nova flavor-list
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+-------------+
    | ID | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public | extra_specs |
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+-------------+
    | 1  | m1.tiny   | 512       | 0    | 0         |      | 1     | 1.0         | True      | {}          |
    | 2  | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      | {}          |
    | 3  | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      | {}          |
    | 4  | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      | {}          |
    | 42 | m1.nano   | 64        | 0    | 0         |      | 1     | 1.0         | True      | {}          |
    | 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      | {}          |
    | 84 | m1.micro  | 128       | 0    | 0         |      | 1     | 1.0         | True      | {}          |
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+-------------+
    $ nova image-list
    +--------------------------------------+---------------------------------+--------+--------+
    | ID                                   | Name                            | Status | Server |
    +--------------------------------------+---------------------------------+--------+--------+
    | 6739e47b-e529-46f3-95d4-892d302c1453 | cirros-0.3.1-x86_64-uec         | ACTIVE |        |
    | 44570c44-0769-4b41-8c9d-6f18786e7a64 | cirros-0.3.1-x86_64-uec-kernel  | ACTIVE |        |
    | e9293ea2-f3a9-4819-a92c-0c638156345d | cirros-0.3.1-x86_64-uec-ramdisk | ACTIVE |        |
    +--------------------------------------+---------------------------------+--------+--------+
    $ quantum net-list
    +--------------------------------------+---------+--------------------------------------------------+
    | id                                   | name    | subnets                                          |
    +--------------------------------------+---------+--------------------------------------------------+
    | 620f0387-2848-447c-9872-e457ba8609c9 | private | fcd24fca-fefc-4285-b3b4-90b9b93e6a0f 10.0.0.0/24 |
    | 9da66905-9378-4595-98ad-51e8f6d729e1 | public  | 801c76af-74b3-4fbe-a9f5-be6472295185             |
    +--------------------------------------+---------+--------------------------------------------------+
    $ nova boot --flavor m1.nano --image 6739e47b-e529-46f3-95d4-892d302c1453 --nic net-id=620f0387-2848-447c-9872-e457ba8609c9 vm1

Here 6739e47b-e529-46f3-95d4-892d302c1453 is the image ID of "cirros-0.3.1-x86_64-uec"
obtained by the above "nova image-list" and 620f0387-2848-447c-9872-e457ba8609c9 is
the network ID of "private" obtained by "quantum net-list".

    $ nova list
    +--------------------------------------+------+--------+------------------+
    | ID                                   | Name | Status | Networks         |
    +--------------------------------------+------+--------+------------------+
    | cee659b3-fd89-4756-b8d0-63f1f8d38d59 | vm1  | ACTIVE | private=10.0.0.3 |
    +--------------------------------------+------+--------+------------------+

## 7. Customize

### Add compute nodes

It is easy to add a compute node, but there are some instructions.

First, copy the VM image for the new compute node.

    $ sudo cp ryuvm3-1.qcow2 /var/lib/libvirt/images/ryu3.qcow2

Second, copy the configuration file of a compute node and modify it.

    $ sudo cp ryu2.xml /etc/libvirt/qemu/ryu3.xml
    $ sudo vi /etc/libvirt/qemu/ryu3.xml

This is the contents of the file modified.

    <domain type='kvm'>
      <name>ryu3</name>
      <uuid>03dfd296-b24b-436a-8bbf-5aa2c6c3f7d7</uuid>
      <memory>2097152</memory>
      <currentMemory>2097152</currentMemory>
      <vcpu>1</vcpu>
      <os>
        <type arch='x86_64' machine='pc-1.0'>hvm</type>
        <boot dev='hd' />
      </os>
      <features>
        <acpi />
        <apic />
        <pae />
      </features>
      <clock offset='utc' />
      <on_poweroff>destroy</on_poweroff>
      <on_reboot>restart</on_reboot>
      <on_crash>restart</on_crash>
      <devices>
        <emulator>/usr/bin/kvm</emulator>
        <disk type='file' device='disk'>
          <driver name='qemu' type='qcow2' />
          <source file='/var/lib/libvirt/images/ryu3.qcow2' />
          <target dev='vda' bus='virtio' />
          <address type='pci' domain='0x0000' bus='0x00' slot='0x05' function='0x0' />
        </disk>
        <interface type='network'>
          <mac address='10:00:00:00:00:31' />
          <source network='ryu_pub' />
          <model type='virtio' />
          <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0' />
        </interface>
        <interface type='network'>
          <mac address='10:00:00:00:00:32' />
          <source network='ryu_priv' />
          <model type='virtio' />
          <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0' />
        </interface>
        <serial type='pty'>
          <target port='0' />
        </serial>
        <console type='pty'>
          <target type='serial' port='0' />
        </console>
        <memballoon model='virtio'>
          <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0' />
        </memballoon>
      </devices>
    </domain>

You should modify the following values.
* name

> \<name\>ryu3\</name\>

Specify the name of new VM.

* uuid

> \<uuid\>03dfd296-b24b-436a-8bbf-5aa2c6c3f7d7\</uuid\>

Specify the unique value of uuid format. It can be generated by uuidgen command.

* devices/disk/source

> \<source file='/var/lib/libvirt/images/ryu3.qcow2' /\>

Specify the path to the new VM image.

* devices/interface/mac

> \<mac address='10:00:00:00:00:31' /\> <br>
> \<mac address='10:00:00:00:00:32' /\>

Specify the unique MAC address for the new VM. <br>
Note that there are two NICs, so you should modify two values. <br>
The MAC address of first one is also used in the network configuration below.

Third, modify the network configuration of 'ryu_pub'.

    $ vi /etc/libvirt/qemu/networks/ryu_pub.xml

    <network>
      <name>ryu_pub</name>
      <bridge name='br_ryu_pub' />
      <mac address='10:00:00:00:00:01' />
      <forward mode='nat' />
      <ip address='192.168.0.1' netmask='255.255.255.0'>
        <dhcp>
          <range start='192.168.0.100' end='192.168.0.254' />
          <host mac='10:00:00:00:00:11' name='ryu1' ip='192.168.0.10' />
          <host mac='10:00:00:00:00:21' name='ryu2' ip='192.168.0.11' />
          <host mac='10:00:00:00:00:31' name='ryu3' ip='192.168.0.12' />
        </dhcp>
      </ip>
    </network>

Add the host element of the new VM to the dhcp content.

> \<host mac='10:00:00:00:00:31' name='ryu3' ip='192.168.0.12' /\>

The MAC address is the value of the first NIC which you specified in the VM configuration above. <br>
"ryu1" is the special name for the all-in-one node. VM of the name except it becomes a compute node.

At last, restart libvirt-bin.

Note that it is necessary for all VMs to be terminated.

    $ sudo service libvirt-bin restart
    $ virsh list --all
     Id Name                 State
    ----------------------------------
      - ryu1                 shut off
      - ryu2                 shut off
      - ryu3                 shut off
    
    $ virsh net-dumpxml ryu_pub
    <network>
      <name>ryu_pub</name>
      <uuid>dbff70a6-7a78-8e5a-6b08-d96e1c8d19bf</uuid>
      <forward mode='nat'/>
      <bridge name='br_ryu_pub' stp='on' delay='0' />
      <mac address='10:00:00:00:00:01'/>
      <ip address='192.168.0.1' netmask='255.255.255.0'>
        <dhcp>
          <range start='192.168.0.100' end='192.168.0.254' />
          <host mac='10:00:00:00:00:11' name='ryu1' ip='192.168.0.10' />
          <host mac='10:00:00:00:00:21' name='ryu2' ip='192.168.0.11' />
          <host mac='10:00:00:00:00:31' name='ryu3' ip='192.168.0.12' />
        </dhcp>
      </ip>
    </network>
    
### Change an IP address

By default, an IP address in the range of 192.168.0.0/24 is assigned to VM. <br>
If you want to change the IP range, follow this instructions.

Modify the configuration of ryu_pub in /etc/libvirt/qemu/networks/ryu_pub.xml.
In this example, the IP range is set in 172.16.0.0/24.

* ip

> \<ip address='172.16.0.1' netmask='255.255.255.0'\>

* dhcp/range

> \<range start='172.16.0.100' end='172.16.0.254' /\>

* dhcp/host

> \<host mac='10:00:00:00:00:11' name='ryu1' ip='172.16.0.10' /\> <br>
> \<host mac='10:00:00:00:00:21' name='ryu2' ip='172.16.0.11' /\>

Then, restart libvirt-bin after confirm there are no VMs.

    $ sudo service libvirt-bin restart

Start VMs and modify ~/devstack/localrc on each VM.

    HOST_NAME=$(hostname)
    SERVICE_HOST_NAME=ryu1
    SERVICE_HOST=172.16.0.10
    
    if [ "$HOST_NAME" = "$SERVICE_HOST_NAME" ]; then
        # controller node
        disable_service n-net
        enable_service q-svc q-agt q-dhcp q-l3 q-meta quantum ryu
    else
        # compute node
        disable_all_services
        enable_service n-cpu q-agt quantum
    fi
    
    FLOATING_RANGE=192.168.100.0/24
    Q_PLUGIN=ryu
    <snip>

* SERVICE_HOST

> SERVICE_HOST=172.16.0.10

Specify the IP address of the all-in-one node (ryu1).

* FLOATING_RANGE

> FLOATING_RANGE=192.168.100.0/24

If you want to change the Floating IP range, modify this value.

At last, modify the route to the Floating IP address on the physical host.

    $ sudo route add -net 192.168.100.0/24 gw 172.16.0.10


### Network model of Ryu

By default configuration, Ryu constructs GRE tunneled network. <br>
Ryu is also supporting VLAN network model. <br>
If you want to use VLAN network, modify localrc on each VM.

    <snip>
    # ryu
    RYU_API_HOST=$SERVICE_HOST
    RYU_OFP_HOST=$SERVICE_HOST
    ## GRE
    #RYU_APPS=ryu.app.gre_tunnel,ryu.app.quantum_adapter,ryu.app.rest,ryu.app.rest_conf_switch,ryu.app.rest_tunnel,ryu.app.tunnel_port_updater,ryu.app.rest_quantum
    ## VLAN
    RYU_APPS=ryu.app.simple_vlan,ryu.app.quantum_adapter,ryu.app.rest,ryu.app.rest_conf_switch,ryu.app.rest_tunnel,ryu.app.rest_quantum
    RYU_INTERNAL_INTERFACE=eth1
    <snip>

Comment out the first RYU_APPS and uncomment the second RYU_APPS and RYU_INTERNAL_INTERFACE.

GRE tunneled network:

      ----+----------------+--- br_ryu_pub
          |     _______    |
          |    /  GRE  \   |
    +---[eth0]-|-+   +-|-[eth0]---+
    |          / |   | \          |
    |  <br-int>  |   |  <br-int>  |
    |            |   |            |
    +------------+   +------------+

VLAN network:

      ----+----------------+--- br_ryu_pub
          |                |
          |                |
    +---[eth0]---+   +---[eth0]---+
    |            |   |            |
    |  <br-int>  |   |  <br-int>  |
    |     |      |   |     |      |
    +---[eth1]---+   +---[eth1]---+
          |      VLAN      |
      ----+----------------+--- br_ryu_priv
