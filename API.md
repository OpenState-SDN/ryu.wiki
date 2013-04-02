# Ryu application APIs

## RyuApp class and class members

A Ryu application is a python module which defines a subclass of
app_manager.RyuApp.
If two or more such classes are defined in a module, the first one
(by name order) will be used.

A RyuApp subclass can have attributes with the following special names,
which are recognized by app_manager.
### _CONTEXTS
A dictionary to list contexts used by this Ryu Application.
Its key is a name of context and its value is an ordinary class
which implements the context.  The class is instantiated by app_manager
and the instance is shared among RyuApp subclasses which has _CONTEXTS
member with the same key.  A RyuApp subclass can obtain a reference to
the instance via its __init__'s kwargs as the following.
```python
    _CONTEXTS = {
        'network': network.Network,
        'dpset': dpset.DPSet,
    }

    def __init__(self, *args, *kwargs):
        self.network = kwargs['network']
```

### OFP_VERSIONS
A list of supported OpenFlow versions.
```python
    OFP_VERSIONS = [ofproto_v1_0.OFP_VERSION,
                    ofproto_v1_2.OFP_VERSION]
```

### ryu.base.app_manager.RyuApp

#### __init__
#### send_request
Send a synchronous request.
The argument should be an instance of EventRequestBase.
#### send_reply
Send a reply for a synchronous request.
The argument should be an instance of EventReplyBase.
#### send_event
Send the specified event to the specified RyuApp.
#### send_event_to_observers
Send the specified event to all obervers of this RyuApp.

#### ryu.controller.handler.set_ev_cls

## ryu.controller.handler

### ryu.controller.handler.set_ev_cls
A decorator for RyuApp to define a event callback method.

#### ryu.controller.handler.HANDSHAKE_DISPATCHER
#### ryu.controller.handler.CONFIG_DISPATCHER
#### ryu.controller.handler.MAIN_DISPATCHER

## ryu.controller.ofp_event
### OpenFlow Event classes
ryu.controller.ofp_event module exports classes which describes
OpenFlow messages.  For example, EventOFPPacketIn for packet-in message.
They have at least the following attributes.
#### msg
An object which has at least the following attributes.
##### datapath
A ryu.controller.controller.Datapath instance which describes an OpenFlow
switch from which we receive this OpenFlow message.

### ryu.ofproto.ofproto_v1_0
This module exports OpenFlow 1.0 definitions.

### ryu.ofproto.ofproto_v1_0_parser
This module exports OpenFlow 1.0 wire protocol decoder and encoder.

### ryu.controller.controller.Datapath
A class to describe an OpenFlow switch.
#### set_xid
#### send_msg
#### send_packet_out
#### send_flow_mod
#### send_flow_del
#### send_delete_all_flows
#### send_barrier
#### send_nxt_set_flow_format
#### is_reserved_port
