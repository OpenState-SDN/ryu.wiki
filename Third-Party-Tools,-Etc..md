# Third-Party Tools, Etc.

## Firewall App

Firewall App is an OpneFlow based firewall. This Ryu App makes an OpenFlow
switch work as a firewall.  
This firewall works as a packet filter for incoming traffic into the switch.

### Invoking

Firewall App can start by the following command.

```shell
$ PYTHONPATH=. ./ryu/cmd/manager --verbose --wsapi-host=<HOST> --wsapi-port=<PORT> ryu/app/rest_firewall.py
```
When wsapi-host / wsapi-port option is omitted, the REST API listen to "localhost:8080".

You can control the firewall by following REST API.

### REST API

- Get status of all firewall switches

    GET /firewall/module/status

```shell
$ curl http://localhost:8080/firewall/module/status
{"switch_id: 0000000000000001": {"status": "disable"}}
```

- Set enable the firewall switches

    PUT /firewall/module/enable/{switch-id}

    {switch-id} is 'all' or switchID

```shell
$ curl -X PUT http://localhost:8080/firewall/module/enable/0000000000000001
{"switch_id: 0000000000000001": {"result": "success", "details": "firewall running."}}
$ curl http://localhost:8080/firewall/module/status
{"switch_id: 0000000000000001": {"status": "enable"}}
```

- Set disable the firewall switches

    PUT /firewall/module/disable/{switch-id}

    {switch-id} is 'all' or switchID

```shell
$ curl -X PUT http://localhost:8080/firewall/module/disable/0000000000000001
{"switch_id: 0000000000000001": {"result": "success", "details": "firewall stopped."}}
$ curl http://localhost:8080/firewall/module/status
{"switch_id: 0000000000000001": {"status": "disable"}}
```

- Get rules of the firewall switches

    GET /firewall/rules/{switch-id}

    {switch-id} is 'all' or switchID

```shell
$ curl http://localhost:8080/firewall/rules/all
{"switch_id: 0000000000000001": {}}
```

- Set a rule to the firewall switches

    POST /firewall/rules/{switch-id}

    {switch-id} is 'all' or switchID

```shell
$ curl -X PUT http://localhost:8080/firewall/module/enable/0000000000000001
{"switch_id: 0000000000000001": {"result": "success", "details": "firewall running."}}
$ curl -X POST http://localhost:8080/firewall/rules/0000000000000001 \
-d '{"priority":10, "in_port":"1", "dl_type":"IPv4", "nw_proto":"ICMP", "nw_dst":"10.0.0.2", "actions":"ALLOW"}'
{"switch_id: 0000000000000001": {"result": "success", "details": "Rule added. : rule_id=1"}}
$ curl http://localhost:8080/firewall/rules/all
{"switch_id: 0000000000000001": {"rule_id: 1": {"priority": 10, "dl_type": "IPv4", "nw_proto": "ICMP", "actions": "ALLOW", "nw_dst": "10.0.0.2", "in_port": 1}}}
```

<table>
<tr>
<th>Key</th>
<th>Description</th>
</tr>

<tr>
<td>priority</td>
<td>Priority of a flow entry for the firewall rule</td>
</tr>

<tr>
<td>in_port</td>
<td>Input port to match with the rule</td>
</tr>

<tr>
<td>src_mac</td>
<td>Source MAC address</td>
</tr>

<tr>
<td>dl_dst</td>
<td>Destination MAC address</td>
</tr>

<tr>
<td>dl_type</td>
<td>Ethernet frame type <br>
ARP <br>
IPv4
</td>
</tr>

<tr>
<td>nw_src</td>
<td>Source IP address</td>
</tr>

<tr>
<td>nw_dst</td>
<td>Destination IP address</td>
</tr>

<tr>
<td>tp_src</td>
<td>Source Port number</td>
</tr>

<tr>
<td>tp_dst</td>
<td>Destination Port number</td>
</tr>

<tr>
<td>nw_proto</td>
<td>IP Protocol <br>
TCP <br>
UDP <br>
ICMP
</td>
</tr>

<tr>
<td>actions</td>
<td>Firewall action <br>
ALLOW <br>
DENY
</td>
</tr>

</table>

- Delete a rule of the firewall switches from ruleID

    DELETE /firewall/rules/{switch-id}

    {switch-id} is 'all' or switchID

```shell
$ curl -X DELETE http://localhost:8080/firewall/rules/0000000000000001 \
-d '{"rule_id": 1}'
{"switch_id: 0000000000000001": {"result": "success", "details": "Rule deleted. : ruleID=1,"}}
$ curl http://localhost:8080/firewall/rules/all
{"switch_id: 0000000000000001": {}}
```

<table>
<tr>
<th>Key</th>
<th>Description</th>
</tr>

<tr>
<td>rule_id</td>
<td>ID of the rule to be deleted</td>
</tr>

</table>
