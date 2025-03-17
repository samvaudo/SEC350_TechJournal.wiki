## Deliverable 1
![image](https://github.com/user-attachments/assets/cbd3bd89-8a3e-4c3a-9c58-57e523a84d0e)

## Deliverable 2
![image](https://github.com/user-attachments/assets/2a889570-5457-4605-b906-8eb99467c842)

## Deliverable 3
![image](https://github.com/user-attachments/assets/13ac3e94-a4c8-48e4-ace7-21ce2bc88a57)

## Deliverable 4

## Deliverable 5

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
4. SSH as normal

## Deliverable 7
