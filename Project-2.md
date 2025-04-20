# INSTRUCTIONS

Firewall Modifications:

Edge

NAT Rule
```
set nat destination rule 30 inbound-interface eth0	
set nat destination rule 30 destination port 51820
set nat rule 30 protocol udp	
set nat rule 30 translation address 172.16.50.4	
set nat destination rule 30 translation port 51820
```

WAN-to-DMZ
```
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 destination port 51820
set firewall name WAN-to-DMZ rule 30 protocol udp
```

Static Route
```
set protocols route static 172.16.200.0/28 next-hop 172.16.150.3
```

FW-MGMT
```
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.11 
set firewall name LAN-to-MGMT rule 10 destination port 3389,3390
set firewall name LAN-to-MGMT rule 10 protocol tcp_udp 
set firewall name LAN-to-MGMT rule 10 source address 172.16.50.4
```



## Keys

### Jump Box:
* Private: SPzBmfRyI0k/wXyHiqf+xUkGqXQ4TxpwJnYHZGpZV3w=
* Public: fPs8jfSm4mLoWr3ylCrO+YtJVAhsi88zsv2bFeOPK0U=

## Traveler: 
* Private: WDOKucRtm/qcXQ5HAkOOGlvdiBLun129kNA7KeN0I1A=
* Public: Kv7N2mILFIuP/pA1WUuIXkoV9OJP9+mCSD7eHMtpr00=

