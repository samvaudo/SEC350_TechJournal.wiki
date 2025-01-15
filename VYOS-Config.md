To set Hostname:

* `configure`
* `set system host-name <name>`
* `commit`
* `save`

_From now on, all commands assume the "configure" mode, and end with a "commit --> save" line_

To modify network interface description:
* `set interfaces ethernet <interface ID> description <description>`

To set a gateway & name server:
* `set protocols static route 0.0.0.0/0 next-hop <gateway>`
* `set system name-server <name server>`

To set NAT
* `set nat source rule <id> description <description> `
* `set nat source rule <id> outbound-interface <interface ID>`
* `set nat source rule <id> source address <internal network>`
* `set nat source rule 10 translation address masquerade`

To set DNS
* `set service dns forwarding listen-address <port address>`
* `set service dns forwarding allow-from <internal network>`
* `set service dns forwarding system`