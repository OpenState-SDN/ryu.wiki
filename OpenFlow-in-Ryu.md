# OpenFlow in Ryu

***Work in progress***

The communication processing and a handling of the foundational OpenFlow
protocol, e.g. hello, echo, is implemented in Ryu framework. A user Ryu
application can implement a handling of necessary OpenFlow event.

An event handler is called with an event object as an argument. The event
object is representation of the OpenFlow message which Ryu received from
OpenFlow switch. The object is a subclass of
`ryu.controller.ofp_event.EventOFPMsgBase` class.

```python
class EventOFPMsgBase(event.EventBase):
    def __init__(self, msg):
        super(EventOFPMsgBase, self).__init__()
        self.msg = msg
```

Each event class is created dynamically from the corresponding OpenFlow
message class. Because of that, you cannot find the code of an event class
explicitly.

The name of event class is 'Event' + corresponding message class name.
For example, the event class for `OFPPacketIn` message is `EventOFPPacketIn`.

The `msg` attribute of the event class holds the message class instance
which created it.  

Each OpenFlow message class is a subclass of
`ryu.ofproto.ofproto_parser.MsgBase` class. The MsgBase class is defined as
follows, so every OpenFlow message class have those attributes.

```python
class MsgBase(object):
    def __init__(self, datapath):
        self.datapath = datapath
        self.version = None
        self.msg_type = None
        self.msg_len = None
        self.xid = None
        self.buf = None
```

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>datapath</td>
<td>A ryu.controller.controller.Datapath instance associated with the OpenFlow switch</td>
</tr>
<tr>
<td>version</td>
<td>OpenFlow protocol version</td>
</tr>
<tr>
<td>msg_type</td>
<td>Type of OpenFlow message</td>
</tr>
<tr>
<td>msg_len</td>
<td>Length of the message</td>
</tr>
<tr>
<td>xid</td>
<td>Transaction id</td>
</tr>
<tr>
<td>buf</td>
<td>Raw data</td>
</tr>
</table>


The following example is handling EventOFPPacketIn and sending OFPPacketOut.
```python
from ryu.base import app_manager
from ryu.controller import ofp_event
from ryu.controller.handler import MAIN_DISPATCHER
from ryu.controller.handler import set_ev_cls


class MySwitch(app_manager.RyuApp):
    def __init__(self, *args, **kwargs):
        super(MySwitch, self).__init__(*args, **kwargs)

    @set_ev_cls(ofp_event.EventOFPPacketIn, MAIN_DISPATCHER)
    def packet_in_handler(self, ev):
        msg = ev.msg
        dp = msg.datapath
        ofp = dp.ofproto
        ofp_parser = dp.ofproto_parser

        actions = [ofp_parser.OFPActionOutput(ofp.OFPP_FLOOD)]
        out = ofp_parser.OFPPacketOut(
            datapath=dp, buffer_id=msg.buffer_id, in_port=msg.in_port,
            actions=actions)
        dp.send_msg(out)
```


The following page describes the detail of OpenFlow messages.

[OpenFlow messages for v1.0](OpenFlow-in-Ryu-V1.0)  
[OpenFlow messages for v1.2](OpenFlow-in-Ryu-V1.2)  
[OpenFlow messages for v1.3](OpenFlow-in-Ryu-V1.3)  

