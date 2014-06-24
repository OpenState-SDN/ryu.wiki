In this tutorial Port knocking application leveraging OpenState features has been explained step by step.

At the first step, you need to install the OpenState softswitch as openflow switch in Mininet as explained here <http://openstate-sdn.github.io/>. The completeness of this step leads Mininet to use OpenState as its OpenFlow user space switch. 

1) Launch portknock application in Mininet by typing the following command:

    $ ryu-manager ryu/ryu/app/openstate/portknock.py

