## Deliverable 1
![image](https://github.com/user-attachments/assets/cbd3bd89-8a3e-4c3a-9c58-57e523a84d0e)

## Deliverable 2
![image](https://github.com/user-attachments/assets/2a889570-5457-4605-b906-8eb99467c842)

## Deliverable 3
![image](https://github.com/user-attachments/assets/13ac3e94-a4c8-48e4-ace7-21ce2bc88a57)

## Deliverable 4
![image](https://github.com/user-attachments/assets/b7dac68d-6819-4b65-b714-c6202660eba9)

## Deliverable 5
![image](https://github.com/user-attachments/assets/e57fc4cc-15c6-4704-9752-f0058a84126d)

## Deliverable 6
Port forwarding: 

* `set nat destination rule <rule #> destination port 22`
* `set nat destination rule <rule #> inbound-interface <WAN-port>`
* `set nat destination rule <rule #> protocol tcp`
* `set nat destination rule <rule #> translation address 172.16.50.4`
* `set nat destination rule <rule #> translation port 22`

Changes to FW01:

```
rule 11 {
     action accept
     description "Allow incoming SSH from mgmt01 to DMZ"
     destination {
         address 172.16.50.4
         port 22
     }
     protocol tcp
     source {
         address 172.16.150.10
     }
```

To create passwordless user on linux and access user

1. Create user as normal 
    i. `adduser`
2. Create an rsa key
    i. `sshkeygen -t rsa`
3. Copy public key ID 
    i. `ssh-copy-id -i <public key location> <user created>@<jumpserveraddr>
4. SSH as normal (it will ask for the passcode for the key generated

Agent adding:
wazuh was already installed, so had to uninstall and reinstall

## Deliverable 7

This lab took a very long time, as troubleshooting, such as getting the firewall rules to allow SSH from jump to mgmt01 took up most of the time processing during the lab. I reached out to the professor when I was genuinely stuck and could not progress.