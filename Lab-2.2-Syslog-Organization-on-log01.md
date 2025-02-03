## Deliverable 1
![image](https://github.com/user-attachments/assets/d21bd553-a53b-43c6-a342-0cb811216830)

## Deliverable 2
![image](https://github.com/user-attachments/assets/ab836383-9418-4054-b5c6-6a9697363096)

## Deliverable 3
![image](https://github.com/user-attachments/assets/e99d11a2-ae14-48da-a750-f833ee82cdfa)

## Deliverable 4
![image](https://github.com/user-attachments/assets/6679d865-4c82-4ef5-978e-d9eaab5f37e0)

## Deliverable 5

How to reset vyos password:

* `configure`
* `set system login user <username> authentication plaintext-password <new_password>`
* `commit`
* `save`

How to log authpriv messages on linux systems

* Go to `/etc/rsyslog.d/`
* There should be a `.conf` file there. add the following
    * `authpriv.* <destination, whether that be a local file or another system>

How to forward authentication events from a vyos system to a remote rsyslog server

* `configure`
* `set system syslog host <host IP> facility authpriv level info`
* `commit`
* `save`