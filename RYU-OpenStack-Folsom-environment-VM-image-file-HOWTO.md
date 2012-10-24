# RYU OpenStack Folsom environment VM image file HOWTO

## 1. Introduction

It's not easy to set up an OpenStack Nova environment. This VM image
file enables you to easily set up Nova environment with Ryu in your
desktop machine. Several KVM instances run on your machine. They work
like a multi-node OpenStack environment. We tested this VM image file
on ubuntu12.04 (you need to install virtinst package). But the file
might work fine too on other distributions.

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

http://sourceforge.net/projects/ryu/files/vmimages/Folsom/ryuvm2.qcow2/download

The downloading automatically starts (the size is 315.4 MB).

Then you copy it to appropriate places:

    $ sudo cp ryuvm2.qcow2 /var/lib/libvirt/images/ryu1.qcow2
    $ sudo cp ryuvm2.qcow2 /var/lib/libvirt/images/ryu2.qcow2


## 3. Configurating virtual networks

Create two virtual networks used by each node.

+ ryu-pub

    IP address: 192.168.100.1/255.255.255.0

    Type: NAT

+ ryu-priv

    IP address: 192.168.0.1/255.255.255.0

    Type: NAT

You can use "virt-manager" or follow the instructions below to create networks manually.

Create XML file that defining the virtual network.

    $ sudo vi /etc/libvirt/qemu/network/ryu-priv.xml
    $ sudo vi /etc/libvirt/qemu/network/ryu-pub.xml

Content of "ryu-priv.xml":

    <network>
      <name>ryu-priv</name>
      <bridge name="br-ryu-priv" />
      <forward/>
      <ip address="192.168.0.1" netmask="255.255.255.0">
        <dhcp>
          <range start="192.168.0.100" end="192.168.0.254" />
        </dhcp>
      </ip>
    </network>
    
Content of "ryu-pub.xml":

    <network>
      <name>ryu-pub</name>
      <bridge name="br-ryu-pub" />
      <forward/>
      <ip address="192.168.100.1" netmask="255.255.255.0">
      </ip>
    </network>

To start "ryu-priv" and "ryu-pub" automatically, make the symbolic link of the
XML file in the appropriate place.

    $ sudo ln -s /etc/libvirt/qemu/networks/ryu-priv.xml /etc/libvirt/qemu/networks/autostart/
    $ sudo ln -s /etc/libvirt/qemu/networks/ryu-pub.xml /etc/libvirt/qemu/networks/autostart/

Then restart libvirtd.

    $ sudo service libvirt-bin restart


## 4. Setting up an all-in-on node VM

Use 'virt-install' tool:

    $ sudo virt-install --name ryu1 --ram 2048 --vcpus 1 --import --os-type linux \
      --os-variant ubuntuprecise --disk path=/var/lib/libvirt/images/ryu1.qcow2 \
      --network network=ryu-priv --network network=ryu-pub --hvm --virt-type kvm \
      --arch x86_64 --nographics

A new VM is created and automatically starts up. You should see a
login prompt. When "Press any key to continue" message shows up, press
the Enter key:

    Starting install...
    Creating domain...                                       |    0 B     00:01     
    
    Connected to domain ryu1
    Escape character is ^]
    Press any key to continue.
    Press any key to continue.
    Press any key to continue.    <------------- press [Enter]
    Boot from (hd0,0) ext4   9b86fc65-39bc-41c3-9c94-8375ddb38783
    Starting up ...
    
    Ubuntu 12.04.1 LTS ryu ttyS0
    
    ryu login: 

Log in with the username 'ubuntu' and the password 'ubuntu'

## 5. Configurating the all-in-one node VM

First, you need to configure the IP address; change
/etc/network/intarefaces file to use a static IP instead of DHCP.

    $ sudo vi /etc/network/intarefaces

This instruction uses 192.168.0.0/24 subnet and uses 192.168.0.10
for the all-in-one node. You need to modify /etc/network/interfaces
file in the following way:

    auto eth0
    iface eth0 inet static
            address 192.168.0.10
            netmask 255.255.255.0
            gateway 192.168.0.1
            dns-nameservers 192.168.0.1
    
    auto eth1
    iface eth1 inet manual
            up ip link set up $IFACE
            up ip link set $IFACE promisc on
            down ip link set $IFACE promisc off
            down ip link set down $IFACE

Secondly, change the hostname ('ryu' by default).

    $ sudo sh -c 'echo ryu1 > /etc/hostname'
    $ sudo sed -i 's/^.*ryu.defaultdomain.*$//' /etc/hosts

Then reboot the VM.

    $ sudo reboot


## 6. Starting devstack

We use the devstack script (http://devstack.org), a shell script to
build complete OpenStack development environments.

The VM starts up, again log in with "ubuntu" user and "ubuntu"
password.
Now you are ready to start devstack:

    $ cd devstack
    $ ./stack.sh


## 7. Setting up compute node(s)

You can add a compute node in the same way as you did for the all-in-one node.

Use 'virt-install' tool:

    $ sudo virt-install --name ryu2 --ram 2048 --vcpus 1 --import --os-type linux \
     --os-variant ubuntuprecise --disk path=/var/lib/libvirt/images/ryu2.qcow2 \
     --network network=ryu-priv --hvm --virt-type kvm --arch x86_64 --nographics

Note that a compute node has only ryu-priv network, so "network" option is specified only once.

Log in with the username 'ubuntu' and the password 'ubuntu'

Configure the IP address.

    auto eth0
    iface eth0 inet static
            address 192.168.0.11
            netmask 255.255.255.0
            gateway 192.168.0.1
            dns-nameservers 192.168.0.1

Change the hostname.

    $ sudo sh -c 'echo ryu2 > /etc/hostname'
    $ sudo sed -i 's/^.*ryu.defaultdomain.*$//' /etc/hosts

Reboot the VM.

    $ sudo reboot

The VM starts up, log in again and start devstack:

    $ cd devstack
    $ ./stack.sh


## 8. Enjoying OpenStack Nova environment

After succesful run of stack.sh on the all-in-one node (i.e. step 6),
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
    $ nova-manage service list
    Binary           Host                                 Zone             Status     State Updated_At
    nova-compute     controller                           nova             enabled    :-)   2012-10-11 09:17:46
    nova-cert        controller                           nova             enabled    :-)   2012-10-11 09:17:51
    nova-scheduler   controller                           nova             enabled    :-)   2012-10-11 09:17:43
    nova-consoleauth controller                           nova             enabled    :-)   2012-10-11 09:17:47
    nova-compute     compute                              nova             enabled    :-)   2012-10-11 09:17:48

NOTE: the results depends on your setup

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
    | 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      | {}          |
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+-------------+
    $ nova image-list
    +--------------------------------------+---------------------------------+--------+--------+
    | ID                                   | Name                            | Status | Server |
    +--------------------------------------+---------------------------------+--------+--------+
    | c0051ff9-39a6-405d-b671-b56c08bd7dfa | cirros-0.3.0-x86_64-uec         | ACTIVE |        |
    | 4afc9464-5d14-4892-a900-186ac45db9ab | cirros-0.3.0-x86_64-uec-kernel  | ACTIVE |        |
    | 6ed779fb-6555-40e8-91ad-0cf008d38573 | cirros-0.3.0-x86_64-uec-ramdisk | ACTIVE |        |
    +--------------------------------------+---------------------------------+--------+--------+
    $ quantum net-list
    +--------------------------------------+---------+--------------------------------------+
    | id                                   | name    | subnets                              |
    +--------------------------------------+---------+--------------------------------------+
    | c265268c-7d86-4561-a30a-475fc8beddfe | ext_net | cf74c5a1-0c5b-4810-b7d4-98e6ea724680 |
    | c426ba2c-de29-4744-a072-77e7bf6d87d9 | net1    | f18c803a-8420-484a-a975-23d7be479515 |
    +--------------------------------------+---------+--------------------------------------+
    $ nova boot --flavor 1 --image c0051ff9-39a6-405d-b671-b56c08bd7dfa --nic net-id=c426ba2c-de29-4744-a072-77e7bf6d87d9 vm1

Here c0051ff9-39a6-405d-b671-b56c08bd7dfa is obtained by the above "nova image-list" and c426ba2c-de29-4744-a072-77e7bf6d87d9 is obtained by "quantum net-list".

    $ nova list
    +--------------------------------------+------+--------+---------------+
    | ID                                   | Name | Status | Networks      |
    +--------------------------------------+------+--------+---------------+
    | 3f22f259-ab36-435e-9d58-1b5c5efb1b57 | vm1  | ACTIVE | net1=10.0.0.3 |
    +--------------------------------------+------+--------+---------------+
