## Vyos Firewall Creation
1. Create the Zones
  * `set zone-policy zone WAN interface eth0`
2. Create firewalls
  * `set firewall name WAN-to-DMZ default-action drop`
  * One firewall per direction per interface
    * 3 zones, 6 firewalls
3. Assign the firewalls to the zones
  * `set zone-policy  DMZ from WAN firewall name DMZ-to-WAN`
4. Create the rules in the firewalls
  * `set firewall name DMZ-to-WAN rule x`
***
Web01 - 172.16.50.3
Rw01 - 10.0.17.11
Log01 - 172.16.200.10
Wks01 - 172.16.150.2

## Configure fw01
* Edit
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
```
* Commit, Save
* This will stop all traffic for the time being

### WAN to DMZ
* Edit
```
set firewall name WAN-to-DMZ default-action drop
set firewall name WAN-to-DMZ enable-default-log
set firewall name DMZ-to-WAN default-action drop
set firewall name DMZ-to-WAN enable-default-log 
set zone-policy  WAN from DMZ firewall name WAN-to-DMZ
set zone-policy  DMZ from WAN firewall name DMZ-to-WAN
```
* Commit, Save
* On rw01:
  * `wget http://172.16.50.3./`
  * This should fail
* On Fw01
  * `tail /var/log/message/`
  * This should show the failure

## Creating new rules
* Config
```
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
```
* Commit, Save
* Do the same failure test from before
```
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
```
* commit, save
* wget web01 from rw01, this should work now!

## DMZ and LAN Traffic
* Config
```
set firewall name DMZ-to-LAN default-action drop
set firewall name DMZ-to-LAN  enable-default-log
set firewall name LAN-to-DMZ default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set zone-policy  zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
```
* Commit, save
