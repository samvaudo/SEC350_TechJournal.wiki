Requirements: 
* Accurate Hostnames
* All Linux boxes need sudo or admin user
* New ubuntu systems (nginx01-samuel and dhcp01-samuel) have host firewall disabled
* wks01-samuel and mgmt01-samuel need to navigate broader internet (browse google.com to validate) and navigate to nginx01-samuel web page
* mgmt01-samuel needs to ssh to nginx01-samuel
* nginx01-samuel and dhcp01-samuel need to have wazuh agents installed
* custom webpage for nginx01-samuel
* traveler01-samuel needs to access nginx01-samuel's webpage by going to edge01-samuel's WAN port
* traveler01-samuel needs to ssh to jump via key-based auth.
* dhcp01-samuel needs to serve a pool of dhcp addresses from .100 to .150
* wsk01-samuel needs to use DHCP addressing

Steps:

Edge:


Traveler:
* Set interface at 10.0.17.45

Nginx and DHCP:
* Nginx interface at DMZ 172.16.50.3/29
* DHCP interface at LAN 172.16.150.4
* Install Wazuh agent software via Jump (Acting as Wazuh) Dashboard > Agents > Add Agent

Nginx: 
* Run `sudo apt install isc-dhcp-server`
* In the `/etc/default/isc-dhcp-server`, add the main ethernet port to `INTERFACESv4`




When installing wazuh agent, nginx software, and dhcp install, open the firewall with:
* `set firewall <name> rule 999 action accept` TEMPORARY