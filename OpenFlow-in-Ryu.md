# OpenFlow in Ryu

**Work in progress**

The communication processing and a handling of the foundational OpenFlow protocol, e.g. hello, echo, is implemented in Ryu framework. A user Ryu application can implement a handling of necessary OpenFlow event.

An event handler is called with an event object as an argument. The event object is representation of the OpenFlow message which Ryu received from OpenFlow switch. The object is a subclass of `ryu.controller.ofp_event.EventOFPMsgBase` class.

```python
class EventOFPMsgBase(event.EventBase):
    def __init__(self, msg):
        super(EventOFPMsgBase, self).__init__()
        self.msg = msg
```

Each event class is created dynamically from the corresponding OpenFlow message class. The `msg` attribute of the event class holds the message class instance which created it.  
The name of event class is the name of corresponding message class that prefixed 'Event'. For example, the event class for `OFPPacketIn` message is `EventOFPPacketIn`.

Each OpenFlow message class is a subclass of `ryu.ofproto.ofproto_parser.MsgBase` class. The MsgBase class is defined as follows, so every OpenFlow message class have those attributes.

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
<td>A ryu.controller.controller.Datapath instance of the OpenFlow switch which sent the message which Ryu received</td>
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
<td></td>
</tr>
</table>

## Symmetric Message

### ryu.ofproto.ofproto_v1_0_parser.OFPHello

This message is exchanged between the switch and controller upon connection
startup.

OFPHello has no special attribute.


### ryu.ofproto.ofproto_v1_0_parser.OFPErrorMsg

The switch notifies controller of problems by this message.

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>code</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPEchoRequest

This message is sent to request an echo reply.

<table>
<tr>
<th>Attribute</th><th>Description</th>
</tr>
<tr>
<td>data</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPEchoReply

When an echo request is received, you must return an echo reply.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>data</td>
<td></td>
</tr>
</table>



## Asymmetric Message


### ryu.ofproto.ofproto_v1_0_parser.OFPSwitchFeatures

A features reply that specifies the capabilities supported by the switch.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>datapath_id</td>
<td></td>
</tr>
<tr>
<td>n_buffers</td>
<td></td>
</tr>
<tr>
<td>n_tables</td>
<td></td>
</tr>
<tr>
<td>capabilities</td>
<td></td>
</tr>
<tr>
<td>actions</td>
<td></td>
</tr>
<tr>
<td>ports</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPPortStatus

The switch notifies controller of change of physical ports.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>reason</td>
<td></td>
</tr>
<tr>
<td>desc</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPPacketIn

The switch sends the packet that received to the controller by this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>buffer_id</td>
<td></td>
</tr>
<tr>
<td>total_len</td>
<td></td>
</tr>
<tr>
<td>in_port</td>
<td></td>
</tr>
<tr>
<td>reason</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPGetConfigReply

The switch responds to a configuration request with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>miss_send_len</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPBarrierReply

The switch responds to a barrier request with this message with the xid of the request, when a processing of all previously received messages was finished.

OFPBarrierReply has no special attribute.


### ryu.ofproto.ofproto_v1_0_parser.OFPFlowRemoved

When flows time out, the switch notifies controller with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>match</td>
<td></td>
</tr>
<tr>
<td>cookie</td>
<td></td>
</tr>
<tr>
<td>priority</td>
<td></td>
</tr>
<tr>
<td>reason</td>
<td></td>
</tr>
<tr>
<td>duration_sec</td>
<td></td>
</tr>
<tr>
<td>duration_nsec</td>
<td></td>
</tr>
<tr>
<td>idle_timeout</td>
<td></td>
</tr>
<tr>
<td>packet_count</td>
<td></td>
</tr>
<tr>
<td>byte_count</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPQueueGetConfigReply

The switch responds to a queue configuration request with this message.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>port</td>
<td></td>
</tr>
<tr>
<td>queues</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPStatsReply

This is a base class of stats reply messages below.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>body</td>
<td></td>
</tr>
</table>


* ryu.ofproto.ofproto_v1_0_parser.OFPDescStatsReply
* ryu.ofproto.ofproto_v1_0_parser.OFPFlowStatsReply
* ryu.ofproto.ofproto_v1_0_parser.OFPAggregateStatsReply
* ryu.ofproto.ofproto_v1_0_parser.OFPTableStatsReply
* ryu.ofproto.ofproto_v1_0_parser.OFPPortStatsReply
* ryu.ofproto.ofproto_v1_0_parser.OFPQueueStatsReply



## Controller-to-Switch Message


### ryu.ofproto.ofproto_v1_0_parser.OFPFeaturesRequest

The controller sends this message to the switch upon session establishment.

OFPFeatureRequest has no special attribute.


### ryu.ofproto.ofproto_v1_0_parser.OFPGetConfigRequest

The controller sends this message to query configuration parameters in the switch.

OFPGetConfigRequest has no special attribute.


### ryu.ofproto.ofproto_v1_0_parser.OFPSetConfig

The controller sends this message to set configuration parameters in the switch.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>miss_send_len</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPPacketOut

The controller uses this message to send a packet out through the switch.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>buffer_id</td>
<td></td>
</tr>
<tr>
<td>in_port</td>
<td></td>
</tr>
<tr>
<td>actions_len</td>
<td></td>
</tr>
<tr>
<td>actions</td>
<td></td>
</tr>
<tr>
<td>data</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPFlowMod

The controller sends this message to modify the flow table.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>match</td>
<td></td>
</tr>
<tr>
<td>cookie</td>
<td></td>
</tr>
<tr>
<td>idle_timeout</td>
<td></td>
</tr>
<tr>
<td>hard_timeout</td>
<td></td>
</tr>
<tr>
<td>priority</td>
<td></td>
</tr>
<tr>
<td>buffer_id</td>
<td></td>
</tr>
<tr>
<td>out_port</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>actions</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPPortMod

The controller sends this message to modify the behavior of the physical port.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>port_no</td>
<td></td>
</tr>
<tr>
<td>hw_addr</td>
<td></td>
</tr>
<tr>
<td>config</td>
<td></td>
</tr>
<tr>
<td>mask</td>
<td></td>
</tr>
<tr>
<td>advertise</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPBarrierRequest

The controller sends this message to request a berrier reply.

OFPBarrierRequest has no special attribute.


### ryu.ofproto.ofproto_v1_0_parser.OFPQueueGetConfigRequest

The controller uses this message to query the switch for configured queues on a port.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>port</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPStatsRequest

This is a base class of stats request messages below.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
</table>

* ryu.ofproto.ofproto_v1_0_parser.OFPDescStatsRequest
* ryu.ofproto.ofproto_v1_0_parser.OFPTableStatsRequest


### ryu.ofproto.ofproto_v1_0_parser.OFPFlowStatsRequestBase

This is a base class of flow stats request messages below.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>match</td>
<td></td>
</tr>
<tr>
<td>table_id</td>
<td></td>
</tr>
<tr>
<td>out_port</td>
<td></td>
</tr>
</table>

* ryu.ofproto.ofproto_v1_0_parser.OFPFlowStatsRequest
* ryu.ofproto.ofproto_v1_0_parser.OFPAggregateStatsRequest


### ryu.ofproto.ofproto_v1_0_parser.OFPPortStatsRequest

This message is used to query information about physical ports.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>port_no</td>
<td></td>
</tr>
</table>


### ryu.ofproto.ofproto_v1_0_parser.OFPQueueStatsRequest

This message is used to query queue statistics of one or more ports.

<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>type</td>
<td></td>
</tr>
<tr>
<td>flags</td>
<td></td>
</tr>
<tr>
<td>port_no</td>
<td></td>
</tr>
<tr>
<td>queue_id</td>
<td></td>
</tr>
</table>







## OpenFlow Match


```python
class OFPMatch(collections.namedtuple('OFPMatchBase', (
        'wildcards', 'in_port', 'dl_src', 'dl_dst', 'dl_vlan',
        'dl_vlan_pcp', 'dl_type', 'nw_tos', 'nw_proto',
        'nw_src', 'nw_dst', 'tp_src', 'tp_dst'))):
```



## OpenFlow Action


```python
class OFPActionHeader(object):
    def __init__(self, type_, len_):
        self.type = type_
        self.len = len_

class OFPAction(OFPActionHeader):
    def __init__(self):
        cls = self.__class__
        super(OFPAction, self).__init__(cls.cls_action_type,
                                        cls.cls_action_len)

class OFPActionDlAddr(OFPAction):
    def __init__(self, dl_addr):
        super(OFPActionDlAddr, self).__init__()
        self.dl_addr = dl_addr

class OFPActionNwAddr(OFPAction):
    def __init__(self, nw_addr):
        super(OFPActionNwAddr, self).__init__()
        self.nw_addr = nw_addr

class OFPActionTpPort(OFPAction):
    def __init__(self, tp):
        super(OFPActionTpPort, self).__init__()
        self.tp = tp
```


### Forward


```python
class OFPActionOutput(OFPAction):
    def __init__(self, port, max_len=0):
        super(OFPActionOutput, self).__init__()
        self.port = port
        self.max_len = max_len
```


### Set VLAN ID


```python
class OFPActionVlanVid(OFPAction):
    def __init__(self, vlan_vid):
        super(OFPActionVlanVid, self).__init__()
        self.vlan_vid = vlan_vid
```


### Set VLAN priority


```python
class OFPActionVlanPcp(OFPAction):
    def __init__(self, vlan_pcp):
        super(OFPActionVlanPcp, self).__init__()
        self.vlan_pcp = vlan_pcp
```


### Strip VLAN header


```python
class OFPActionStripVlan(OFPAction):
    def __init__(self):
        super(OFPActionStripVlan, self).__init__()
```


### Modify Ethernet source MAC address


```python
class OFPActionSetDlSrc(OFPActionDlAddr):
    def __init__(self, dl_addr):
        super(OFPActionSetDlSrc, self).__init__(dl_addr)
```


### Modify Ethernet destination MAC address


```python
class OFPActionSetDlDst(OFPActionDlAddr):
    def __init__(self, dl_addr):
        super(OFPActionSetDlDst, self).__init__(dl_addr)
```


### Modify IPv4 source address


```python
class OFPActionSetNwSrc(OFPActionNwAddr):
    def __init__(self, nw_addr):
        super(OFPActionSetNwSrc, self).__init__(nw_addr)
```


### Modify IPv4 destination address


```python
class OFPActionSetNwDst(OFPActionNwAddr):
    def __init__(self, nw_addr):
        super(OFPActionSetNwDst, self).__init__(nw_addr)
```


### Modify IPv4 ToS bits


```python
class OFPActionSetNwTos(OFPAction):
    def __init__(self, tos):
        super(OFPActionSetNwTos, self).__init__()
        self.tos = tos
```


### Modify transport source port


```python
class OFPActionSetTpSrc(OFPActionTpPort):
    def __init__(self, tp):
        super(OFPActionSetTpSrc, self).__init__(tp)
```

### Modify transport destination port


```python
class OFPActionSetTpDst(OFPActionTpPort):
    def __init__(self, tp):
        super(OFPActionSetTpDst, self).__init__(tp)
```

### Enqueue


```python
class OFPActionEnqueue(OFPAction):
    def __init__(self, port, queue_id):
        super(OFPActionEnqueue, self).__init__()
        self.port = port
        self.queue_id = queue_id
```



## Nicira Extensions

```python
class OFPVendor(MsgBase):
    def __init__(self, datapath):
        super(OFPVendor, self).__init__(datapath)
        self.data = None
        self.vendor = None

class NiciraHeader(OFPVendor):
    def __init__(self, datapath, subtype):
        super(NiciraHeader, self).__init__(datapath)
        self.vendor = ofproto_v1_0.NX_VENDOR_ID
        self.subtype = subtype

class NXTSetFlowFormat(NiciraHeader):
    def __init__(self, datapath, flow_format):
        super(NXTSetFlowFormat, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_FLOW_FORMAT)
        self.format = flow_format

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

class NXTRoleRequest(NiciraHeader):
    def __init__(self, datapath, role):
        super(NXTRoleRequest, self).__init__(
            datapath, ofproto_v1_0.NXT_ROLE_REQUEST)
        self.role = role

class NXTRoleReply(NiciraHeader):
    def __init__(self, datapath, role):
        super(NXTRoleReply, self).__init__(
            datapath, ofproto_v1_0.NXT_ROLE_REPLY)
        self.role = role

class NXTFlowModTableId(NiciraHeader):
    def __init__(self, datapath, set_):
        super(NXTFlowModTableId, self).__init__(
            datapath, ofproto_v1_0.NXT_FLOW_MOD_TABLE_ID)
        self.set = set_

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

class NXTSetPacketInFormat(NiciraHeader):
    def __init__(self, datapath, packet_in_format):
        super(NXTSetPacketInFormat, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_PACKET_IN_FORMAT)
        self.format = packet_in_format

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

class NXTFlowAge(NiciraHeader):
    def __init__(self, datapath):
        super(NXTFlowAge, self).__init__(
            datapath, ofproto_v1_0.NXT_FLOW_AGE)

class NXTSetAsyncConfig(NiciraHeader):
    def __init__(self, datapath, packet_in_mask, port_status_mask,
                 flow_removed_mask):
        super(NXTSetAsyncConfig, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_ASYNC_CONFIG)
        self.packet_in_mask = packet_in_mask
        self.port_status_mask = port_status_mask
        self.flow_removed_mask = flow_removed_mask

class NXTSetControllerId(NiciraHeader):
    def __init__(self, datapath, controller_id):
        super(NXTSetControllerId, self).__init__(
            datapath, ofproto_v1_0.NXT_SET_CONTROLLER_ID)
        self.controller_id = controller_id

class OFPVendorStatsReply(OFPStatsReply):
    def __init__(self, datapath):
        super(OFPVendorStatsReply, self).__init__(datapath)

class NXStatsReply(OFPStatsReply):
    _NX_STATS_TYPES = {}

class NXFlowStatsReply(NXStatsReply):
    def __init__(self, datapath):
        super(NXFlowStatsReply, self).__init__(datapath)

class OFPVendorStatsRequest(OFPStatsRequest):
    def __init__(self, datapath, flags, vendor, specific_data=None):
        super(OFPVendorStatsRequest, self).__init__(datapath, flags)
        self.vendor = vendor
        self.specific_data = specific_data

class NXStatsRequest(OFPVendorStatsRequest):
    def __init__(self, datapath, flags, subtype):
        super(NXStatsRequest, self).__init__(datapath, flags,
                                             ofproto_v1_0.NX_VENDOR_ID)
        self.subtype = subtype

class NXFlowStatsRequest(NXStatsRequest):
    def __init__(self, datapath, flags, out_port, match_len,
                 table_id):
        super(NXFlowStatsRequest, self).__init__(datapath, flags,
                                                 ofproto_v1_0.NXST_FLOW)
        self.out_port = out_port
        self.match_len = match_len
        self.table_id = table_id

class OFPActionVendor(OFPAction):
    def __init__(self, vendor):
        super(OFPActionVendor, self).__init__()
        self.vendor = vendor


class NXActionHeader(object):
    def __init__(self, subtype_, len_):
        self.type = ofproto_v1_0.OFPAT_VENDOR
        self.len = len_
        self.vendor = ofproto_v1_0.NX_VENDOR_ID
        self.subtype = subtype_

class NXActionResubmitBase(NXActionHeader):
    def __init__(self, subtype, in_port, table):
        assert subtype in (ofproto_v1_0.NXAST_RESUBMIT,
                           ofproto_v1_0.NXAST_RESUBMIT_TABLE)
        super(NXActionResubmitBase, self).__init__(
            subtype, ofproto_v1_0.NX_ACTION_RESUBMIT_SIZE)
        self.in_port = in_port
        self.table = table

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


class NXActionBundleBase(NXActionHeader):
    def __init__(self, subtype, algorithm, fields, basis, slave_type, n_slaves,
                 ofs_nbits, dst, slaves):
        _len = ofproto_v1_0.NX_ACTION_BUNDLE_SIZE + len(slaves) * 2
        _len += (_len % 8)
        super(NXActionBundleBase, self).__init__(subtype, _len)

        self.algorithm = algorithm
        self.fields = fields
        self.basis = basis
        self.slave_type = slave_type
        self.n_slaves = n_slaves
        self.ofs_nbits = ofs_nbits
        self.dst = dst
        self.slaves = slaves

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
