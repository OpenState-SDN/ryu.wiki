# Components of Ryu

## Executables
bin

### ryu-manager
The main executable.

## Base components
ryu/base

### app_manager.py
The central management of Ryu applications.
* Load Ryu applications.
* Provide 'contexts' to Ryu applications.
* Route messages among Ryu applications.

## OpenFlow controller
ryu/controller

## OpenFlow wire protocol encoder and decoder
ryu/ofproto

## Ryu applications
ryu/app
ryu/topology

## Libraries
ryu/lib

## Third party libraries
ryu/contrib
