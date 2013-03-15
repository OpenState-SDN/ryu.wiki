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

http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryuvm3.qcow2/download

The downloading automatically starts (the size is 328.9 MB).

Also you can download configuration file for VM and virtual network from the following
URLs.

http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu1.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu2.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu_pub.xml/download <br>
http://sourceforge.net/projects/ryu/files/vmimages/Grizzly/ryu_priv.xml/download

Then you copy it to appropriate places:

    $ sudo cp ryuvm3.qcow2 /var/lib/libvirt/images/ryu1.qcow2
    $ sudo cp ryuvm3.qcow2 /var/lib/libvirt/images/ryu2.qcow2
    $ sudo cp ryu1.xml ryu2.xml /etc/libvirt/qemu/
    $ sudo cp ryu_pub.xml ryu_priv.xml /etc/libvirt/qemu/networks/

## 3. Configure virtual networks

Reload configuration files and start virtual networks.

    $ sudo service libvirt-bin reload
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

    $ virsh start ryu1
    Domain ryu1 started
    
    $ virsh list
     Id Name                 State
    ----------------------------------
      1 ryu1                 running
    

Wait for VM to boot. VM obtains several network informations(IP Address,
Host name, DNS Server Address, etc) by DHCP.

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

    $ virsh start ryu2
    Domain ryu2 started
    

Log in and start devstack:

    $ ssh ubuntu@192.168.0.11
    $ cd devstack
    $ ./stack.sh


## 6. Enjoying OpenStack Nova environment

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
    | 9da66905-9378-4595-98ad-51e8f6d729e1 | nova    | 801c76af-74b3-4fbe-a9f5-be6472295185             |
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
