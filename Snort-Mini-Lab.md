## Prep Work
### web-01
* Configure firewall (firewall-cmd) to permanently allow icmp (protocol)
* Install vsftpd as a FTP server (yum)
  * Start with systemctl
  * Update firewall (firewall-cmd) to permanently allow ftp service
### FW01
* Allow ICMP DMZot-LAN and LAN-to-DMZ
* Allow FTP port 21 to web01 from LAN-to-DMZ

## Lab
### Zeek
* `apt install snort`
  * ens160 as the interface
  * HOME_NET is 172.16.50.0/29
* test with `snort -V`
* verify in /etc/snort/snort.debian.conf
* Edit snort.conf
  * make sure that in Step 1, the ipvar HOME_NET is set to 172.16.50.0/29  
* Edit /etc/snort/classification.config
  * At the end to create custom event type
```
config classification: SEC350-event, SEC350 Test Event,1
```
* `snort -T -i ens160 -c /etc/snort/snort.conf`
  * should end with “Snort successfully validated the configuration"
### Custom rule 1
* Edit /etc/snort/rules/local.rules and add the following line:
  * `alert icmp any any -> 172.16.50.5 any (msg:”Web01 ICMP Test”; sid:1000001; rev:1; classtype:SEC350-event;)`
* `snort -A console -q -c /etc/snort/snort.conf -i ens160`
  * Should yield no response
  * Ping web01 from wks01
  * should show alerts
  * stop with ctrl-z
### Custom Rule 2
* Add rule that detects when wks01 (and only wks01) makes a connection to web01 (and only web01) using HTTP
  * `alert tcp 172.16.150.50 any -> 172.16.50.5 any (msg:”Web01 HTTP Connection”; sid:1000002; rev:1; classtype:SEC350-event;)`
### Custom Rule 3
* Failed FTP Logins
  * `alert tcp 172.16.50.50 21 -> any any (msg:”FTP Failed Login”; content:"503 Login with USER first"; sid:1000002; rev:1; classtype:SEC350-event;)`
### Default Rules
* Located in /etc/snort/rules/web-attacks.rules file



