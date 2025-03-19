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
* Follow the installs for [THIS CONFIG](https://github.com/samvaudo/SEC350_TechJournal/blob/main/fw01.config.week7.txt) , making sure that DMZ, LAN, and WAN are configured properly before following


Traveler:
* Set interface at 10.0.17.45

Nginx and DHCP:
* Nginx interface at DMZ 172.16.50.3/29
* DHCP interface at LAN 172.16.150.4
* Install Wazuh agent software via Jump (Acting as Wazuh) Dashboard > Agents > Add Agent

Nginx: 
* Run `sudo apt update` & `sudo apt install nginx`
* 
* Create a custom HTML website in `var/www/html`

DHCP:
* Run `sudo apt install isc-dhcp-server`
* In the `/etc/default/isc-dhcp-server`, add the main ethernet port to `INTERFACESv4`
* Conf file is located at `etc/dhcp/dhcpd.conf`. Use the following template (Sample addresses provided):
```
default-lease-time 600;
max-lease-time 7200;
option subnet-mask 255.255.255.0;
option broadcast-address 192.168.1.255;
option routers 192.168.1.254;
option domain-name-servers 192.168.1.1, 192.168.1.2;
option domain-name "mydomain.example";

subnet 192.168.1.0 netmask 255.255.255.0 {
range 192.168.1.10 192.168.1.100;
range 192.168.1.150 192.168.1.200;
} 
```
When installing wazuh agent, nginx software, and dhcp install, open the firewall with:
* `set firewall <name> rule 999 action accept` TEMPORARY

Go through each requirements one by one, and if one fails, check the firewall, then the system itself for any connection based errors. For install based errors, just check the system.