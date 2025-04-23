Submitted by help from Derek Johnson & Timothy Price

INSTRUCTIONS: 

Firewalls

Edge:

Make sure the static route is set as so:
```
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
```
This should have been written already, but this enables communication between LAN and MGMT

fw-mgmt:

Make sure the static route is set as so:
```
set protocols static route 172.16.150.0/24 next-hop 172.16.150.2
```
This enables communication back to LAN from MGMT

Firewall rules for fw-mgmt:

Make sure the LAN-to-MGMT firewall has the following rules
```
set firewall name LAN-to-MGMT rule 30 action accept
set firewall name LAN-to-MGMT rule 30 description "Allow rdp from LAN to MGMT"
set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 30 destination port 3389, 3390
set firewall name LAN-to-MGMT rule 30 protocol tcp
set firewall name LAN-to-MGMT rule 30 source address 172.16.150.0/24
```
This enables RDP between LAN and MGMT02

```
set firewall name LAN-to-MGMT rule 40 action accept
set firewall name LAN-to-MGMT rule 40 description "Windows AD"
set firewall name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 40 destination port 53,88,135,137-138,389,445,464,636,3268-3269,49152-65535
set firewall name LAN-to-MGMT rule 40 protocol tcp_udp
```
This enables all possible incoming communication ports used with Windows AD to MGMT02

```
set firewall name MGMT-to-LAN rule 30 action accept
set firewall name MGMT-to-LAN rule 30 description "Windows AD"
set firewall name MGMT-to-LAN rule 30 protocol tcp_udp
set firewall name MGMT-to-LAN rule 30 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 30 source port 53,88,135,137-138,389,445,464,636,3268-3269,49152-65535
```
This enables outgoing communication ports used with Windows AD

We used the following installation guide for AD service installation to set up a forest.

[https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)

Confirm the domain addition by opening this window below:
![unnamed](https://github.com/user-attachments/assets/899c348a-415f-43e2-b891-3c169d55f455)



