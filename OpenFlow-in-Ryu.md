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



## Symmetric Messages

Symmetric messages are sent from both of the switch and the controller.
Ryu application can handle them as an event, and also send them to the switch.


### OFPHello

**(OF1.0, OF1.2, OF1.3)**

This message is exchanged between the switch and controller upon connection
startup.  
OFPHello message is handled by Ryu framework, so Ryu application does not need to process it typically.

This class has no special attribute.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPHello, HANDSHAKE_DISPATCHER)
    def hello_handler(self, ev):
        self.logger.debug('OFPHello received: OF version=0x%02x', msg.version)
```


### OFPEchoRequest

**(OF1.0, OF1.2, OF1.3)**

This message is sent to request an echo reply.  
OFPEchoRequest message is handled by Ryu framework, so Ryu application does not need to process it typically.

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>data</td>
<td>An arbitrary length data</td>
</tr>
</table>

Example:
```python
    @set_ev_cls(ofp_event.EventOFPEchoRequest,
                [HANDSHAKE_DISPATCHER, CONFIG_DISPATCHER, MAIN_DISPATCHER])
    def echo_request_handler(self, ev):
        msg = ev.msg
        
        self.logger.debug('OFPEchoRequest received: data=%s',
                          utils.hex_array(msg.data))
```


### OFPEchoReply

**(OF1.0, OF1.2, OF1.3)**

When an echo request is received, you must return an echo reply.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>data</td>
<td>The unmodified data of an echo request message</td>
</tr>
</table>

Example:
```python
    @set_ev_cls(ofp_event.EventOFPEchoReply,
                [HANDSHAKE_DISPATCHER, CONFIG_DISPATCHER, MAIN_DISPATCHER])
    def echo_reply_handler(self, ev):
        msg = ev.msg

        self.logger.debug('OFPEchoReply received: data=%s',
                          utils.hex_array(msg.data))
```


### OFPExperimenter

**(OF1.2, OF1.3)**

This is an experimenter extension message.

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>experimenter</td>
<td>Experimenter ID</td>
</tr>
<tr>
<td>exp_type</td>
<td>Experimenter defined</td>
</tr>
</table>


### OFPErrorMsg

**(OF1.0, OF1.2, OF1.3)**

The switch notifies controller of problems by this message.

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>type</td>
<td>High level type of error</td>
</tr>
<tr>
<td>code</td>
<td>Details depending on the type</td>
</tr>
<tr>
<td>data</td>
<td>Variable length data depending on the type and code</td>
</tr>
</table>


Types and codes are defined in `ryu.ofproto.ofproto_v1_0`, `ryu.ofproto.ofproto_v1_2`, `ryu.ofproto.ofproto_v1_3`. 

<table>
<tr>
<th>Type</th><th>Code</th>
</tr>

<tr>
<td>OFPET_HELLO_FAILED</td>
<td>
OFPHFC_INCOMPATIBLE <br>
OFPHFC_EPERM
</td>
</tr>

<tr>
<td rowspan=3>OFPET_BAD_REQUEST</td>
<td>
(OF1.0) <br>
OFPBRC_BAD_VERSION <br>
OFPBRC_BAD_TYPE <br>
OFPBRC_BAD_STAT <br>
OFPBRC_BAD_VENDOR <br>
OFPBRC_BAD_SUBTYPE <br>
OFPBRC_EPERM <br>
OFPBRC_BAD_LEN <br>
OFPBRC_BUFFER_EMPTY <br>
OFPBRC_BUFFER_UNKNOWN <br>
</td>
</tr>
<tr>
<td>
(OF1.2) <br>
OFPBRC_BAD_VERSION <br>
OFPBRC_BAD_TYPE <br>
OFPBRC_BAD_STAT <br>
OFPBRC_BAD_EXPERIMENTER <br>
OFPBRC_BAD_EXT_TYPE <br>
OFPBRC_EPERM <br>
OFPBRC_BAD_LEN <br>
OFPBRC_BUFFER_EMPTY <br>
OFPBRC_BUFFER_UNKNOWN <br>
OFPBRC_BAD_TABLE_ID <br>
OFPBRC_IS_SLAVE <br>
OFPBRC_BAD_PORT <br>
OFPBRC_BAD_PACKET
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
OFPBRC_BAD_VERSION <br>
OFPBRC_BAD_TYPE <br>
OFPBRC_BAD_MULTIPART <br>
OFPBRC_BAD_EXPERIMENTER <br>
OFPBRC_BAD_EXT_TYPE <br>
OFPBRC_EPERM <br>
OFPBRC_BAD_LEN <br>
OFPBRC_BUFFER_EMPTY <br>
OFPBRC_BUFFER_UNKNOWN <br>
OFPBRC_BAD_TABLE_ID <br>
OFPBRC_IS_SLAVE <br>
OFPBRC_BAD_PORT <br>
OFPBRC_BAD_PACKET <br>
OFPBRC_MULTIPART_BUFFER_OVERFLOW
</td>
</tr>

<tr>
<td rowspan=2>OFPET_BAD_ACTION</td>
<td>
(OF1.0) <br>
OFPBAC_BAD_TYPE <br>
OFPBAC_BAD_LEN <br>
OFPBAC_BAD_VENDOR <br>
OFPBAC_BAD_VENDOR_TYPE <br>
OFPBAC_BAD_OUT_PORT <br>
OFPBAC_BAD_ARGUMENT <br>
OFPBAC_EPERM <br>
OFPBAC_TOO_MANY <br>
OFPBAC_BAD_QUEUE <br>
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPBAC_BAD_TYPE <br>
OFPBAC_BAD_LEN <br>
OFPBAC_BAD_EXPERIMENTER <br>
OFPBAC_BAD_EXP_TYPE <br>
OFPBAC_BAD_OUT_PORT <br>
OFPBAC_BAD_ARGUMENT <br>
OFPBAC_EPERM <br>
OFPBAC_TOO_MANY <br>
OFPBAC_BAD_QUEUE <br>
OFPBAC_BAD_OUT_GROUP <br>
OFPBAC_MATCH_INCONSISTENT <br>
OFPBAC_UNSUPPORTED_ORDER <br>
OFPBAC_BAD_TAG <br>
OFPBAC_BAD_SET_TYPE <br>
OFPBAC_BAD_SET_LEN <br>
OFPBAC_BAD_SET_ARGUMENT
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_BAD_INSTRUCTION</td>
<td>
OFPBIC_UNKNOWN_INST <br>
OFPBIC_UNSUP_INST <br>
OFPBIC_BAD_TABLE_ID <br>
OFPBIC_UNSUP_METADATA <br>
OFPBIC_UNSUP_METADATA_MASK <br>
OFPBIC_BAD_EXPERIMENTER <br>
OFPBIC_BAD_EXP_TYPE <br>
OFPBIC_BAD_LEN <br>
OFPBIC_EPERM
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_BAD_MATCH</td>
<td>
OFPBMC_BAD_TYPE <br>
OFPBMC_BAD_LEN <br>
OFPBMC_BAD_TAG <br>
OFPBMC_BAD_DL_ADDR_MASK <br>
OFPBMC_BAD_NW_ADDR_MASK <br>
OFPBMC_BAD_WILDCARDS <br>
OFPBMC_BAD_FIELD <br>
OFPBMC_BAD_VALUE <br>
OFPBMC_BAD_MASK <br>
OFPBMC_BAD_PREREQ <br>
OFPBMC_DUP_FIELD <br>
OFPBMC_EPERM
</td>
</tr>

<tr>
<td rowspan=2>OFPET_FLOW_MOD_FAILED</td>
<td>
(OF1.0) <br>
OFPFMFC_ALL_TABLES_FULL <br>
OFPFMFC_OVERLAP <br>
OFPFMFC_EPERM <br>
OFPFMFC_BAD_EMERG_TIMEOUT <br>
OFPFMFC_BAD_COMMAND <br>
OFPFMFC_UNSUPPORTED
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPFMFC_UNKNOWN <br>
OFPFMFC_TABLE_FULL <br>
OFPFMFC_BAD_TABLE_ID <br>
OFPFMFC_OVERLAP <br>
OFPFMFC_EPERM <br>
OFPFMFC_BAD_TIMEOUT <br>
OFPFMFC_BAD_COMMAND <br>
OFPFMFC_BAD_FLAGS
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_GROUP_MOD_FAILED</td>
<td>
OFPGMFC_GROUP_EXISTS <br>
OFPGMFC_INVALID_GROUP <br>
OFPGMFC_WEIGHT_UNSUPPORTED <br>
OFPGMFC_OUT_OF_GROUPS <br>
OFPGMFC_OUT_OF_BUCKETS <br>
OFPGMFC_CHAINING_UNSUPPORTED <br>
OFPGMFC_WATCH_UNSUPPORTED <br>
OFPGMFC_LOOP <br>
OFPGMFC_UNKNOWN_GROUP <br>
OFPGMFC_CHAINED_GROUP <br>
OFPGMFC_BAD_TYPE <br>
OFPGMFC_BAD_COMMAND <br>
OFPGMFC_BAD_BUCKET <br>
OFPGMFC_BAD_WATCH <br>
OFPGMFC_EPERM
</td>
</tr>

<tr>
<td rowspan=2>OFPET_PORT_MOD_FAILED</td>
<td>
(OF1.0) <br>
OFPPMFC_BAD_PORT <br>
OFPPMFC_BAD_HW_ADDR <br>
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPPMFC_BAD_PORT <br>
OFPPMFC_BAD_HW_ADDR <br>
OFPPMFC_BAD_CONFIG <br>
OFPPMFC_BAD_ADVERTISE <br>
OFPPMFC_EPERM
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_TABLE_MOD_FAILED</td>
<td>
OFPTMFC_BAD_TABLE <br>
OFPTMFC_BAD_CONFIG <br>
OFPTMFC_EPERM
</td>
</tr>

<tr>
<td>OFPET_QUEUE_OP_FAILED</td>
<td>
OFPQOFC_BAD_PORT <br>
OFPQOFC_BAD_QUEUE <br>
OFPQOFC_EPERM
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_SWITCH_CONFIG_FAILED</td>
<td>
OFPSCFC_BAD_FLAGS <br>
OFPSCFC_BAD_LEN <br>
OFPQCFC_EPERM
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_ROLE_REQUEST_FAILED</td>
<td>
OFPRRFC_STALE <br>
OFPRRFC_UNSUP <br>
OFPRRFC_BAD_ROLE
</td>
</tr>

<tr>
<td>(OF1.3) <br> OFPET_METER_MOD_FAILED</td>
<td>
OFPMMFC_UNKNOWN <br>
OFPMMFC_METER_EXISTS <br>
OFPMMFC_INVALID_METER <br>
OFPMMFC_UNKNOWN_METER <br>
OFPMMFC_BAD_COMMAND <br>
OFPMMFC_BAD_FLAGS <br>
OFPMMFC_BAD_RATE <br>
OFPMMFC_BAD_BURST <br>
OFPMMFC_BAD_BAND <br>
OFPMMFC_BAD_BAND_VALUE <br>
OFPMMFC_OUT_OF_METERS <br>
OFPMMFC_OUT_OF_BANDS
</td>
</tr>

<tr>
<td>(OF1.3) <br> OFPET_TABLE_FEATURES_FAILED</td>
<td>
OFPTFFC_BAD_TABLE <br>
OFPTFFC_BAD_METADATA <br>
OFPTFFC_BAD_TYPE <br>
OFPTFFC_BAD_LEN <br>
OFPTFFC_BAD_ARGUMENT <br>
OFPTFFC_EPERM
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> OFPET_EXPERIMENTER</td>
<td>N/A</td>
</tr>
</table>

For more details, see section of 5.4.4 (OF1.0), A.4.4 (OF1.2, OF1.3) of the OpenFlow spec.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPErrorMsg,
                [HANDSHAKE_DISPATCHER, CONFIG_DISPATCHER, MAIN_DISPATCHER])
    def error_msg_handler(self, ev):
        msg = ev.msg
        
        self.logger.debug('OFPErrorMsg received: type=0x%02x code=0x%02x '
                          'message=%s',
                          msg.type, msg.code, utils.hex_array(msg.data))
```


## Asymmetric Messages

These messages are sent from the switch, and Ryu application can handle
these as an event.


### OFPSwitchFeatures

**(OF1.0, OF1.2, OF1.3)**

A features reply that specifies the capabilities supported by the switch.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td>datapath_id</td>
<td>Datapath unique ID (64bit integer)</td>
</tr>

<tr>
<td>n_buffers</td>
<td>Max packets buffered at once</td>
</tr>

<tr>
<td>n_tables</td>
<td>Number of tables supported by datapath</td>
</tr>

<tr>
<td rowspan=3>capabilities</td>
<td>Bitmap of supported features</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPC_FLOW_STATS <br>
OFPC_TABLE_STATS <br>
OFPC_PORT_STATS <br>
OFPC_STP <br>
OFPC_RESERVED <br>
OFPC_IP_REASM <br>
OFPC_QUEUE_STATS <br>
OFPC_ARP_MATCH_IP
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPC_FLOW_STATS <br>
OFPC_TABLE_STATS <br>
OFPC_PORT_STATS <br>
OFPC_GROUP_STATS <br>
OFPC_IP_REASM <br>
OFPC_QUEUE_STATS <br>
OFPC_PORT_BLOCKED
</td>
</tr>

<tr>
<td rowspan=2>(OF1.0) <br> actions</td>
<td>
Bitmap of supported actions uses the following values as the number of bits
to shift left
</td>
</tr>
<tr>
<td>
OFPAT_OUTPUT <br>
OFPAT_SET_VLAN_VID <br>
OFPAT_SET_VLAN_PCP <br>
OFPAT_STRIP_VLAN <br>
OFPAT_SET_DL_SRC <br>
OFPAT_SET_DL_DST <br>
OFPAT_SET_NW_SRC <br>
OFPAT_SET_NW_DST <br>
OFPAT_SET_NW_TOS <br>
OFPAT_SET_TP_SRC <br>
OFPAT_SET_TP_DST <br>
OFPAT_ENQUEUE
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> reserved</td>
<td>N/A</td>

<tr>
<td>(OF1.0, OF1.2) <br> ports</td>
<td>An array of <code>OFPPhyPort</code>(OF1.0), <code>OFPPort</code>(OF1.2) to describe all the physical ports</td>
</tr>
</table>

For more details, see section of 5.3.1 (OF1.0), A.3.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPSwitchFeatures, CONFIG_DISPATCHER)
    def switch_features_handler(self, ev):
        msg = ev.msg

        ports = []
        for _port_no, port in msg.ports.items():
            ports.append('no=%s name=%s' % (port.port_no,
                                            port.name.rstrip("\\0")))

        self.logger.debug('OFPSwitchFeatures received: '
                          'datapath_id = %016x n_buffers = %d '
                          'n_tables = %d capabilities = %08x '
                          'actions = %08x ports = %s',
                          msg.datapath_id, msg.n_buffers, msg.n_tables,
                          msg.capabilities, msg.actions, ports)
```


### OFPPortStatus

**(OF1.0, OF1.2, OF1.3)**

The switch notifies controller of change of physical ports.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td rowspan=2>reason</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPPR_ADD <br>
OFPPR_DELETE <br>
OFPPR_MODIFY
</td>
</tr>

<tr>
<td>desc</td>
<td>An instance of <code>OFPPhyPort</code> (OF1.0), <code>OFPPort</code> (OF1.2, OF1.3)</td>
</tr>
</table>

Example:
```python
    @set_ev_cls(ofp_event.EventOFPPortStatus, MAIN_DISPATCHER)
    def port_status_handler(self, ev):
        msg = ev.msg
        dp = msg.datapath
        ofp = dp.ofproto

        if msg.reason == ofp.OFPPR_ADD:
            self.logger.debug('OFPPortStatus received: port add: %s',
                              msg.desc)
        elif msg.reason == ofp.OFPPR_DELETE:
            self.logger.debug('OFPPortStatus received: port delete: %s',
                              msg.desc)
        elif msg.reason == ofp.OFPPR_MODIFY:
            self.logger.debug('OFPPortStatus received: port modify: %s',
                              msg.desc)
        else:
            self.logger.debug('OFPPortStatus received: unknown reason: %s',
                              msg.desc)
```


### OFPPacketIn

**(OF1.0, OF1.2, OF1.3)**

The switch sends the packet that received to the controller by this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td>buffer_id</td>
<td>ID assigned by datapath</td>
</tr>

<tr>
<td>total_len</td>
<td>Full length of frame</td>
</tr>

<tr>
<td>(OF1.0) <br> in_port</td>
<td>Port on which frame was received</td>
</tr>

<tr>
<td rowspan=3>reason</td>
<td>Reason packet is being sent</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPR_NO_MATCH <br>
OFPR_ACTION
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPR_NO_MATCH <br>
OFPR_ACTION <br>
OFPR_INVALID_TTL
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> table_id</td>
<td>ID of the table that was looked up</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

<tr>
<td>data</td>
<td>Ethernet frame</td>
</tr>
</table>

For more details, see section of 5.4.1 (OF1.0), A.4.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPPacketIn, MAIN_DISPATCHER)
    def packet_in_handler(self, ev):
        msg = ev.msg
        dp = msg.datapath
        ofp = dp.ofproto

        if msg.reason == ofp.OFPR_NO_MATCH:
            reason = 'NO MATCH'
        elif msg.reason == ofp.OFPR_ACTION:
            reason = 'ACTION'
        else:
            reason = 'unknown'

        self.logger.debug('OFPPacketIn received: '
                          'buffer_id=%x len=%d in_port=%d reason=%s data=%s',
                          msg.buffer_id, msg.total_len, msg.in_port, reason,
                          utils.hex_array(msg.data))
```


### OFPGetConfigReply

**(OF1.0, OF1.2, OF1.3)**

The switch responds to OFPGetConfigRequest with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td rowspan=4>flags</td>
<td>One of the following configuration flags</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_NX_MATCH <br>
OFPC_FRAG_MASK
</td>
</tr>
<tr>
<td>
(OF1.2) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_MASK <br>
OFPC_INVALID_TTL_TO_CONTROLLER
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_MASK
</td>
</tr>

<tr>
<td>miss_send_len</td>
<td>Max bytes of new flow that datapath should send to the controller</td>
</tr>
</table>

For more details, see section of 5.3.2 (OF1.0), A.3.2 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPGetConfigReply, MAIN_DISPATCHER)
    def get_config_reply_handler(self, ev):
        msg = ev.msg
        dp = msg.datapath
        ofp = dp.ofproto

        if msg.flags == ofp.OFPC_FRAG_NORMAL:
            flags = 'NORMAL'
        elif msg.flags == ofp.OFPC_FRAG_DROP:
            flags = 'DROP'
        elif msg.flags == ofp.OFPC_FRAG_REASM:
            flags = 'REASM'
        elif msg.flags == ofp.OFPC_FRAG_NX_MATCH:
            flags = 'NX MATCH'
        elif msg.flags == ofp.OFPC_FRAG_MASK:
            flags = 'MASK'
        else:
            flags = 'unknown'
        self.logger.debug('OFPGetConfigReply received: '
                          'flags=%s miss_send_len=%d',
                          flags, msg.miss_send_len)
```


### OFPBarrierReply

**(OF1.0, OF1.2, OF1.3)**

The switch responds to OFPBarrierRequest with this message with the xid of
the request, when a processing of all previously received messages was
finished.

This class has no special attribute.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPBarrierReply, MAIN_DISPATCHER)
    def barrier_reply_handler(self, ev):
        self.logger.debug('OFPBarrierReply received')
```


### OFPRoleReply

**(OF1.2, OF1.3)**

The switch responds to OFPRoleRequest with this message.

This class has no special attribute.


### OFPGetAsyncReply

**(OF1.3)**

The switch responds to OFPGetAsyncRequest with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td rowspan=2>packet_in_mask</td>
<td>Bitmasks of following values</td>
</tr>
<tr>
<td>
OFPR_NO_MATCH <br>
OFPR_ACTION <br>
OFPR_INVALID_TTL
</td>
</tr>

<tr>
<td rowspan=2>port_status_mask</td>
<td>Bitmasks of following values</td>
</tr>
<tr>
<td>
OFPPR_ADD <br>
OFPPR_DELETE <br>
OFPPR_MODIFY
</td>
</tr>

<tr>
<td rowspan=2>flow_removed_mask</td>
<td>Bitmasks of following values</td>
</tr>
<tr>
<td>
OFPRR_IDLE_TIMEOUT <br>
OFPRR_HARD_TIMEOUT <br>
OFPRR_DELETE <br>
OFPRR_GROUP_DELETE
</td>
</tr>
</table>

For more details, see section of A.3.10 of the OpenFlow spec.


### OFPFlowRemoved

**(OF1.0, OF1.2, OF1.3)**

When flows time out, the switch notifies controller with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td>cookie</td>
<td>Opaque controller-issued identifier</td>
</tr>

<tr>
<td>priority</td>
<td>Priority level of flow entry</td>
</tr>

<tr>
<td rowspan=3>reason</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPRR_IDLE_TIMEOUT <br>
OFPRR_HARD_TIMEOUT <br>
OFPRR_DELETE
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPRR_IDLE_TIMEOUT <br>
OFPRR_HARD_TIMEOUT <br>
OFPRR_DELETE <br>
OFPRR_GROUP_DELETE <br>
</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> table_id</td>
<td>ID of the table</td>
</tr>

<tr>
<td>duration_sec</td>
<td>Time flow was alive in seconds</td>
</tr>

<tr>
<td>duration_nsec</td>
<td>Time flow was alive in nanoseconds beyond duration_sec</td>
</tr>

<tr>
<td>idle_timeout</td>
<td>Idle timeout from original flow mod</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> hard_timeout</td>
<td>Hard timeout from original flow mod</td>
</tr>

<tr>
<td>packet_count</td>
<td>Number of packets that was associated with the flow</td>
</tr>

<tr>
<td>byte_count</td>
<td>Number of bytes that was associated with the flow</td>
</tr>

<tr>
<td>match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

</table>

For more details, see section of 5.4.2 (OF1.0), A.4.2 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPFlowRemoved, MAIN_DISPATCHER)
    def flow_removed_handler(self, ev):
        msg = ev.msg
        dp = msg.datapath
        ofp = dp.ofproto

        if msg.reason == ofp.OFPRR_IDLE_TIMEOUT:
            reason = 'IDLE TIMEOUT'
        elif msg.reason == ofp.OFPRR_HARD_TIMEOUT:
            reason = 'HARD TIMEOUT'
        elif msg.reason == ofp.OFPRR_DELETE:
            reason = 'DELETE'
        else:
            reason = 'unknown'
        self.logger.debug('OFPFlowRemoved received: '
                          'match=%s cookie=%d priority=%d reason=%s '
                          'duration_sec=%d duration_nsec=%d '
                          'idle_timeout=%d packet_count=%d byte_count=%d',
                          msg.match, msg.cookie, msg.priority, reason,
                          msg.duration_sec, msg.duration_nsec,
                          msg.idle_timeout, msg.packet_count, msg.byte_count)
```


### OFPQueueGetConfigReply

**(OF1.0, OF1.2, OF1.3)**

The switch responds to OFPQueueGetConfigRequest with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>port</td>
<td>Port which was queried</td>
</tr>
<tr>
<td>queues</td>
<td>An array of <code>OFPPacketQueue</code></td>
</tr>
</table>

For more details, see section of 5.3.4 (OF1.0), A.3.4 (OF1.2, OF1.3) of the OpenFlow spec.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPQueueGetConfigReply, MAIN_DISPATCHER)
    def queue_get_config_reply_handler(self, ev):
        msg = ev.msg

        self.logger.debug('OFPQueueGetConfigReply received: port=%s queues=%s',
                          msg.port, msg.queues)
```


### OFPDescStatsReply

**(OF1.0, OF1.2, OF1.3)**

Description of the OpenFlow switch.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPDescStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPDescStatsReply, MAIN_DISPATCHER)
    def desc_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body

        self.logger.debug('OFPDescStatsReply received: '
                          'mfr_desc=%s hw_desc=%s sw_desc=%s '
                          'serial_num=%s dp_desc=%s',
                          body.mfr_desc, body.hw_desc, body.sw_desc,
                          body.serial_num, body.dp_desc)
```


### OFPFlowStatsReply

**(OF1.0, OF1.2, OF1.3)**

Individual flow statistics.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPFlowStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.2 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPFlowStatsReply, MAIN_DISPATCHER)
    def flow_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body

        stats = []
        for stat in body:
            stats.append('length=%d table_id=%d match=%s '
                         'duration_sec=%d duration_nsec=%d '
                         'priority=%d idle_timeout=%d hard_timeout=%d '
                         'cookie=%d packet_count=%d byte_count=%d '
                         'actions=%s' % (stat.length, stat.table_id,
                                         stat.match, stat.duration_sec,
                                         stat.duration_nsec, stat.priority,
                                         stat.idle_timeout, stat.hard_timeout,
                                         stat.cookie, stat.packet_count,
                                         stat.byte_count, stat.actions))
        self.logger.debug('OFPFlowStatsReply received: body=%s', stats)
```


### OFPAggregateStatsReply

**(OF1.0, OF1.2, OF1.3)**

Aggregate flow statistics.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPAggregateStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.3 (OF1.2, OF1.3) of the OpenFlow spec.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPAggregateStatsReply, MAIN_DISPATCHER)
    def aggregate_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body
        
        stats = []
        for stat in body:
            stats.append('packet_count=%d byte_count=%d flow_count=%d' %
                         (stat.packet_count, stat.byte_count, stat.flow_count))
        self.logger.debug('OFPAggregateStatsReply received: body=%s', stats)
```


### OFPTableStatsReply

**(OF1.0, OF1.2, OF1.3)**

Flow table statistics.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPTableStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.4 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    @set_ev_cls(ofp_event.EventOFPTableStatsReply, MAIN_DISPATCHER)
    def table_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body

        stats = []
        for stat in body:
            stats.append('table_id=%d name=%s wildcards=0x%08x max_entries=%d '
                         'active_count=%d lookup_count=%d matched_count=%d' %
                         (stat.table_id, stat.name.rstrip("\\0"),
                          stat.wildcards, stat.max_entries, stat.active_count,
                          stat.lookup_count, stat.matched_count))
        self.logger.debug('OFPTableStatsReply received: body=%s', stats)
```


### OFPPortStatsReply

**(OF1.0, OF1.2, OF1.3)**

Physical port statistics.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPPortStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.5 (OF1.2), A.3.5.6 (OF1.3) of the OpenFlow spec.

Example (OF1.0, OF1.2):
```python
    @set_ev_cls(ofp_event.EventOFPPortStatsReply, MAIN_DISPATCHER)
    def port_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body

        stats = []
        for stat in body:
            stats.append('port_no=%d rx_packets=%d tx_packets=%d '
                         'rx_bytes=%d tx_bytes=%d rx_dropped=%d tx_dropped=%d '
                         'rx_errors=%d tx_errors=%d '
                         'rx_frame_err=%d rx_over_err=%d rx_crc_err=%d '
                         'collisions=%d' % (stat.port_no, stat.rx_packets,
                                            stat.tx_packets, stat.rx_bytes,
                                            stat.tx_bytes, stat.rx_dropped,
                                            stat.tx_dropped, stat.rx_errors,
                                            stat.tx_errors, stat.rx_frame_err,
                                            stat.rx_over_err, stat.rx_crc_err,
                                            stat.collisions))
        self.logger.debug('OFPPortStatsReply received: body=%s', stats)
```


### OFPQueueStatsReply

**(OF1.0, OF1.2, OF1.3)**

Queue statistics for a port.  

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPQueueStats</code></td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.6 (OF1.2), A.3.5.8 (OF1.3) of the OpenFlow spec.

Example (OF1.0, OF1.2):
```python
    @set_ev_cls(ofp_event.EventOFPQueueStatsReply, MAIN_DISPATCHER)
    def queue_stats_reply_handler(self, ev):
        msg = ev.msg
        body = msg.body

        stats = []
        for stat in body:
            stats.append('port_no=%d queue_id=%d '
                         'tx_bytes=%d tx_packets=%d tx_errors=%d' %
                         (stat.port_no, stat.queue_id, stat.tx_packets,
                          stat.tx_bytes, stat.tx_packets, stat.tx_errors))
        self.logger.debug('OFPQueueStatsReply received: body=%s', stats)
```


### OFPGroupStatsReply

**(OF1.2, OF1.3)**

Group counter statistics.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.7 (OF1.2), A.3.5.9 (OF1.3) of the OpenFlow spec.


### OFPGroupDescStatsReply

**(OF1.2, OF1.3)**

Group counter statistics.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupDescStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.8 (OF1.2), A.3.5.10 (OF1.3) of the OpenFlow spec.


### OFPGroupFeaturesStatsReply

**(OF1.2, OF1.3)**

Group features.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupFeaturesStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.9 (OF1.2), A.3.5.11 (OF1.3) of the OpenFlow spec.


### OFPMeterStatsReply

**(OF1.3)**

Meter statistics.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPMeterStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.12 of the OpenFlow spec.


### OFPMeterConfigStatsReply

**(OF1.3)**

Meter configuration.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPMeterConfigStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.13 of the OpenFlow spec.


### OFPMeterFeaturesStatsReply

**(OF1.3)**

Meter features.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPMeterFeaturesStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.14 of the OpenFlow spec.


### OFPTableFeaturesStatsReply

**(OF1.3)**

Table features.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPTableFeaturesStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.5 of the OpenFlow spec.


### OFPPortDescStatsReply

**(OF1.3)**

Port description.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPPortDescStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.7 of the OpenFlow spec.



## Controller-to-Switch Messages

Ryu application can send these messages to the switch.


### OFPFeaturesRequest

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to the switch upon session establishment.  
OFPFeatureRequest message is handled by Ryu framework, so Ryu application does not need to process it typically.

```python
class OFPFeaturesRequest(MsgBase):
    def __init__(self, datapath):
        super(OFPFeaturesRequest, self).__init__(datapath)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>
</table>

Example:
```python
    def send_features_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPFeaturesRequest(datapath)
        datapath.send_msg(req)
```


### OFPGetConfigRequest

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to query configuration parameters in
the switch.

```python
class OFPGetConfigRequest(MsgBase):
    def __init__(self, datapath):
        super(OFPGetConfigRequest, self).__init__(datapath)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>
</table>

Example:
```python
    def send_get_config_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPGetConfigRequest(datapath)
        datapath.send_msg(req)
```


### OFPSetConfig

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to set configuration parameters in
the switch.

```python
class OFPSetConfig(MsgBase):
    def __init__(self, datapath, flags=None, miss_send_len=None):
        super(OFPSetConfig, self).__init__(datapath)
        self.flags = flags
        self.miss_send_len = miss_send_len
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=4>flags</td>
<td>One of the following configuration flags</td>
</tr>

<tr>
<td>
(OF1.0) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_NX_MATCH <br>
OFPC_FRAG_MASK
</td>
</tr>
<tr>
<td>
(OF1.2) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_MASK <br>
OFPC_INVALID_TTL_TO_CONTROLLER
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
OFPC_FRAG_NORMAL <br>
OFPC_FRAG_DROP <br>
OFPC_FRAG_REASM <br>
OFPC_FRAG_MASK
</td>
</tr>

<tr>
<td>miss_send_len</td>
<td>Max bytes of new flow that datapath should send to the controller</td>
</tr>
</table>

For more details, see section of 5.3.2 (OF1.0), A.3.2 (OF1.2, OF1.3) of the OpenFlow spec.

Example:
```python
    def send_set_config(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPSetConfig(datapath, ofp.OFPC_FRAG_NORMAL, 256)
        datapath.send_msg(req)
```


### OFPTableMod

**(OF1.2, OF1.3)**

The controller sends this message to configure table state in the switch.

```python
class OFPTableMod(MsgBase):
    def __init__(self, datapath, table_id, config):
        super(OFPTableMod, self).__init__(datapath)
        self.table_id = table_id
        self.config = config
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>table_id</td>
<td>ID of the table, <code>OFPTT_ALL</code> indicates all tables</td>
</tr>

<tr>
<td rowspan=3>config</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
(OF1.2) <br>
OFPTC_TABLE_MISS_CONTROLLER <br>
OFPTC_TABLE_MISS_CONTINUE <br>
OFPTC_TABLE_MISS_DROP <br>
OFPTC_TABLE_MISS_MASK
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
OFPTC_DEPRECATED_MASK = 3
</td>
</tr>
</table>

For more details, see section of A.3.3 (OF1.2, OF1.3) of the OpenFlow spec.


### OFPPacketOut

**(OF1.0, OF1.2, OF1.3)**

The controller uses this message to send a packet out through the switch.

```python
class OFPPacketOut(MsgBase):
    def __init__(self, datapath, buffer_id=None, in_port=None, actions=None,
                 data=None):
        super(OFPPacketOut, self).__init__(datapath)
        self.buffer_id = buffer_id
        self.in_port = in_port
        self.actions_len = None
        self.actions = actions
        self.data = data
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>buffer_id</td>
<td>ID assigned by datapath (0xffffffff if none)</td>
</tr>

<tr>
<td rowspan=2>in_port</td>
<td>
(OF1.0) <br>
Packet's input port or <code>OFPP_NONE</code>
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3)
Packet's input port or <code>OFPP_CONTROLLER</code>
</td>
</tr>

<tr>
<td>actions</td>
<td>An array of OpenFlow action class which is a subclass of <code>OFPAction</code></td>
</tr>

<tr>
<td>data</td>
<td>Packet data</td>
</tr>
</table>

Example:
```python
    def send_packet_out(self, datapath, buffer_id, in_port):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        actions = [ofp_parser.OFPActionOutput(ofp.OFPP_FLOOD)]
        req = ofp_parser.OFPPacketOut(datapath=datapath, buffer_id=buffer_id,
                                      in_port=in_port, actions=actions)
        datapath.send_msg(req)
```


### OFPFlowMod

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to modify the flow table.

(OF1.0)
```python
class OFPFlowMod(MsgBase):
    def __init__(self, datapath, match, cookie, command,
                 idle_timeout=0, hard_timeout=0,
                 priority=ofproto_v1_0.OFP_DEFAULT_PRIORITY,
                 buffer_id=0xffffffff, out_port=ofproto_v1_0.OFPP_NONE,
                 flags=0, actions=None):
        if actions is None:
            actions = []
        super(OFPFlowMod, self).__init__(datapath)
        self.match = match
        self.cookie = cookie
        self.command = command
        self.idle_timeout = idle_timeout
        self.hard_timeout = hard_timeout
        self.priority = priority
        self.buffer_id = buffer_id
        self.out_port = out_port
        self.flags = flags
        self.actions = actions
```

(OF1.2, OF1.3)
```python
class OFPFlowMod(MsgBase):
    def __init__(self, datapath, cookie, cookie_mask, table_id, command,
                 idle_timeout, hard_timeout, priority, buffer_id, out_port,
                 out_group, flags, match, instructions):
        super(OFPFlowMod, self).__init__(datapath)
        self.cookie = cookie
        self.cookie_mask = cookie_mask
        self.table_id = table_id
        self.command = command
        self.idle_timeout = idle_timeout
        self.hard_timeout = hard_timeout
        self.priority = priority
        self.buffer_id = buffer_id
        self.out_port = out_port
        self.out_group = out_group
        self.flags = flags
        self.match = match
        self.instructions = instructions
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

<tr>
<td>cookie</td>
<td>Opaque controller-issued identifier</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match when the command is OFPFC_MODIFY* or OFPFC_DELETE*</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> table_id</td>
<td>ID of the table to put the flow in</td>
</tr>

<tr>
<td rowspan=2>command</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPFC_ADD <br>
OFPFC_MODIFY <br>
OFPFC_MODIFY_STRICT <br>
OFPFC_DELETE <br>
OFPFC_DELETE_STRICT
</td>
</tr>

<tr>
<td>idle_timeout</td>
<td>Idle time before discarding (seconds)</td>
</tr>

<tr>
<td>hard_timeout</td>
<td>Max time before discarding (seconds)</td>
</tr>

<tr>
<td>priority</td>
<td>Priority level of flow entry</td>
</tr>

<tr>
<td>buffer_id</td>
<td>Buffered packet to apply to (or 0xffffffff)</td>
</tr>

<tr>
<td>out_port</td>
<td>For OFPFC_DELETE* commands, require matching entries to include this
as an output port</td>
</tr>

<tr>
<td>out_group</td>
<td>For OFPFC_DELETE* commands, require matching entries to include this
as an output group</td>
</tr>

<tr>
<td rowspan=4>flags</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPFF_SEND_FLOW_REM <br>
OFPFF_CHECK_OVERLAP <br>
OFPFF_EMERG
</td>
</tr>
<tr>
<td>
(OF1.2) <br>
OFPFF_SEND_FLOW_REM <br>
OFPFF_CHECK_OVERLAP <br>
OFPFF_RESET_COUNTS
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
OFPFF_SEND_FLOW_REM <br>
OFPFF_CHECK_OVERLAP <br>
OFPFF_RESET_COUNTS <br>
OFPFF_NO_PKT_COUNTS <br>
OFPFF_NO_BYT_COUNTS
</td>
</tr>

<tr>
<td>(OF1.0) <br> actions</td>
<td>An array of OpenFlow action class which is a subclass of
<code>OFPAction</code></td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> instructions</td>
<td>An array of <code>OFPInstruction*</code></td>
</tr>

</table>

For more details, see section of 5.3.3 (OF1.0), A.3.4.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_flow_mod(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        match = ofp_parser.OFPMatch(
            ofp.OFPFW_ALL, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
        actions = [ofp_parser.OFPActionOutput(ofp.OFPP_NORMAL)]
        req = ofp_parser.OFPFlowMod(datapath=datapath, match=match, cookie=0,
                                    command=ofp.OFPFC_ADD,
                                    flags=ofp.OFPFF_SEND_FLOW_REM,
                                    actions=actions)
        datapath.send_msg(req)
```


### OFPGroupMod

**(OF1.2, OF1.3)**

The controller sends this message to modify the group table.

```python
class OFPGroupMod(MsgBase):
    def __init__(self, datapath, command, type_, group_id, buckets):
        super(OFPGroupMod, self).__init__(datapath)
        self.command = command
        self.type = type_
        self.group_id = group_id
        self.buckets = buckets
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>command</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPFC_ADD <br>
OFPFC_MODIFY <br>
OFPFC_DELETE
</td>
</tr>

<tr>
<td rowspan=2>type_</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPGT_ALL <br>
OFPGT_SELECT <br>
OFPGT_INDIRECT <br>
OFPGT_FF
</td>
</tr>

<tr>
<td>group_id</td>
<td>Group identifier</td>
</tr>

<tr>
<td>buckets</td>
<td>An array of <code>OFPBucket</code></td>
</tr>
</table>

For more details, see section of A.3.4.2 (OF1.2, OF1.3) of the OpenFlow spec.


### OFPPortMod

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to modify the behavior of the physical port.

```python
class OFPPortMod(MsgBase):
    def __init__(self, datapath, port_no, hw_addr, config, mask, advertise):
        super(OFPPortMod, self).__init__(datapath)
        self.port_no = port_no
        self.hw_addr = hw_addr
        self.config = config
        self.mask = mask
        self.advertise = advertise
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>port_no</td>
<td>Port number to modify</td>
</tr>

<tr>
<td>hw_addr</td>
<td>The hardware address that must be the same as hw_addr of
<code>OFPPhyPort</code> of <code>OFPSwitchFeatures</code></td>
</tr>

<tr>
<td rowspan=3>config</td>
<td>Bitmap of configuration flags</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPPC_PORT_DOWN <br>
OFPPC_NO_STP <br>
OFPPC_NO_RECV <br>
OFPPC_NO_RECV_STP <br>
OFPPC_NO_FLOOD <br>
OFPPC_NO_FWD <br>
OFPPC_NO_PACKET_IN
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPPC_PORT_DOWN <br>
OFPPC_NO_RECV <br>
OFPPC_NO_FWD <br>
OFPPC_NO_PACKET_IN
</td>
</tr>

<tr>
<td>mask</td>
<td>
Bitmap of configuration flags above to be changed
</td>
</tr>

<tr>
<td rowspan=3>advertise</td>
<td>Bitmap of the following flags</td>
</tr>
<tr>
<td>
(OF1.0) <br>
OFPPF_10MB_HD <br>
OFPPF_10MB_FD <br>
OFPPF_100MB_HD <br>
OFPPF_100MB_FD <br>
OFPPF_1GB_HD <br>
OFPPF_1GB_FD <br>
OFPPF_10GB_FD <br>
OFPPF_COPPER <br>
OFPPF_FIBER <br>
OFPPF_AUTONEG <br>
OFPPF_PAUSE <br>
OFPPF_PAUSE_ASYM
</td>
</tr>
<tr>
<td>
(OF1.2, OF1.3) <br>
OFPPF_10MB_HD <br>
OFPPF_10MB_FD <br>
OFPPF_100MB_HD <br>
OFPPF_100MB_FD <br>
OFPPF_1GB_HD <br>
OFPPF_1GB_FD <br>
OFPPF_10GB_FD <br>
OFPPF_40GB_FD <br>
OFPPF_100GB_FD <br>
OFPPF_1TB_FD <br>
OFPPF_OTHER <br>
OFPPF_COPPER <br>
OFPPF_FIBER <br>
OFPPF_AUTONEG <br>
OFPPF_PAUSE <br>
OFPPF_PAUSE_ASYM
</td>
</tr>
</table>

For more details, see section of 5.3.3 (OF1.0), A.3.4.3 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_port_mod(self, datapath, port):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPPortMod(
            datapath=datapath, port_no=port.port_no, hw_addr=port.hw_addr,
            config=ofp.OFPPC_NO_STP,
            mask=(ofp.OFPPC_PORT_DOWN | ofp.OFPPC_NO_STP | ofp.OFPPC_NO_RECV |
                  ofp.OFPPC_NO_RECV_STP | ofp.OFPPC_NO_FLOOD |
                  ofp.OFPPC_NO_FWD | ofp.OFPPC_NO_PACKET_IN),
            advertise=(ofp.OFPPF_10MB_HD | ofp.OFPPF_100MB_FD |
                       ofp.OFPPF_1GB_FD | ofp.OFPPF_COPPER |
                       ofp.OFPPF_AUTONEG | ofp.OFPPF_PAUSE |
                       ofp.OFPPF_PAUSE_ASYM))
        datapath.send_msg(req)
```


### OFPBarrierRequest

**(OF1.0, OF1.2, OF1.3)**

The controller sends this message to request a berrier reply.

```python
class OFPBarrierRequest(MsgBase):
    def __init__(self, datapath):
        super(OFPBarrierRequest, self).__init__(datapath)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>
</table>

Example:
```python
    def send_barrier_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPBarrierRequest(datapath)
        datapath.send_msg(req)
```


### OFPRoleRequest

**(OF1.2, OF1.3)**

The controller sends this message to change its role.

```python
class OFPRoleRequest(MsgBase):
    def __init__(self, datapath, role, generation_id):
        super(OFPRoleRequest, self).__init__(datapath)
        self.role = role
        self.generation_id = generation_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>role</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPCR_ROLE_NOCHANGE <br>
OFPCR_ROLE_EQUAL <br>
OFPCR_ROLE_MASTER <br>
OFPCR_ROLE_SLAVE
</td>
</tr>

<tr>
<td>generation_id</td>
<td>Master Election Generation ID</td>
</tr>
</table>


### OFPGetAsyncRequest

**(OF1.3)**

The controller sends this message to query the asynchronous configuration.

```python
class OFPGetAsyncRequest(MsgBase):                                              
    def __init__(self, datapath):                                               
        super(OFPGetAsyncRequest, self).__init__(datapath)                      
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>
</table>


### OFPSetAsync

**(OF1.3)**

The controller sends this message to set the asynchronous messages that
it wants to receive on a given OpenFlow channel.

```python
class OFPSetAsync(MsgBase):
    def __init__(self, datapath):
        super(OFPSetAsync, self).__init__(datapath)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>
</table>


### OFPQueueGetConfigRequest

**(OF1.0, OF1.2, OF1.3)**

The controller uses this message to query the switch for configured queues
on a port.

```python
class OFPQueueGetConfigRequest(MsgBase):
    def __init__(self, datapath, port):
        super(OFPQueueGetConfigRequest, self).__init__(datapath)
        self.port = port
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>port</td>
<td>Port to be queried</td>
</tr>
</table>

Example:
```python
    def send_queue_get_config_request(self, datapath, port):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPQueueGetConfigRequest(datapath, port.port_no)    
        datapath.send_msg(req)
```


### OFPDescStatsRequest

**(OF1.0, OF1.2, OF1.3)**

Description of the OpenFlow switch.

(OF1.0):
```python
class OFPDescStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, flags):
        super(OFPDescStatsRequest, self).__init__(datapath, flags)
```
(OF1.2):
```python
class OFPDescStatsRequest(OFPStatsRequest):
    def __init__(self, datapath):
        super(OFPDescStatsRequest, self).__init__(datapath,
                                                  ofproto_v1_2.OFPST_DESC)
```
(OF1.3):
```python
class OFPDescStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags):
        super(OFPDescStatsRequest, self).__init__(datapath, flags)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0, OF1.3):
```python
    def send_desc_stats_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPDescStatsRequest(datapath, 0)
        datapath.send_msg(req)
```


### OFPTableStatsRequest

**(OF1.0, OF1.2, OF1.3)**

Flow table statistics.

(OF1.0):
```python
class OFPTableStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, flags):
        super(OFPTableStatsRequest, self).__init__(datapath, flags)
```
(OF1.2):
```python
class OFPTableStatsRequest(OFPStatsRequest):
    def __init__(self, datapath):
        super(OFPTableStatsRequest, self).__init__(datapath,
                                                   ofproto_v1_2.OFPST_TABLE)
```
(OF1.3):
```python
class OFPTableStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags):
        super(OFPTableStatsRequest, self).__init__(datapath, flags)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.1 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0, OF1.3):
```python
    def send_table_stats_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPTableStatsRequest(datapath, 0)
        datapath.send_msg(req)
```


### OFPFlowStatsRequest

**(OF1.0, OF1.2, OF1.3)**

Individual flow statistics.

(OF1.0):
```python
class OFPFlowStatsRequest(OFPFlowStatsRequestBase):
    def __init__(self, datapath, flags, match, table_id, out_port):
        super(OFPFlowStatsRequest, self).__init__(
            datapath, flags, match, table_id, out_port)
```
(OF1.2):
```python
class OFPFlowStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, table_id, out_port, out_group,
                 cookie, cookie_mask, match):
        super(OFPFlowStatsRequest, self).__init__(datapath,
                                                  ofproto_v1_2.OFPST_FLOW)
        self.table_id = table_id
        self.out_port = out_port
        self.out_group = out_group
        self.cookie = cookie
        self.cookie_mask = cookie_mask
        self.match = match
```
(OF1.3):
```python
class OFPFlowStatsRequest(OFPFlowStatsRequestBase):
    def __init__(self, datapath, flags, table_id, out_port, out_group,
                 cookie, cookie_mask, match):
        super(OFPFlowStatsRequest, self).__init__(datapath, flags, table_id,
                                                  out_port, out_group,
                                                  cookie, cookie_mask, match)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>

<tr>
<td>match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

<tr>
<td>table_id</td>
<td>ID of table to read</td>
</tr>

<tr>
<td>out_port</td>
<td>Require matching entries to include this as an output port</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> out_group</td>
<td>Require matching entries to include this as an output group</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> cookie</td>
<td>Require matching entries to contain this cookie value</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.2 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_flow_stats_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPFlowStatsRequest(
            datapath=datapath, flags=0,
            match=ofp_parser.OFPMatch(
                ofp.OFPFW_ALL, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0),
            table_id=0xff, out_port=ofp.OFPP_NONE)
        datapath.send_msg(req)
```


### OFPAggregateStatsRequest

**(OF1.0, OF1.2, OF1.3)**

Aggregate flow statistics.

(OF1.0):
```python
class OFPAggregateStatsRequest(OFPFlowStatsRequestBase):
    def __init__(self, datapath, flags, match, table_id, out_port):
        super(OFPAggregateStatsRequest, self).__init__(
            datapath, flags, match, table_id, out_port)
```
(OF1.2):
```python
class OFPAggregateStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, table_id, out_port, out_group,
                 cookie, cookie_mask, match):
        super(OFPAggregateStatsRequest, self).__init__(
            datapath,
            ofproto_v1_2.OFPST_AGGREGATE)
        self.table_id = table_id
        self.out_port = out_port
        self.out_group = out_group
        self.cookie = cookie
        self.cookie_mask = cookie_mask
        self.match = match
```
(OF1.3):
```python
class OFPAggregateStatsRequest(OFPFlowStatsRequestBase):
    def __init__(self, datapath, flags, table_id, out_port, out_group,
                 cookie, cookie_mask, match):
        super(OFPAggregateStatsRequest, self).__init__(datapath,
                                                       table_id,
                                                       out_port,
                                                       out_group,
                                                       cookie,
                                                       cookie_mask,
                                                       match)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>

<tr>
<td>match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

<tr>
<td>table_id</td>
<td>ID of table to read</td>
</tr>

<tr>
<td>out_port</td>
<td>Require matching entries to include this as an output port</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> out_group</td>
<td>Require matching entries to include this as an output group</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> cookie</td>
<td>Require matching entries to contain this cookie value</td>
</tr>

<tr>
<td>(OF1.2, OF1.3) <br> cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.3 (OF1.2, OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_aggregate_stats_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPAggregateStatsRequest(
            datapath=datapath, flags=0,
            match=ofp_parser.OFPMatch(
                ofp.OFPFW_ALL, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0),
            table_id=0xff, out_port=ofp.OFPP_NONE)
        datapath.send_msg(req)
```


### OFPPortStatsRequest

**(OF1.0, OF1.2, OF1.3)**

This message is used to query information about physical port.

(OF1.0):
```python
class OFPPortStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, flags, port_no):
        super(OFPPortStatsRequest, self).__init__(datapath, flags)
        self.port_no = port_no
```
(OF1.2):
```python
class OFPPortStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, port_no):
        super(OFPPortStatsRequest, self).__init__(datapath,
                                                  ofproto_v1_2.OFPST_PORT)
        self.port_no = port_no
```
(OF1.3):
```python
class OFPPortStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, port_no):
        super(OFPPortStatsRequest, self).__init__(datapath, flags)
        self.port_no = port_no
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>

<tr>
<td>port_no</td>
<td>Port number to read</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.5 (OF1.2), A.3.5.6 (OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_port_stats_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPPortStatsRequest(datapath, 0, ofp.OFPP_NONE)
        datapath.send_msg(req)
```


### OFPQueueStatsRequest

**(OF1.0, OF1.2, OF1.3)**

This message is used to query queue statistics of one or more ports.

(OF1.0):
```python
class OFPQueueStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, flags, port_no, queue_id):
        super(OFPQueueStatsRequest, self).__init__(datapath, flags)
        self.port_no = port_no
        self.queue_id = queue_id
```
(OF1.2):
```python
class OFPQueueStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, port_no, queue_id):
        super(OFPQueueStatsRequest, self).__init__(datapath,
                                                   ofproto_v1_2.OFPST_QUEUE)
        self.port_no = port_no
        self.queue_id = queue_id
```
(OF1.3):
```python
class OFPQueueStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, port_no, queue_id):
        super(OFPQueueStatsRequest, self).__init__(datapath, flags)
        self.port_no = port_no
        self.queue_id = queue_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td rowspan=2>(OF1.0, OF1.3) <br> flags</td>
<td>
(OF1.0) <br>
Must be zero
</td>
</tr>
<tr>
<td>
(OF1.3) <br>
Zero or <code>OFPMPF_REQ_MORE</code>
</td>
</tr>

<tr>
<td>port_no</td>
<td>Port number to read</td>
</tr>

<tr>
<td>queue_id</td>
<td>ID of queue to read</td>
</tr>
</table>

For more details, see section of 5.3.5 (OF1.0), A.3.5.6 (OF1.2), A.3.5.8 (OF1.3) of the OpenFlow spec.

Example (OF1.0):
```python
    def send_queue_stats_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPQueueStatsRequest(datapath=datapath, flags=0,
                                              port_no=ofp.OFPP_ALL,
                                              queue_id=ofp.OFPQ_ALL)
        datapath.send_msg(req)
```


### OFPGroupStatsRequest

**(OF1.2, OF1.3)**

This message is used to query statistics of one or more groups.

(OF1.2):
```python
class OFPGroupStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, group_id):
        super(OFPGroupStatsRequest, self).__init__(datapath,
                                                   ofproto_v1_2.OFPST_GROUP)
        self.group_id = group_id
```
(OF1.3):
```python
class OFPGroupStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, group_id):
        super(OFPGroupStatsRequest, self).__init__(datapath, flags)
        self.group_id = group_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>(OF1.3) <br> flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>group_id</td>
<td>ID of group to read. All groups if <code>OFPG_ALL</code></td>
</tr>
</tr>
</table>

For more details, see section of A.3.5.7 (OF1.2), A.3.5.9 (OF1.3) of the OpenFlow spec.


### OFPGroupDescStatsRequest

**(OF1.2, OF1.3)**

This message is used to list the set of groups on a switch.

(OF1.2):
```python
class OFPGroupDescStatsRequest(OFPStatsRequest):
    def __init__(self, datapath):
        super(OFPGroupDescStatsRequest, self).__init__(
            datapath,
            ofproto_v1_2.OFPST_GROUP_DESC)
```
(OF1.3):
```python
class OFPGroupDescStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, port_no):
        super(OFPGroupDescStatsRequest, self).__init__(datapath, flags)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>(OF1.3) <br> flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

For more details, see section of A.3.5.8 (OF1.2), A.3.5.10 (OF1.3) of the OpenFlow spec.


### OFPGroupFeaturesStatsRequest

**(OF1.2, OF1.3)**

This message is used to list the capabilities of groups on a switch.

(OF1.2):
```python
class OFPGroupFeaturesStatsRequest(OFPStatsRequest):
    def __init__(self, datapath):
        super(OFPGroupFeaturesStatsRequest, self).__init__(
            datapath,
            ofproto_v1_2.OFPST_GROUP_FEATURES)
```
(OF1.3):
```python
class OFPGroupFeaturesStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, port_no):
        super(OFPGroupFeaturesRequest, self).__init__(datapath, flags)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>(OF1.3) <br> flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

For more details, see section of A.3.5.9 (OF1.2), A.3.5.11 (OF1.3) of the OpenFlow spec.


### OFPMeterStatsRequest

**(OF1.3)**

This message is used to query statistics for one or more meters.

```python
class OFPMeterStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, meter_id):
        super(OFPMeterStatsRequest, self).__init__(datapath, flags)
        self.meter_id = meter_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>meter_id</td>
<td>ID of meter to read, or <code>OFPM_ALL</code></td>
</tr>
</table>

For more details, see section of A.3.5.12 of the OpenFlow spec.


### OFPMeterConfigStatsRequest

**(OF1.3)**

This message is used to query configuration for one or more meters.

```python
class OFPMeterConfigStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, meter_id):
        super(OFPMeterConfigStatsRequest, self).__init__(datapath, flags)
        self.meter_id = meter_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>meter_id</td>
<td>ID of meter to read, or <code>OFPM_ALL</code></td>
</tr>
</table>

For more details, see section of A.3.5.13 of the OpenFlow spec.


### OFPMeterFeaturesStatsRequest

**(OF1.3)**

This message is used to query the set of features of the metering subsystem.

```python
class OFPMeterFeaturesStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, port_no):
        super(OFPMeterFeaturesStatsRequest, self).__init__(datapath, flags)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

For more details, see section of A.3.5.14 of the OpenFlow spec.


### OFPTableFeaturesStatsRequest

**(OF1.3)**

This message is used to query the capabilities of existing tables.

```python
class OFPTableFeaturesStatsRequest(OFPMultipartRequest):
    def __init__(self, datapath, flags, length, table_id, name,
                 metadata_match, metadata_write, config, max_entries,
                 properties):
        super(OFPTableFeaturesStatsRequest, self).__init__(datapath, flags)
        self.length = length
        self.table_id = table_id
        self.name = name
        self.metadata_match = metadata_match
        self.metadata_write = metadata_write
        self.config = config
        self.max_entries = max_entries
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>length</td>
<td>Length is padded to 64 bits</td>
</tr>

<tr>
<td>table_id</td>
<td>ID of table</td>
</tr>

<tr>
<td>name</td>
<td>Name of table</td>
</tr>

<tr>
<td>metadata_match</td>
<td>Bits of metadata table can match</td>
</tr>

<tr>
<td>metadata_write</td>
<td>Bits of metadata table can write</td>
</tr>

<tr>
<td rowspan=2>config</td>
<td>Bitmap of the following flags. Reserved for future use</td>
</tr>
<tr>
<td>
OFPTC_DEPRECATED_MASK = 3
</td>
</tr>

<tr>
<td>max_entries</td>
<td>Max number of entries supported</td>
</tr>

<tr>
<td>properties</td>
<td>Table Feature Property list</td>
</tr>
</table>

For more details, see section of A.3.5.5 of the OpenFlow spec.


### OFPPortDescStatsRequest

**(OF1.3)**

This message is used to query description of all the ports.

```python
class OFPPortDescStatsReply(OFPMultipartReply):
    def __init__(self, datapath):
        super(OFPPortDescStatsReply, self).__init__(datapath)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td>datapath</td>
<td>Instance of <code>ryu.controller.controller.Datapath</code></td>
</tr>

<tr>
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

For more details, see section of A.3.5.7 of the OpenFlow spec.



## OpenFlow Matchs

OpenFlow Match structure is defined in
`ryu.ofproto.ofproto_v1_0_parser.OFPMatch`.

```python
class OFPMatch(collections.namedtuple('OFPMatchBase', (
        'wildcards', 'in_port', 'dl_src', 'dl_dst', 'dl_vlan',
        'dl_vlan_pcp', 'dl_type', 'nw_tos', 'nw_proto',
        'nw_src', 'nw_dst', 'tp_src', 'tp_dst'))):
```

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>wildcards</td>
<td>Bitmap of wildcard flags</td>
</tr>
<tr>
<td>in_port</td>
<td>Input switch port</td>
</tr>
<tr>
<td>dl_src</td>
<td>Ethernet source address</td>
</tr>
<tr>
<td>dl_dst</td>
<td>Ethernet destination address</td>
</tr>
<tr>
<td>dl_vlan</td>
<td>Input VLAN ID</td>
</tr>
<tr>
<td>dl_vlan_pcp</td>
<td>Input VLAN priority</td>
</tr>
<tr>
<td>dl_type</td>
<td>Ethernet frame type</td>
</tr>
<tr>
<td>nw_tos</td>
<td>IP ToS (DSCP field, 6 bits)</td>
</tr>
<tr>
<td>nw_proto</td>
<td>IP protocol or lower 8 bits of ARP opcode</td>
</tr>
<tr>
<td>nw_src</td>
<td>IP source address</td>
</tr>
<tr>
<td>nw_dst</td>
<td>IP destination address</td>
</tr>
<tr>
<td>tp_src</td>
<td>TCP/UDP source port</td>
</tr>
<tr>
<td>tp_dst</td>
<td>TCP/UDP destination port</td>
</tr>
</table>


The wildcards can be set the combination of the following flags which
is defined in `ryu.ofproto.ofproto_v1_0`.

<table>
<tr>
<th>definition</th><th>description</th>
</tr>
<tr>
<td>OFPFW_IN_PORT</td>
<td>Switch input port</td>
</tr>
<tr>
<td>OFPFW_DL_SRC</td>
<td>Ethernet source address</td>
</tr>
<tr>
<td>OFPFW_DL_DST</td>
<td>Ethernet destination address</td>
</tr>
<tr>
<td>OFPFW_DL_VLAN</td>
<td>VLAN ID</td>
</tr>
<tr>
<td>OFPFW_DL_VLAN_PCP</td>
<td>VLAN priority</td>
</tr>
<tr>
<td>OFPFW_DL_TYPE</td>
<td>Ethernet frame type</td>
</tr>
<tr>
<td>OFPFW_NW_TOS</td>
<td>IP ToS (DSCP field, 6 bits)</td>
</tr>
<tr>
<td>OFPFW_NW_PROTO</td>
<td>IP protocol</td>
</tr>
<tr>
<td>OFPFW_TP_SRC</td>
<td>TCP/UDP source port</td>
</tr>
<tr>
<td>OFPFW_TP_DST</td>
<td>TCP/UDP destination port</td>
</tr>
<tr>
<td>OFPFW_ALL</td>
<td>Wildcard all fields</td>
</tr>
</table>


In addition, the following definitions are used to set the source and
destination netmasks.

<table>
<tr>
<th>definition</th><th>description</th>
</tr>
<tr>
<tr>
<td>OFPFW_NW_SRC_SHIFT</td>
<td>Shift count to the field of an IP source address wildcard bit count</td>
</tr>
<tr>
<td>OFPFW_NW_SRC_BITS</td>
<td>Bit length of an IP source address</td>
</tr>
<tr>
<td>OFPFW_NW_SRC_MASK</td>
<td>Mask of the field of an IP source address wildcard bit count</td>
</tr>
<tr>
<td>OFPFW_NW_SRC_ALL</td>
<td>Wildcard the entire field of the IP source address</td>
</tr>
<tr>
<td>OFPFW_NW_DST_SHIFT</td>
<td>Shift count to the field of an IP destination address wildcard bit
count</td>
</tr>
<tr>
<td>OFPFW_NW_DST_BITS</td>
<td>Bit length of an IP destination address</td>
</tr>
<tr>
<td>OFPFW_NW_DST_MASK</td>
<td>Mask of the field of an IP destination address wildcard bit count</td>
</tr>
<tr>
<td>OFPFW_NW_DST_ALL</td>
<td>Wildcard the entire field of the IP destination address</td>
</tr>
</table>

The wildcard for IP addresses is interpreted similar of the CIDR suffix.
However it is the opposite of the usual convention of the CIDR.  
If a wildcard is set to "24", it means "255.0.0.0".

Example:
```python
# Ethernet broadcast frame
dst = ryu.lib.mac.haddr_to_bin('ff:ff:ff:ff:ff:ff')
wildcards = ofp.OFPFW_ALL
wildcards &= ~(ofp.OFPFW_DL_DST)
match = ofp_parser.OFPMatch(wildcards, 0, 0, dst, 0, 0, 0, 0, 0, 0, 0, 0, 0)

# From port1 and source MAC address is '00:00:00:00:00:01'
src = ryu.lib.mac.haddr_to_bin('00:00:00:00:00:01')
wildcards = ofp.OFPFW_ALL
wildcards &= ~(ofp.OFPFW_IN_PORT | ofp.OFPFW_DL_SRC)
match = ofp_parser.OFPMatch(wildcards, 1, src, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
```


## OpenFlow Actions

OpenFlow actions is defined in `ryu.ofproto.ofproto_v1_0_parser`.  

For more details than the following, see section of 5.2.4 of the OpenFlow spec.

### ryu.ofproto.ofproto_v1_0_parser.OFPActionOutput

This action indicates output a packet to the switch port.

```python
class OFPActionOutput(OFPAction):
    def __init__(self, port, max_len=0):
        super(OFPActionOutput, self).__init__()
        self.port = port
        self.max_len = max_len
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>port</td>
<td>Output port</td>
</tr>
<tr>
<td>max_len</td>
<td>Max length to send to controller</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionVlanVid

This action indicates sets the 802.1q VLAN ID.

```python
class OFPActionVlanVid(OFPAction):
    def __init__(self, vlan_vid):
        super(OFPActionVlanVid, self).__init__()
        self.vlan_vid = vlan_vid
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>vlan_vid</td>
<td>VLAN ID</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionVlanPcp

This action indicates sets the 802.1q priority.

```python
class OFPActionVlanPcp(OFPAction):
    def __init__(self, vlan_pcp):
        super(OFPActionVlanPcp, self).__init__()
        self.vlan_pcp = vlan_pcp
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>vlan_pcp</td>
<td>VLAN priority</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionStripVlan

This action indicates strips the 802.1q header.

```python
class OFPActionStripVlan(OFPAction):
    def __init__(self):
        super(OFPActionStripVlan, self).__init__()
```


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetDlSrc

This action indicates sets the Ethernet source address.

```python
class OFPActionSetDlSrc(OFPActionDlAddr):
    def __init__(self, dl_addr):
        super(OFPActionSetDlSrc, self).__init__(dl_addr)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>dl_addr</td>
<td>Ethernet source address</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetDlDst

This action indicates sets the Ethernet destination address.

```python
class OFPActionSetDlDst(OFPActionDlAddr):
    def __init__(self, dl_addr):
        super(OFPActionSetDlDst, self).__init__(dl_addr)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>dl_addr</td>
<td>Ethernet destination address</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetNwSrc

This action indicates sets the IPv4 source address.

```python
class OFPActionSetNwSrc(OFPActionNwAddr):
    def __init__(self, nw_addr):
        super(OFPActionSetNwSrc, self).__init__(nw_addr)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>nw_addr</td>
<td>IPv4 source address</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetNwDst

This action indicates sets the IPv4 destination address.

```python
class OFPActionSetNwDst(OFPActionNwAddr):
    def __init__(self, nw_addr):
        super(OFPActionSetNwDst, self).__init__(nw_addr)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>nw_addr</td>
<td>IPv4 destination address</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetNwTos

This action indicates sets the IPv4 ToS field.

```python
class OFPActionSetNwTos(OFPAction):
    def __init__(self, tos):
        super(OFPActionSetNwTos, self).__init__()
        self.tos = tos
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>tos</td>
<td>IP ToS (DSCP field, 6 bits)</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetTpSrc

This action indicates sets the TCP/UDP source port.

```python
class OFPActionSetTpSrc(OFPActionTpPort):
    def __init__(self, tp):
        super(OFPActionSetTpSrc, self).__init__(tp)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>tp</td>
<td>TCP/UDP source port</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionSetTpDst

This action indicates sets the TCP/UDP destination port.

```python
class OFPActionSetTpDst(OFPActionTpPort):
    def __init__(self, tp):
        super(OFPActionSetTpDst, self).__init__(tp)
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>tp</td>
<td>TCP/UDP destination port</td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPActionEnqueue

This action indicates outputs a packet to the queue.

```python
class OFPActionEnqueue(OFPAction):
    def __init__(self, port, queue_id):
        super(OFPActionEnqueue, self).__init__()
        self.port = port
        self.queue_id = queue_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>port</td>
<td>Port that queue belongs</td>
</tr>
<tr>
<td>queue_id</td>
<td>Where to enqueue the packets</td>
</tr>
</table>



## Nicira Extensions

Ryu supports Nicira Extensions of Open vSwitch, too.


### Asymmetric Messages

```python
class NXTPacketIn(NiciraHeader):
    def __init__(self, datapath, buffer_id, total_len, reason, table_id,
                 cookie, match_len, match, frame):
        super(NXTPacketIn, self).__init__(
            datapath, ofproto_v1_0.NXT_PACKET_IN)
        self.buffer_id = buffer_id
        self.total_len = total_len
        self.reason = reason
        self.table_id = table_id
        self.cookie = cookie
        self.match_len = match_len
        self.match = match
        self.frame = frame

class NXTFlowRemoved(NiciraHeader):
    def __init__(self, datapath, cookie, priority, reason,
                 duration_sec, duration_nsec, idle_timeout, match_len,
                 packet_count, byte_count, match):
        super(NXTFlowRemoved, self).__init__(
            datapath, ofproto_v1_0.NXT_FLOW_REMOVED)
        self.cookie = cookie
        self.priority = priority
        self.reason = reason
        self.duration_sec = duration_sec
        self.duration_nsec = duration_nsec
        self.idle_timeout = idle_timeout
        self.match_len = match_len
        self.packet_count = packet_count
        self.byte_count = byte_count
        self.match = match

class NXFlowStatsReply(NXStatsReply):
    def __init__(self, datapath):
        super(NXFlowStatsReply, self).__init__(datapath)

class NXTRoleReply(NiciraHeader):
    def __init__(self, datapath, role):
        super(NXTRoleReply, self).__init__(
            datapath, ofproto_v1_0.NXT_ROLE_REPLY)
        self.role = role
```


### Controller-to-Switch Messages

```python

class NXTSetAsyncConfig(NiciraHeader):
    def __init__(self, datapath, packet_in_mask, port_status_mask,
                 flow_removed_mask):
        super(NXTSetAsyncConfig, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_ASYNC_CONFIG)
        self.packet_in_mask = packet_in_mask
        self.port_status_mask = port_status_mask
        self.flow_removed_mask = flow_removed_mask

class NXTSetPacketInFormat(NiciraHeader):
    def __init__(self, datapath, packet_in_format):
        super(NXTSetPacketInFormat, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_PACKET_IN_FORMAT)
        self.format = packet_in_format

class NXTSetFlowFormat(NiciraHeader):
    def __init__(self, datapath, flow_format):
        super(NXTSetFlowFormat, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_FLOW_FORMAT)
        self.format = flow_format

class NXTFlowAge(NiciraHeader):
    def __init__(self, datapath):
        super(NXTFlowAge, self).__init__(
            datapath, ofproto_v1_0.NXT_FLOW_AGE)

class NXTFlowMod(NiciraHeader):
    def __init__(self, datapath, cookie, command,
                 idle_timeout=0, hard_timeout=0,
                 priority=ofproto_v1_0.OFP_DEFAULT_PRIORITY,
                 buffer_id=0xffffffff, out_port=ofproto_v1_0.OFPP_NONE,
                 flags=0, rule=None, actions=None):

        # the argument, rule, is positioned at the one before the last due
        # to the layout struct nxt_flow_mod.
        # Although rule must be given, default argument to rule, None,
        # is given to allow other default value of argument before rule.
        assert rule is not None

        if actions is None:
            actions = []
        super(NXTFlowMod, self).__init__(datapath, ofproto_v1_0.NXT_FLOW_MOD)
        self.cookie = cookie
        self.command = command
        self.idle_timeout = idle_timeout
        self.hard_timeout = hard_timeout
        self.priority = priority
        self.buffer_id = buffer_id
        self.out_port = out_port
        self.flags = flags
        self.rule = rule
        self.actions = actions

class NXTFlowModTableId(NiciraHeader):
    def __init__(self, datapath, set_):
        super(NXTFlowModTableId, self).__init__(
            datapath, ofproto_v1_0.NXT_FLOW_MOD_TABLE_ID)
        self.set = set_

class NXFlowStatsRequest(NXStatsRequest):
    def __init__(self, datapath, flags, out_port, match_len,
                 table_id):
        super(NXFlowStatsRequest, self).__init__(datapath, flags,
                                                 ofproto_v1_0.NXST_FLOW)
        self.out_port = out_port
        self.match_len = match_len
        self.table_id = table_id

class NXTRoleRequest(NiciraHeader):
    def __init__(self, datapath, role):
        super(NXTRoleRequest, self).__init__(
            datapath, ofproto_v1_0.NXT_ROLE_REQUEST)
        self.role = role

class NXTSetControllerId(NiciraHeader):
    def __init__(self, datapath, controller_id):
        super(NXTSetControllerId, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_CONTROLLER_ID)
        self.controller_id = controller_id
```


### Actions

```python
class NXActionResubmit(NXActionResubmitBase):
    def __init__(self, in_port=ofproto_v1_0.OFPP_IN_PORT):
        super(NXActionResubmit, self).__init__(
            ofproto_v1_0.NXAST_RESUBMIT, in_port, 0)

class NXActionResubmitTable(NXActionResubmitBase):
    def __init__(self, in_port=ofproto_v1_0.OFPP_IN_PORT, table=0xff):
        super(NXActionResubmitTable, self).__init__(
            ofproto_v1_0.NXAST_RESUBMIT_TABLE, in_port, table)

class NXActionSetTunnel(NXActionHeader):
    def __init__(self, tun_id_):
        self.tun_id = tun_id_
        super(NXActionSetTunnel, self).__init__(
            ofproto_v1_0.NXAST_SET_TUNNEL,
            ofproto_v1_0.NX_ACTION_SET_TUNNEL_SIZE)

class NXActionSetQueue(NXActionHeader):
    def __init__(self, queue_id):
        super(NXActionSetQueue, self).__init__(
            ofproto_v1_0.NXAST_SET_QUEUE,
            ofproto_v1_0.NX_ACTION_SET_QUEUE_SIZE)
        self.queue_id = queue_id

class NXActionPopQueue(NXActionHeader):
    def __init__(self):
        super(NXActionPopQueue, self).__init__(
            ofproto_v1_0.NXAST_POP_QUEUE,
            ofproto_v1_0.NX_ACTION_POP_QUEUE_SIZE)

class NXActionRegMove(NXActionHeader):
    def __init__(self, n_bits, src_ofs, dst_ofs, src, dst):
        super(NXActionRegMove, self).__init__(
            ofproto_v1_0.NXAST_REG_MOVE,
            ofproto_v1_0.NX_ACTION_REG_MOVE_SIZE)
        self.n_bits = n_bits
        self.src_ofs = src_ofs
        self.dst_ofs = dst_ofs
        self.src = src
        self.dst = dst

class NXActionRegLoad(NXActionHeader):
    def __init__(self, ofs_nbits, dst, value):
        super(NXActionRegLoad, self).__init__(
            ofproto_v1_0.NXAST_REG_LOAD,
            ofproto_v1_0.NX_ACTION_REG_LOAD_SIZE)
        self.ofs_nbits = ofs_nbits
        self.dst = dst
        self.value = value

class NXActionSetTunnel64(NXActionHeader):
    def __init__(self, tun_id_):
        self.tun_id = tun_id_
        super(NXActionSetTunnel64, self).__init__(
            ofproto_v1_0.NXAST_SET_TUNNEL64,
            ofproto_v1_0.NX_ACTION_SET_TUNNEL64_SIZE)

class NXActionMultipath(NXActionHeader):
    def __init__(self, fields, basis, algorithm, max_link, arg,
                 ofs_nbits, dst):
        super(NXActionMultipath, self).__init__(
            ofproto_v1_0.NXAST_MULTIPATH,
            ofproto_v1_0.NX_ACTION_MULTIPATH_SIZE)
        self.fields = fields
        self.basis = basis
        self.algorithm = algorithm
        self.max_link = max_link
        self.arg = arg
        self.ofs_nbits = ofs_nbits
        self.dst = dst

class NXActionNote(NXActionHeader):
    def __init__(self, note):
        # should check here if the note is valid (only hex values)
        pad = (len(note) + 10) % 8
        if pad:
            note += [0x0 for i in range(8 - pad)]
        self.note = note
        _len = len(note) + 10
        super(NXActionNote, self).__init__(
            ofproto_v1_0.NXAST_NOTE, _len)

class NXActionBundle(NXActionBundleBase):
    def __init__(self, algorithm, fields, basis, slave_type, n_slaves,
                 ofs_nbits, dst, slaves):
        super(NXActionBundle, self).__init__(
            ofproto_v1_0.NXAST_BUNDLE,
            algorithm, fields, basis, slave_type, n_slaves,
            ofs_nbits, dst, slaves)

class NXActionBundleLoad(NXActionBundleBase):
    def __init__(self, algorithm, fields, basis, slave_type, n_slaves,
                 ofs_nbits, dst, slaves):
        super(NXActionBundleLoad, self).__init__(
            ofproto_v1_0.NXAST_BUNDLE_LOAD,
            algorithm, fields, basis, slave_type, n_slaves,
            ofs_nbits, dst, slaves)

class NXActionAutopath(NXActionHeader):
    def __init__(self, ofs_nbits, dst, id_):
        super(NXActionAutopath, self).__init__(
            ofproto_v1_0.NXAST_AUTOPATH,
            ofproto_v1_0.NX_ACTION_AUTOPATH_SIZE)
        self.ofs_nbits = ofs_nbits
        self.dst = dst
        self.id = id_

class NXActionOutputReg(NXActionHeader):
    def __init__(self, ofs_nbits, src, max_len):
        super(NXActionOutputReg, self).__init__(
            ofproto_v1_0.NXAST_OUTPUT_REG,
            ofproto_v1_0.NX_ACTION_OUTPUT_REG_SIZE)
        self.ofs_nbits = ofs_nbits
        self.src = src
        self.max_len = max_len

class NXActionExit(NXActionHeader):
    def __init__(self):
        super(NXActionExit, self).__init__(
            ofproto_v1_0.NXAST_EXIT,
            ofproto_v1_0.NX_ACTION_HEADER_SIZE)

class NXActionDecTtl(NXActionHeader):
    def __init__(self):
        super(NXActionDecTtl, self).__init__(
            ofproto_v1_0.NXAST_DEC_TTL,
            ofproto_v1_0.NX_ACTION_HEADER_SIZE)

class NXActionLearn(NXActionHeader):
    def __init__(self, idle_timeout, hard_timeout, priority, cookie, flags,
                 table_id, fin_idle_timeout, fin_hard_timeout, spec):
        len_ = len(spec) + ofproto_v1_0.NX_ACTION_LEARN_SIZE
        pad_len = 8 - (len_ % 8)
                                                                                
        super(NXActionLearn, self).__init__(
            ofproto_v1_0.NXAST_LEARN, len_ + pad_len)
        self.idle_timeout = idle_timeout
        self.hard_timeout = hard_timeout
        self.priority = priority
        self.cookie = cookie
        self.flags = flags
        self.table_id = table_id
        self.fin_idle_timeout = fin_idle_timeout
        self.fin_hard_timeout = fin_hard_timeout
        self.spec = spec + bytearray('\x00' * pad_len)

class NXActionController(NXActionHeader):
    def __init__(self, max_len, controller_id, reason):
        super(NXActionController, self).__init__(
            ofproto_v1_0.NXAST_CONTROLLER,
            ofproto_v1_0.NX_ACTION_CONTROLLER_SIZE)
        self.max_len = max_len
        self.controller_id = controller_id
        self.reason = reason

class NXActionFinTimeout(NXActionHeader):
    def __init__(self, fin_idle_timeout, fin_hard_timeout):
        super(NXActionFinTimeout, self).__init__(
            ofproto_v1_0.NXAST_FIN_TIMEOUT,
            ofproto_v1_0.NX_ACTION_FIN_TIMEOUT_SIZE)
        self.fin_idle_timeout = fin_idle_timeout
        self.fin_hard_timeout = fin_hard_timeout
```
