##FW1
### Add Kern Facility
* On Fw01 and Fw1-mgmt, config
* `set system syslog host 172.16.200.10 facility kern level debug`
* Commit, Save
* Kernal logs should now be available in splunk

### Allowing NTP
```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "Web01 updated network time"
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3
set firewall name DMZ-to-WAN rule 10 source port 123
set firewall name DMZ-to-WAN rule 10 protocol udp
```

## Proxy01
* SEC350-DMZ nic
* NMTUI -> 172.16.50.4/29, proxy1-blaise
* add sudo user
* Add the following line to sec350.conf in /etc/rsyslog.d on web01
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
```
* create a temp firewall rule to allow proxy01 to initiate an http connection essentially anywhere
```
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "TEMP http from Proxy1 to WAN"
set firewall name DMZ-to-WAN rule 20 destination port 80
set firewall name DMZ-to-WAN rule 20 protocol tcp
set firewall name DMZ-to-WAN rule 20 source address 172,160.50.4
```
* commit, DONT save
* `sudo yum install squid`
* Enable and start the squid service
* `firewall-cmd --add-service=squid --permament`
* `firewall-cmd --reload`
* Backup /etc/squid/squid.conf file
* `wget http://10.0.17.3/sec350/sec350-squid.conf `
* rename to squid.conf
* restart squid
* add `local7.info @172.16.200.10` to /etc/rsyslog.d/sec350.conf

## Wks1
* Go to the Proxy Settings on wks1 and configure to use proxy01 as the proxy:
```
Manual configuration
Proxy IP: 172.16.50.4
Proxy port: 3128
```
## FW1 with Proxy rules
```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall name LAN-to-DMZ rule 20 destination port 3128
set firewall name LAN-to-DMZ rule 20 protocol tcp
```
Change the temporary DMZ-to-WAN http rule from earlier to:
```
set firewall name DMZ-to-WAN rule 20 description "Proxy Outbound"
del firewall name DMZ-to-WAN rule 20 destination port
```
* Commit, Save

## FW1 Lock down LAN-to-WAN Firewall
* Add the “state established enabled” to rule 1 on LAN-to-WAN

## Web01 and Log01 - yum  DMZ based proxy serve
* Add the proxy address to to top of /etc/yum.conf
`proxy=http://172.16.50.4:3128`
* Comment out all of the mirrorlist lines and uncommented the baseurel lines from /etc/yum.repos.d/CentOS-Base.repo.  
* Do a yum clean all and a search for wireshark to test your proxy configuration on both web01 and log01