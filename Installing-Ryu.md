# Installing Ryu

## Quick start

    git clone git://github.com/osrg/ryu.git
    cd ryu
    PYTHONPATH=. ./bin/ryu-manager ryu/app/simple_switch.py

## Requirements

  * python 2.6+
  * python-gevent
  * python-routes
  * python-webob
  * python-paramiko

## Install from the source

### Get the code

The following command clones the latest code.

    git clone git://github.com/osrg/ryu.git
    cd ryu

### Installing from the source

    python ./setup.py install

## Install via pip

    pip install ryu

## Invoke Ryu

The following command starts Ryu.

    ryu-manager

But ryu-manager itself doesn't provide useful functionalities.
ryu-manager just provides an environment to run Ryu applications,
which provide functionalities which you likely want.
The following command starts ryu-manager and makes it load
a Ryu application 'simple_switch', which implements L2 leaning switch
functionality.

    ryu-manager ryu/app/simple_switch.py

You can load any number of Ryu applications simultaneously.

    ryu-manager ryu/app/simple_switch.py ryu/app/rest.py

If you are interested in other options, try:

    ryu-manager --help
