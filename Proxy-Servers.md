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
