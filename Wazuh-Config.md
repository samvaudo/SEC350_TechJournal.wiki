# To install Wazuh

## On host (Linux)

Run the following command:
* `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

Save the password that comes from the following message at the end of installation:
```
“You can access the web interface https://<wazuh-dashboard-ip> 
User: admin
Password: <random password> 
```
The files are typically located at:
```
/var/ossec/
```


