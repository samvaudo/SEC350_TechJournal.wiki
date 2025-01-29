## Deliverable 1
![image](https://github.com/user-attachments/assets/812222bc-e4ba-4fb4-a0de-102a6b453f2d)

## Deliverable 2
![image](https://github.com/user-attachments/assets/d8b4efce-f5d5-41a5-94b3-56cf3c404540)

## Deliverable 3
![image](https://github.com/user-attachments/assets/b7e8259d-e7bf-43da-947a-f0a3565ede38)

## Deliverable 4

### To change time format to high precision timestamps

Ubunutu:
* `sudo nano /etc/rsyslog.conf`
*  Comment out the ling containing `RSYSLOG_TraditionalFileFormat`
* Save
* `sudo systemctl restart rsyslog`

Time should be set to high precision

Rocky Linux:
* `sudo nano /etc/rsyslog.conf`
*  Comment out the ling containing `RSYSLOG_TraditionalFileFormat`
* Save
* `sudo systemctl restart rsyslog`

Time should be set to high precision