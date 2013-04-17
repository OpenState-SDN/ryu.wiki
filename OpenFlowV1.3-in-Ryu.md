# OpenFlow V1.3 messages

***Work in progress***

## Controller-to-Switch Messages

Ryu application can send these messages to the switch.


### Handshake

The controller sends OFPFeatureRequest to the switch upon session establishment.  
OFPFeatureRequest message is handled by Ryu framework, so Ryu application does not need to process it typically.

**OFPFeaturesRequest**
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

**OFPSwitchFeatures**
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
<td rowspan=2>capabilities</td>
<td>Bitmap of supported features</td>
</tr>
<tr>
<td>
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
<td>reserved</td>
<td>N/A</td>
</table>

For more details, see section of A.3.1 of the OpenFlow spec.


Example:
```python
    def send_features_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPFeaturesRequest(datapath)
        datapath.send_msg(req)
```


### Switch Configuration

The controller sends OFPSetConfig to set configuration parameters, and sends
OFPGetConfigRequest to query configuration parameters in the switch.

**OFPSetConfig**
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
<td rowspan=2>flags</td>
<td>One of the following configuration flags</td>
</tr>
<tr>
<td>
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

**OFPGetConfigRequest**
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

**OFPGetConfigReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>

<tr>
<td rowspan=2>flags</td>
<td>One of the following configuration flags</td>
</tr>
<tr>
<td>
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

For more details, see section of A.3.2 of the OpenFlow spec.

Example:
```python
    def send_set_config(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPSetConfig(datapath, ofp.OFPC_FRAG_NORMAL, 256)
        datapath.send_msg(req)

    def send_get_config_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPGetConfigRequest(datapath)
        datapath.send_msg(req)
```


### Flow Table Configuration

The controller sends OFPTableMod to configure table state in the switch.

**OFPTableMod**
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
<td rowspan=2>config</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPTC_DEPRECATED_MASK = 3
</td>
</tr>
</table>

For more details, see section of A.3.3 of the OpenFlow spec.


### Modify State Messages

#### Modify Flow Entry Message

The controller sends OFPFlowMod to modify the flow table.

**OFPFlowMod**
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
<td>cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match when the command is OFPFC_MODIFY* or OFPFC_DELETE*</td>
</tr>

<tr>
<td>table_id</td>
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
<td rowspan=2>flags</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPFF_SEND_FLOW_REM <br>
OFPFF_CHECK_OVERLAP <br>
OFPFF_RESET_COUNTS <br>
OFPFF_NO_PKT_COUNTS <br>
OFPFF_NO_BYT_COUNTS
</td>
</tr>

<tr>
<td>instructions</td>
<td>An array of <code>OFPInstruction*</code></td>
</tr>
</table>

For more details, see section of A.3.4.1 of the OpenFlow spec.


#### Modify Group Entry Message

The controller sends OFPGroupMod to modify the group table.

**OFPGroupMod**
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

For more details, see section of A.3.4.2 of the OpenFlow spec.


#### Port Modification Message

The controller sends OFPPortMod to modify the behavior of the physical port.

**OFPPortMod**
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
<td rowspan=2>config</td>
<td>Bitmap of configuration flags</td>
</tr>
<tr>
<td>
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
<td rowspan=2>advertise</td>
<td>Bitmap of the following flags</td>
</tr>
<tr>
<td>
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

For more details, see section of A.3.4.3 of the OpenFlow spec.


### Multipart Messages

#### Description Statistics

The controller uses OFPDescStatsRequest to query description of the OpenFlow
switch.

**OFPDescStatsRequest**
```python
class OFPDescStatsRequest(OFPStatsRequest):
    def __init__(self, datapath):
        super(OFPDescStatsRequest, self).__init__(datapath,
                                                  ofproto_v1_2.OFPST_DESC)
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

**OFPDescStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPDescStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.1 of the OpenFlow spec.

Example:
```python
    def send_desc_stats_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPDescStatsRequest(datapath, 0)
        datapath.send_msg(req)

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


#### Individual Flow Statistics

The controller uses OFPFlowStatsRequest to query individual flow statistics.

**OFPFlowStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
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
<td>out_group</td>
<td>Require matching entries to include this as an output group</td>
</tr>

<tr>
<td>cookie</td>
<td>Require matching entries to contain this cookie value</td>
</tr>

<tr>
<td>cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match</td>
</tr>
</table>

**OFPFlowStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPFlowStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.2 of the OpenFlow spec.


#### Aggregate Flow Statistics

The controller uses OFPFlowStatsRequest to query aggregate flow statistics.

**OFPAggregateStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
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
<td>out_group</td>
<td>Require matching entries to include this as an output group</td>
</tr>

<tr>
<td>cookie</td>
<td>Require matching entries to contain this cookie value</td>
</tr>

<tr>
<td>cookie_mask</td>
<td>Mask used to restrict the cookie bits that must match</td>
</tr>
</table>

**OFPAggregateStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPAggregateStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.3 of the OpenFlow spec.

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


#### Table Statistics

The controller uses OFPTableStatsRequest to query flow table statistics.

**OFPTableStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

**OFPTableStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPTableStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.4 of the OpenFlow spec.

Example:
```python
    def send_table_stats_request(self, datapath):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPTableStatsRequest(datapath, 0)
        datapath.send_msg(req)
```


#### Table Features

The controller uses OFPTableFeaturesStatsRequest to query information about physical
port.

**OFPTableFeaturesStatsRequest**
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

**OFPTableFeaturesStatsReply**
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


#### Port Statistics

The controller uses OFPPortStatsRequest to query information about physical
port.

**OFPPortStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>port_no</td>
<td>Port number to read</td>
</tr>
</table>

**OFPPortStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPPortStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.6 of the OpenFlow spec.


#### Port Description

The controller uses OFPQueueStatsRequest to query description of all the ports.

**OFPPortDescStatsRequest**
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

**OFPPortDescStatsReply**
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


#### Queue Statistics

The controller uses OFPQueueStatsRequest to query statistics of one or more
ports.

**OFPQueueStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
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

**OFPQueueStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPQueueStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.8 of the OpenFlow spec.


#### Group Statistics

The controller uses OFPGroupStatsRequest to query statistics of one or more
groups.

**OFPGroupStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>

<tr>
<td>group_id</td>
<td>ID of group to read. All groups if <code>OFPG_ALL</code></td>
</tr>
</tr>
</table>

**OFPGroupStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.9 of the OpenFlow spec.


#### Group Description

The controller uses OFPGroupStatsRequest to list the set of groups on a switch.

**OFPGroupDescStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

**OFPGroupDescStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupDescStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.10 of the OpenFlow spec.


#### Group Features

The controller uses OFPGroupFeaturesStatsRequest to list the capabilities of
groups on a switch.

**OFPGroupFeaturesStatsRequest**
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
<td>flags</td>
<td>Zero or <code>OFPMPF_REQ_MORE</code></td>
</tr>
</table>

**OFPGroupFeaturesStatsReply**
<table>
<tr>
<th>attribute</th><th>description</th>
</tr>
<tr>
<td>body</td>
<td>Instance of <code>OFPGroupFeaturesStats</code></td>
</tr>
</table>

For more details, see section of A.3.5.11 of the OpenFlow spec.


#### Meter Statistics

The controller uses OFPMeterStatsRequest to query statistics for one or more meters.

**OFPMeterStatsRequest**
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

**OFPMeterStatsReply**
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


#### Meter Configuration Statistics

The controller uses OFPMeterConfigStatsRequest to query configuration for one or more meters.

**OFPMeterConfigStatsRequest**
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

**OFPMeterConfigStatsReply**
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


#### Meter Features Statistics

The controller uses OFPMeterFeaturesStatsRequest to query the set of features of
the metering subsystem.

**OFPMeterFeaturesStatsRequest**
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

**OFPMeterFeaturesStatsReply**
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


### Queue Configuration Messages

The controller uses OFPQueueGetConfigRequest to query the switch for
configured queues on a port.

**OFPQueueGetConfigRequest**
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

**OFPQueueGetConfigReply**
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

For more details, see section of A.3.4 of the OpenFlow spec.

Example:
```python
    def send_queue_get_config_request(self, datapath, port):
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPQueueGetConfigRequest(datapath, port.port_no)    
        datapath.send_msg(req)

    @set_ev_cls(ofp_event.EventOFPQueueGetConfigReply, MAIN_DISPATCHER)
    def queue_get_config_reply_handler(self, ev):
        msg = ev.msg

        self.logger.debug('OFPQueueGetConfigReply received: port=%s queues=%s',
                          msg.port, msg.queues)
```


### Packet-Out Message

The controller uses OFPPacketOut to send a packet out through the switch.

**OFPPacketOut**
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
<td>in_port</td>
<td>Packet's input port or <code>OFPP_CONTROLLER</code></td>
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


### Barrier Message

The switch responds to OFPBarrierRequest with OFPBarrierReply with the xid of
the request, when a processing of all previously received messages was
finished.

**OFPBarrierRequest**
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

**OFPBarrierReply**

This class has no special attribute.

Example:
```python
    def send_barrier_request(self, datapath):
        ofp = datapath.ofproto
        ofp_parser = datapath.ofproto_parser

        req = ofp_parser.OFPBarrierRequest(datapath)
        datapath.send_msg(req)

    @set_ev_cls(ofp_event.EventOFPBarrierReply, MAIN_DISPATCHER)
    def barrier_reply_handler(self, ev):
        self.logger.debug('OFPBarrierReply received')
```


### Role Request Message

The controller sends OFPRoleRequest to change its role.

**OFPRoleRequest**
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

**OFPRoleReply**

This class has no special attribute.

For more details, see section of A.3.9 of the OpenFlow spec.


### Set Asynchronous Configuration Message

The controller sends OFPSetAsync to set the asynchronous messages that it wants to receive
on a given OpenFlow channel, sends OFPGetAsyncRequest to query the asynchronous configuration.

**OFPSetAsync**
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

**OFPGetAsyncRequest**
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

**OFPGetAsyncReply*:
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



## Asynchronous Messages

These messages are sent from the switch, and Ryu application can handle
these as an event.


### Packet-In Message

The switch sends the packet that received to the controller by OFPPacketIn.

**OFPPacketIn**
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
<td rowspan=2>reason</td>
<td>Reason packet is being sent</td>
</tr>
<tr>
<td>
OFPR_NO_MATCH <br>
OFPR_ACTION <br>
OFPR_INVALID_TTL
</td>
</tr>

<tr>
<td>table_id</td>
<td>ID of the table that was looked up</td>
</tr>

<tr>
<td>match</td>
<td>Instance of <code>OFPMatch</code></td>
</tr>

<tr>
<td>data</td>
<td>Ethernet frame</td>
</tr>
</table>

For more details, see section of A.4.1 of the OpenFlow spec.


### Flow Removed Message

When flows time out, the switch notifies controller with OFPFlowRemoved.

**OFPFlowRemoved**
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
<td rowspan=2>reason</td>
<td>One of the following values</td>
</tr>
<tr>
<td>
OFPRR_IDLE_TIMEOUT <br>
OFPRR_HARD_TIMEOUT <br>
OFPRR_DELETE <br>
OFPRR_GROUP_DELETE <br>
</td>
</tr>

<tr>
<td>table_id</td>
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
<td>hard_timeout</td>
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

For more details, see section of A.4.2 of the OpenFlow spec.


### Port Status Message

The switch notifies controller of change of physical ports.

**OFPPortStatus**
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
<td>An instance of <code>OFPPort</code></td>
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


### Error Message

The switch notifies controller of problems by OFPErrorMsg.

**OFPErrorMsg**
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


Types and codes are defined in `ryu.ofproto.ofproto_v1_3`.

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
<td>OFPET_BAD_REQUEST</td>
<td>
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
<td>OFPET_BAD_ACTION</td>
<td>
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
<td>OFPET_BAD_INSTRUCTION</td>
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
<td>OFPET_BAD_MATCH</td>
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
<td>OFPET_FLOW_MOD_FAILED</td>
<td>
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
<td>OFPET_GROUP_MOD_FAILED</td>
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
<td>OFPET_PORT_MOD_FAILED</td>
<td>
OFPPMFC_BAD_PORT <br>
OFPPMFC_BAD_HW_ADDR <br>
OFPPMFC_BAD_CONFIG <br>
OFPPMFC_BAD_ADVERTISE <br>
OFPPMFC_EPERM
</td>
</tr>

<tr>
<td>OFPET_TABLE_MOD_FAILED</td>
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
<td>OFPET_SWITCH_CONFIG_FAILED</td>
<td>
OFPSCFC_BAD_FLAGS <br>
OFPSCFC_BAD_LEN <br>
OFPQCFC_EPERM
</td>
</tr>

<tr>
<td>OFPET_ROLE_REQUEST_FAILED</td>
<td>
OFPRRFC_STALE <br>
OFPRRFC_UNSUP <br>
OFPRRFC_BAD_ROLE
</td>
</tr>

<tr>
<td>OFPET_METER_MOD_FAILED</td>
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
<td>OFPET_TABLE_FEATURES_FAILED</td>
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
<td>OFPET_EXPERIMENTER</td>
<td>N/A</td>
</tr>
</table>

For more details, see section of A.4.4 of the OpenFlow spec.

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



## Symmetric Messages

Symmetric messages are sent from both of the switch and the controller.
Ryu application can handle them as an event, and also send them to the switch.


### Hello

OFPHello is exchanged between the switch and controller upon connection
startup.  
OFPHello message is handled by Ryu framework, so Ryu application does not need to process it typically.

**OFPHello**

This class has no special attribute.

Example:
```python
    @set_ev_cls(ofp_event.EventOFPHello, HANDSHAKE_DISPATCHER)
    def hello_handler(self, ev):
        self.logger.debug('OFPHello received: OF version=0x%02x', msg.version)
```


### Echo Request

OFPEchoRequest is sent to request an echo reply.  
OFPEchoRequest message is handled by Ryu framework, so Ryu application does not 
need to process it typically.

**OFPEchoRequest**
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


### Echo Reply

When OFPEchoRequest is received, you must return OFPEchoReply.

**OFPEchoReply**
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


### Experimenter

This is an experimenter extension message.

**OFPExperimenter**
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

For more details, see section of A.5.4 of the OpenFlow spec.



## OpenFlow Matchs

OpenFlow Match structure is defined in
`ryu.ofproto.ofproto_v1_3_parser.OFPMatch`.

```python
class OFPMatch(object):                                                         
    def __init__(self):                                                         
        super(OFPMatch, self).__init__()                                        
        self.wc = FlowWildcards()                                               
        self.flow = Flow()                                                      
        self.fields = []                                                        
```


<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>

<tr>
<td>set_in_port(self, port)</td>
<td>Switch input port</td>
</tr>

<tr>
<td>set_in_phy_port(self, phy_port)</td>
<td>Switch physical input port</td>
</tr>

<tr>
<td>set_metadata(self, metadata)</td>
<td>Metadata passed between tables</td>
</tr>

<tr>
<td>set_metadata_masked(self, metadata, mask)</td>
<td>Metadata and its mask</td>
</tr>

<tr>
<td>set_dl_dst(self, dl_dst)</td>
<td>Ethernet destination address</td>
</tr>

<tr>
<td>set_dl_dst_masked(self, dl_dst, mask)</td>
<td>Ethernet destination address and its mask</td>
</tr>

<tr>
<td>set_dl_src(self, dl_src)</td>
<td>Ethernet source address</td>
<td>

<tr>
<td>set_dl_src_masked(self, dl_src, mask)</td>
<td>Ethernet source address and its mask</td>
</tr>

<tr>
<td>set_dl_type(self, dl_type)</td>
<td>Ethernet frame type</td>
</tr>

<tr>
<td>set_vlan_vid(self, vid)</td>
<td>VLAN ID</td>
</tr>

<tr>
<td>set_vlan_vid_masked(self, vid, mask)</td>
<td>VLAN ID and its mask</td>
</tr>

<tr>
<td>set_vlan_pcp(self, pcp)</td>
<td>VLAN priority</td>
</tr>

<tr>
<td>set_ip_dscp(self, ip_dscp)</td>
<td>IP DSCP (6 bits in ToS field)</td>
</tr>

<tr>
<td>set_ip_ecn(self, ip_ecn)</td>
<td>IP ECN (2 bits in ToS field)</td>
</tr>

<tr>
<td>set_ip_proto(self, ip_proto)</td>
<td>IP protocol</td>
</tr>

<tr>
<td>set_ipv4_src(self, ipv4_src)</td>
<td>IPv4 source address</td>
</tr>

<tr>
<td>set_ipv4_src_masked(self, ipv4_src, mask)</td>
<td>IPv4 source address and its mask</td>
</tr>

<tr>
<td>set_ipv4_dst(self, ipv4_dst)</td>
<td>IPv4 destination address</td>
</tr>

<tr>
<td>set_ipv4_dst_masked(self, ipv4_dst, mask)</td>
<td>IPv4 destination address and its mask</td>
</tr>

<tr>
<td>set_tcp_src(self, tcp_src)</td>
<td>TCP source port</td>
</tr>

<tr>
<td>set_tcp_dst(self, tcp_dst)</td>
<td>TCP destination port</td>
</tr>

<tr>
<td>set_udp_src(self, udp_src)</td>
<td>UDP source port</td>
</tr>

<tr>
<td>set_udp_dst(self, udp_dst)</td>
<td>UDP destination port</td>
</tr>

<tr>
<td>set_sctp_src(self, sctp_src)</td>
<td>SCTP source port</td>
</tr>

<tr>
<td>set_sctp_dst(self, sctp_dst)</td>
<td>SCTP destination port</td>
</tr>

<tr>
<td>set_icmpv4_type(self, icmpv4_type)</td>
<td>ICMP type</td>
</tr>

<tr>
<td>set_icmpv4_code(self, icmpv4_code)</td>
<td>ICMP code</td>
</tr>

<tr>
<td>set_arp_opcode(self, arp_op)</td>
<td>ARP opcode</td>
</tr>

<tr>
<td>set_arp_spa(self, arp_spa)</td>
<td>ARP source IPv4 address</td>
</tr>

<tr>
<td>set_arp_spa_masked(self, arp_spa, mask)</td>
<td>ARP source IPv4 address and its mask</td>
</tr>

<tr>
<td>set_arp_tpa(self, arp_tpa)</td>
<td>ARP target IPv4 address</td>
</tr>

<tr>
<td>set_arp_tpa_masked(self, arp_tpa, mask):
<td>ARP target IPv4 address and its mask</td>
</tr>

<tr>
<td>set_arp_sha(self, arp_sha)</td>
<td>ARP source hardware address</td>
</tr>

<tr>
<td>set_arp_sha_masked(self, arp_sha, mask)</td>
<td>ARP source hardware address and its mask</td>
</tr>

<tr>
<td>set_arp_tha(self, arp_tha)</td>
<td>ARP target hardware address</td>
</tr>

<tr>
<td>set_arp_tha_masked(self, arp_tha, mask)</td>
<td>ARP target hardware address and its mask</td>
</tr>

<tr>
<td>set_ipv6_src(self, src)</td>
<td>IPv6 source address</td>
<tr>

<tr>
<td>set_ipv6_src_masked(self, src, mask)</td>
<td>IPv6 source address and its mask</td>
</tr>

<tr>
<td>set_ipv6_dst(self, dst)</td>
<td>IPv6 destination address</td>
</tr>

<tr>
<td>set_ipv6_dst_masked(self, dst, mask)</td>
<td>IPv6 destination address and its mask</td>
</tr>

<tr>
<td>set_ipv6_flabel(self, flabel)</td>
<td>IPv6 Flow Label</td>
</tr>

<tr>
<td>set_ipv6_flabel_masked(self, flabel, mask)</td>
<td>IPv6 Flow Label and its mask</td>
</tr>

<tr>
<td>set_icmpv6_type(self, icmpv6_type)</td>
<td>ICMPv6 type</td>
</tr>

<tr>
<td>set_icmpv6_code(self, icmpv6_code)</td>
<td>ICMPv6 code</td>
</tr>

<tr>
<td>set_ipv6_nd_target(self, target)</td>
<td>Target address for ND</td>
</tr>

<tr>
<td>set_ipv6_nd_sll(self, ipv6_nd_sll)</td>
<td>Source link-layer for ND</td>
</tr>

<tr>
<td>set_ipv6_nd_tll(self, ipv6_nd_tll)</td>
<td>Target link-layer for ND</td>
</tr>

<tr>
<td>set_mpls_label(self, mpls_label)</td>
<td>MPLS label</td>
</tr>

<tr>
<td>set_mpls_tc(self, mpls_tc)</td>
<td>MPLS TC</td>
</tr>

<tr>
<td>set_mpls_bos(self, bos)</td>
<td>MPLS BoS bit</td>
</tr>

<tr>
<td>set_pbb_isid(self, isid)</td>
<td>PBB I-SID</td>
</tr>

<tr>
<td>set_pbb_isid_masked(self, isid, mask)</td>
<td>PBB I-SID and its mask</td>
</tr>

<tr>
<td>set_tunnel_id(self, tunnel_id)</td>
<td>Logical Port Metadata</td>
</tr>

<tr>
<td>set_tunnel_id_masked(self, tunnel_id, mask)</td>
<td>Logical Port Metadata and its mask</td>
</tr>

<tr>
<td>set_ipv6_exthdr(self, hdr)</td>
<td>IPv6 Extension Header pseudo-field</td>
</tr>

<tr>
<td>set_ipv6_exthdr_masked(self, hdr, mask)</td>
<td>IPv6 Extension Header pseudo-field and its mask</td>
</tr>
</table>

For more details, see section of A.2.3.7 of the OpenFlow spec.



## OpenFlow Instructions and Actions

OpenFlow Instructions and Actions are defined in
`ryu.ofproto.ofproto_v1_3_parser`.


### OFPInstructionGotoTable

This instruction indicates the next table in the processing pipeline.

```python
class OFPInstructionGotoTable(object):
    def __init__(self, table_id):
        super(OFPInstructionGotoTable, self).__init__()
        self.type = ofproto_v1_3.OFPIT_GOTO_TABLE
        self.len = ofproto_v1_3.OFP_INSTRUCTION_GOTO_TABLE_SIZE
        self.table_id = table_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>table_id</td>
<td>Next table</td>
</tr>
</table>


### OFPInstructionWriteMetadata

This instruction writes the masked metadata value into the metadata field.

```python
class OFPInstructionWriteMetadata(object):
    def __init__(self, metadata, metadata_mask):
        super(OFPInstructionWriteMetadata, self).__init__()
        self.type = ofproto_v1_3.OFPIT_WRITE_METADATA
        self.len = ofproto_v1_3.OFP_INSTRUCTION_WRITE_METADATA_SIZE
        self.metadata = metadata
        self.metadata_mask = metadata_mask
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>metadata</td>
<td>Metadata value to write</td>
</tr>
<tr>
<td>metadata_mask</td>
<td>Metadata write bitmask</td>
</tr>
</table>


### OFPInstructionAction

This instruction writes/applies/clears the actions.

```python
class OFPInstructionActions(object):
    def __init__(self, type_, actions=None):
        super(OFPInstructionActions, self).__init__()
        self.type = type_
        self.actions = actions
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>

<tr>
<td rowspan=2>type_</td>
<td>One of following values</td>
</tr>
<tr>
<td>
OFPIT_WRITE_ACTIONS <br>
OFPIT_APPLY_ACTIONS <br>
OFPIT_CLEAR_ACTIONS
</td>
</tr>

<tr>
<td>actions</td>
<td>An array of OpenFlow action class</td>
</tr>
</table>


### OFPActionOutput

This action indicates output a packet to the switch port.

```python
class OFPActionOutput(OFPAction):
    def __init__(self, port, max_len):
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


### OFPActionGroup

This action indicates the group used to process this packet.

```python
class OFPActionGroup(OFPAction):
    def __init__(self, group_id):
        super(OFPActionGroup, self).__init__()
        self.group_id = group_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>group_id</td>
<td>Group identifier</td>
</tr>
</table>


### OFPActionSetQueue

This action sets the queue id that will be used to map a flow to an
already-configured queueu on a port.

```python
class OFPActionSetQueue(OFPAction):
    def __init__(self, queue_id):
        super(OFPActionSetQueue, self).__init__()
        self.queue_id = queue_id
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>queue_id</td>
<td>Queue id for the packets</td>
</tr>
</table>


### OFPActionSetMplsTtl

This action sets the MPLS TTL.

```python
class OFPActionSetMplsTtl(OFPAction):
    def __init__(self, mpls_ttl):
        super(OFPActionSetMplsTtl, self).__init__()
        self.mpls_ttl = mpls_ttl
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>mpls_ttl</td>
<td>MPLS TTL</td>
</tr>
</table>


### OFPActionDecMplsTtl

This action decrements the MPLS TTL.

```python
class OFPActionDecMplsTtl(OFPAction):
    def __init__(self):
        super(OFPActionDecMplsTtl, self).__init__()
```


### OFPActionSetNwTtl

This action sets the IP TTL.

```python
class OFPActionSetNwTtl(OFPAction):
    def __init__(self, nw_ttl):
        super(OFPActionSetNwTtl, self).__init__()
        self.nw_ttl = nw_ttl
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>nw_ttl</td>
<td>IP TTL</td>
</tr>
</table>


### OFPActionDecNwTtl

This action decrements the IP TTL.

```python
class OFPActionDecNwTtl(OFPAction):
    def __init__(self):
        super(OFPActionDecNwTtl, self).__init__()
```


### OFPActionCopyTtlOut

This action copies the TTL from the next-to-outermost header with TTL to
the outermost header with TTL.

```python
class OFPActionCopyTtlOut(OFPAction):
    def __init__(self):
        super(OFPActionCopyTtlOut, self).__init__()
```


### OFPActionCopyTtlIn

This action copies the TTL from the outermost header with TTL to 
the next-to-outermost header with TTL.

```python
class OFPActionCopyTtlIn(OFPAction):
    def __init__(self):
        super(OFPActionCopyTtlIn, self).__init__()
```


### OFPActionPushVlan

This action pushes a new VLAN tag to the packet.

```python
class OFPActionPushVlan(OFPAction):
    def __init__(self, ethertype):
        super(OFPActionPushVlan, self).__init__()
        self.ethertype = ethertype
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>ethertype</td>
<td>Ethertype</td>
</tr>
</table>


### OFPActionPushMpls

This action pushes a new MPLS header to the packet.

```python
class OFPActionPushMpls(OFPAction):
    def __init__(self, ethertype):
        super(OFPActionPushMpls, self).__init__()
        self.ethertype = ethertype
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>ethertype</td>
<td>Ethertype</td>
</tr>
</table>


### OFPActionPopVlan

This action pops the outermost VLAN tag from the packet.

```python
class OFPActionPopVlan(OFPAction):
    def __init__(self):
        super(OFPActionPopVlan, self).__init__()
```


### OFPActionPopMpls

This action pops the MPLS header from the packet.

```python
class OFPActionPopMpls(OFPAction):
    def __init__(self, ethertype):
        super(OFPActionPopMpls, self).__init__()
        self.ethertype = ethertype
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>ethertype</td>
<td>Ethertype of the payload</td>
</tr>
</table>


### OFPActionSetField

This action modifies a header field in the packet.

```python
class OFPActionSetField(OFPAction):
    def __init__(self, field):
        super(OFPActionSetField, self).__init__()
        self.field = field
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>field</td>
<td>Instance of <code>OFPMatchField</code></td>
</tr>
</table>


### OFPActionExperimenter

This action is an extensible action for the experimenter.

```python
class OFPActionExperimenter(OFPAction):
    def __init__(self, experimenter):
        super(OFPActionExperimenter, self).__init__()
        self.experimenter = experimenter
```

<table>
<tr>
<th>parameter</th><th>description</th>
</tr>
<tr>
<td>experimenter</td>
<td>Experimenter ID</td>
</tr>
</table>
