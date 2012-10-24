# RYU OpenStack Folsom environment VM image file Japanese HOWTO

## ■ 動作環境

* ホストOS: ubuntu12.04
* 必要なパッケージ: kvm, virtinst

## ■ VMイメージファイルの入手先

http://sourceforge.net/projects/ryu/files/vmimages/Folsom/ryuvm2.qcow2/download
(the size is 315.4 MB)

## ■ 使い方

[all in one node] + [compute node] の2台構成を構築します。

[compute node] の構築手順を繰り返すことで、3台、4台とノードを増やすことができます。


## 1. イメージファイルのコピー

ダウンロードしたイメージファイルを適切な場所へコピーします。

    $ sudo cp ryuvm2.qcow2 /var/lib/libvirt/images/ryu1.qcow2
    $ sudo cp ryuvm2.qcow2 /var/lib/libvirt/images/ryu2.qcow2


## 2. 仮想ネットワークの設定

各ノード(VM)が使用するネットワーク用の仮想ネットワーク(bridge)を作成します。
virt-managerを使用するか、以下の手順で手動にて次に挙げる2つのネットワークを作成します。

+ ryu-pub

    IPアドレス: 192.168.100.1/255.255.255.0

    タイプ: NAT

+ ryu-priv

    IPアドレス: 192.168.0.1/255.255.255.0

    タイプ: NAT

### 2.1. 仮想ネットワークの手動設定手順

virt-managerを使用せず、手動で仮想ネットワークの設定を行う手順を以下に記述します。

仮想ネットワークを定義するXMLファイルを作成します。

    $ sudo vi /etc/libvirt/qemu/network/ryu-priv.xml
    $ sudo vi /etc/libvirt/qemu/network/ryu-pub.xml

ryu-privの定義内容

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

ryu-pubの定義内容

    <network>
      <name>ryu-pub</name>
      <bridge name="br-ryu-pub" />
      <forward/>
      <ip address="192.168.100.1" netmask="255.255.255.0">
      </ip>
    </network>

ryu-priv、ryu-pubを自動起動させるには、次のコマンドでシンボリックリンクを作成します。

    $ sudo ln -s /etc/libvirt/qemu/networks/ryu-priv.xml /etc/libvirt/qemu/networks/autostart/
    $ sudo ln -s /etc/libvirt/qemu/networks/ryu-pub.xml /etc/libvirt/qemu/networks/autostart/

libvirtdをリスタートします。

    $ sudo service libvirt-bin restart


## 3. all in one node の構築

### 3.1 VMの作成

virt-installを使ってVMを作成します。

    $ sudo virt-install --name ryu1 --ram 2048 --vcpus 1 --import --os-type linux \
    --os-variant ubuntuprecise --disk path=/var/lib/libvirt/images/ryu1.qcow2 \
    --network network=ryu-priv --network network=ryu-pub --hvm --virt-type kvm \
    --arch x86_64 --nographics

新しくVMが作成されて自動起動し、ログインプロンプトが表示されます。

"Press any key to continue" と表示されたら'Enter'を入力します。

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

ユーザ名/パスワードにubuntu/ubuntuを入力してログインします。

    ryu login: ubuntu
    Password: 

ログインプロンプトを抜けるには、Ctrl+"]"を入力します。

再度VMにログインするには、"virsh console <domain>"コマンドを実行します。

    $ sudo virsh console ryu1

### 3.2 VMの設定

#### 3.2.1. IPアドレスの設定

デフォルトではDHCPでIPアドレスを取得するようになっているので、これを固定IPアドレスに変更します。

    $ sudo vi /etc/network/intarefaces

/etc/network/interfacesのeth0およびeth1の設定内容を以下の様に変更します。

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

#### 3.2.2. ホスト名の変更

デフォルトでは"ryu"となっています。以下の手順で"ryu1"に変更してください。

    $ sudo sh -c 'echo ryu1 > /etc/hostname'
    $ sudo sed -i 's/^.*ryu.defaultdomain.*$//' /etc/hosts

#### 3.2.3. VMの再起動

VMをrebootすると、再起動後にコマンドプロンプトが表示されます。

    $ sudo reboot
    The system is going down for halt NOW!

    Ubuntu 12.04 LTS ryu ttyS0

    ryu1 login:

### 3.3 devstackの実行

devstack (http://devstack.org) を使用して、openstack環境を構築することができます。

再度VMにログインし、devstackを起動します。

    $ cd devstack
    $ ./stack.sh

## 4. compute node の構築

手順は "3.all in one node の構築" と同様です。

### 4.1 VMの作成

virt-installを使ってVMを作成します。

    $ sudo virt-install --name ryu2 --ram 2048 --vcpus 1 --import --os-type linux \
    --os-variant ubuntuprecise --disk path=/var/lib/libvirt/images/ryu2.qcow2 \
    --network network=ryu-priv --hvm --virt-type kvm --arch x86_64 --nographics

compute nodeのNICはryu-privのみであるため、"network"オプションは1回のみ指定します。

### 4.2 VMの設定

ユーザ名/パスワードにubuntu/ubuntuを入力してログインします。

#### 4.2.1.  IPアドレスの設定

/etc/network/interfacesのeth0の設定内容を以下の様に変更します。

    auto eth0
    iface eth0 inet static
            address 192.168.0.11
            netmask 255.255.255.0
            gateway 192.168.0.1
            dns-nameservers 192.168.0.1

#### 4.2.2. ホスト名の変更

デフォルトでは"ryu"となっています。以下の手順で"ryu2"に変更します。

    $ sudo sh -c 'echo ryu2 > /etc/hostname'
    $ sudo sed -i 's/^.*ryu.defaultdomain.*$//' /etc/hosts

#### 4.2.3. VMの再起動

VMをrebootしてください。

    $ sudo reboot

### 4.3 devstackの実行

再度VMにログインし、devstackを起動します。

    $ cd devstack
    $ ./stack.sh


## 5. openstack環境の使用例

実際にopenstack上でインスタンスを起動します。
tenant-idは"demo"と"mode"が用意されており、同一のtenant-idをもつインスタンス同士のみがアクセス可能となっています。

環境変数を設定します。

    $ cd ~/devstack
    $ source openrc admin admin

[all in one node] と [compute node] 上でnova-computeが動作していることを確認します。

    $ nova-manage service list
    Binary           Host                                 Zone             Status     State Updated_At
    nova-compute     controller                           nova             enabled    :-)   2012-10-11 09:17:46
    nova-cert        controller                           nova             enabled    :-)   2012-10-11 09:17:51
    nova-scheduler   controller                           nova             enabled    :-)   2012-10-11 09:17:43
    nova-consoleauth controller                           nova             enabled    :-)   2012-10-11 09:17:47
    nova-compute     compute                              nova             enabled    :-)   2012-10-11 09:17:48
    $


### 5.1. VMの起動

次のコマンドでVMを起動します。

    nova boot --flavor <flavor-id> --image <image-id> --nic net-id=<net-id> <VM name>

実行例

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
    $ nova list
    +--------------------------------------+------+--------+---------------+
    | ID                                   | Name | Status | Networks      |
    +--------------------------------------+------+--------+---------------+
    | 3f22f259-ab36-435e-9d58-1b5c5efb1b57 | vm1  | ACTIVE | net1=10.0.0.3 |
    +--------------------------------------+------+--------+---------------+


### 5.2. Security Groupsの設定

次のコマンドでSecurity Groupsの設定を行います。

    nova secgroup-add-rule <group name> icmp <from-type> <to-type> <cidr>
    nova secgroup-add-rule <group name> tcp <from-port> <to-port> <cidr>
    nova secgroup-add-rule <group name> udp <from-port> <to-port> <cidr>

実行例

    $ nova secgroup-add-rule default icmp -1 -1 0.0.0.0/0
    $ nova secgroup-add-rule default tcp 22 22 0.0.0.0/0


### 5.3. Floating IPの割り当て

次のコマンドでVMにFloating IPを割り当てます。

    quantum floatingip-create <net-id>
    quantum floatingip_associate <float-id> <port-id>

実行例

    $ quantum net-list
    +--------------------------------------+---------+--------------------------------------+
    | id                                   | name    | subnets                              |
    +--------------------------------------+---------+--------------------------------------+
    | c265268c-7d86-4561-a30a-475fc8beddfe | ext_net | cf74c5a1-0c5b-4810-b7d4-98e6ea724680 |
    | c426ba2c-de29-4744-a072-77e7bf6d87d9 | net1    | f18c803a-8420-484a-a975-23d7be479515 |
    +--------------------------------------+---------+--------------------------------------+
    $ quantum port-list
    +--------------------------------------+------+-------------------+---------------------------------------------------------------------------------+
    | id                                   | name | mac_address       | fixed_ips                                                                       |
    +--------------------------------------+------+-------------------+---------------------------------------------------------------------------------+
    | 2487aacc-bc52-4b28-b959-f20989288ec5 |      | fa:16:3e:27:2e:9e | {"subnet_id": "f18c803a-8420-484a-a975-23d7be479515", "ip_address": "10.0.0.3"} |
    | 2643f293-6170-464e-9d7b-0057769ff01b |      | fa:16:3e:8e:19:c2 | {"subnet_id": "f18c803a-8420-484a-a975-23d7be479515", "ip_address": "10.0.0.1"} |
    | 8d13c7cb-eeee-4744-97d8-1eacf16b7264 |      | fa:16:3e:0e:55:8b | {"subnet_id": "f18c803a-8420-484a-a975-23d7be479515", "ip_address": "10.0.0.2"} |
    +--------------------------------------+------+-------------------+---------------------------------------------------------------------------------+
    $ quantum floatingip-create c265268c-7d86-4561-a30a-475fc8beddfe
    Created a new floatingip:
    +---------------------+--------------------------------------+
    | Field               | Value                                |
    +---------------------+--------------------------------------+
    | fixed_ip_address    |                                      |
    | floating_ip_address | 192.168.100.3                        |
    | floating_network_id | c265268c-7d86-4561-a30a-475fc8beddfe |
    | id                  | dcfeeb00-298f-4b17-9b85-b1918a2ae84d |
    | port_id             |                                      |
    | router_id           |                                      |
    | tenant_id           | 1082ef1b89004ff58e6af9b9fac20026     |
    +---------------------+--------------------------------------+
    $ quantum floatingip-associate dcfeeb00-298f-4b17-9b85-b1918a2ae84d 2487aacc-bc52-4b28-b959-f20989288ec5
    Associated floatingip dcfeeb00-298f-4b17-9b85-b1918a2ae84d
    $ quantum floatingip-list
    +--------------------------------------+------------------+---------------------+--------------------------------------+
    | id                                   | fixed_ip_address | floating_ip_address | port_id                              |
    +--------------------------------------+------------------+---------------------+--------------------------------------+
    | dcfeeb00-298f-4b17-9b85-b1918a2ae84d | 10.0.0.3         | 192.168.100.3       | 2487aacc-bc52-4b28-b959-f20989288ec5 |
    +--------------------------------------+------------------+---------------------+--------------------------------------+


### 5.4. リモートホストからVMへのアクセス

VMへのpingおよびSSHログインが行えます。

ping実行例

    $ ping -c 10 192.168.100.3
    PING 192.168.100.3 (192.168.100.3) 56(84) bytes of data.
    64 bytes from 192.168.100.3: icmp_req=1 ttl=63 time=13.2 ms
    64 bytes from 192.168.100.3: icmp_req=2 ttl=63 time=0.718 ms
    64 bytes from 192.168.100.3: icmp_req=3 ttl=63 time=0.843 ms
    64 bytes from 192.168.100.3: icmp_req=4 ttl=63 time=0.838 ms
    64 bytes from 192.168.100.3: icmp_req=5 ttl=63 time=0.892 ms
    64 bytes from 192.168.100.3: icmp_req=6 ttl=63 time=0.798 ms
    64 bytes from 192.168.100.3: icmp_req=7 ttl=63 time=0.803 ms
    64 bytes from 192.168.100.3: icmp_req=8 ttl=63 time=0.765 ms
    64 bytes from 192.168.100.3: icmp_req=9 ttl=63 time=0.858 ms
    64 bytes from 192.168.100.3: icmp_req=10 ttl=63 time=0.824 ms
    
    --- 192.168.100.3 ping statistics ---
    10 packets transmitted, 10 received, 0% packet loss, time 9008ms
    rtt min/avg/max/mdev = 0.718/2.055/13.216/3.720 ms

SSHログイン実行例

    $ ssh cirros@192.168.100.3
    The authenticity of host '192.168.100.3 (192.168.100.3)' can't be established.
    RSA key fingerprint is a0:ed:1a:09:3a:35:21:5f:86:4e:8e:be:c0:c5:93:bd.
    Are you sure you want to continue connecting (yes/no)? yes
    Warning: Permanently added '192.168.100.3' (RSA) to the list of known hosts.
    cirros@192.168.100.3's password: cubswin:)
    $ ifconfig
    eth0      Link encap:Ethernet  HWaddr FA:16:3E:27:2E:9E  
              inet addr:10.0.0.3  Bcast:10.0.0.255  Mask:255.255.255.0
              inet6 addr: fe80::f816:3eff:fe27:2e9e/64 Scope:Link
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
              RX packets:105 errors:0 dropped:0 overruns:0 frame:0
              TX packets:183 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:1000 
              RX bytes:13582 (13.2 KiB)  TX bytes:21578 (21.0 KiB)
              Interrupt:11 Base address:0xa000 
    
    lo        Link encap:Local Loopback  
              inet addr:127.0.0.1  Mask:255.0.0.0
              inet6 addr: ::1/128 Scope:Host
              UP LOOPBACK RUNNING  MTU:16436  Metric:1
              RX packets:0 errors:0 dropped:0 overruns:0 frame:0
              TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
              collisions:0 txqueuelen:0 
              RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
    
    $ exit
    Connection to 192.168.100.3 closed.
