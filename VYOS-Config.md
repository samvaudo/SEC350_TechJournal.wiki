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



## Firewall Config

To set port names:
* `set zone-policy zone <set name> interface <interface id>`

To set firewall configs:
* `set firewall name <zone1 to zone2> <actions> <args>`
* Goes <action> <args> like a filesystem


To set firewall names to zones
* `set zone-policy zone <zone2> from <zone1> firewall name <zone1 to zone2>`

_From now on, zone1 is referred to as the outer network, and zone2 is referred to as the inner network_

To set each action to drop the packet if not accepted
* `set firewall name <zone1-to-zone2> default-action drop`
* `set firewall name <zone1-to-zone2> enable-default-log`

To allow traffic in to a certain destination
* `set firewall name <zone1-to-zone2> rule <rule #> action accept`
* `set firewall name <zone1-to-zone2> rule <rule #> description <description in quotes>`
* `set firewall name <zone1-to-zone2> rule <rule #> destination address <dest. IP>`
* `set firewall name <zone1-to-zone2> rule <rule #> destination port <dest. port>`
* `set firewall name <zone1-to-zone2> rule <rule #> protocol tcp`

To allow traffic from a certain source
* `set firewall name <zone1-to-zone2> rule <rule #> action accept`
* `set firewall name <zone1-to-zone2> rule <rule #> description <description in quotes>`
* `set firewall name <zone1-to-zone2> rule <rule #> source address <source. IP>`
* `set firewall name <zone1-to-zone2> rule <rule #> protocol tcp`

**Note:** Do not use the port function on firewalls. This makes it too restrictive and could cause issues.

To allow all established traffic out of a network
* `set firewall name <zone2-to-zone1> rule 1 action accept`
* `set firewall name <zone2-to-zone1> rule 1 state established enable`

To export all firewall settings
* `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"`
