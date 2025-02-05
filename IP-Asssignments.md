## Networking image
![Networking image](https://github.com/user-attachments/assets/54a657a9-f1c8-4cb4-b2f0-7cf57393a8b1)


## fw01,edge01
* WAN/24: 10.0.17.145
* DMZ/29: 172.16.50.2
* LAN/24: 172.16.150.2

## web01,nginx
* DMZ/29: 172.16.50.3

## log01
* DMZ/29: 172.16.50.5

## jump
* DMZ/29: 172.16.50.4

## rw01,traveler
* WAN/24: 10.0.17.45

## wks01
* LAN/24: 172.16.150.50

## fw-mgmt
* LAN/24: 172.16.150.3
* MGMT/28: 172.16.200.2

## mgmt01(linux)
* LAN/24: 172.16.150.10

## wazuh(mgmt)
* MGMT/28: 172.16.200.10

## mgmt02(windows)
* MGMT/28: 172.16.200.11

## ca
* MGMT/28: 172.16.200.12

