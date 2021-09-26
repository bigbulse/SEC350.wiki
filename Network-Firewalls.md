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
* Config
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

### DMZ and LAN Traffic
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
* On Web01
  * `logger -t testfw Web01-to-Log01`
* On fw01
  * `tail /var/log/messages`
* Config
```
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 514
set firewall name DMZ-to-LAN rule 10 protocl udp
```
* Commit, save
* You should be able to send messages from Web01 to Log01

### LAN to DMZ
* Config
```
set firewall name LAN-to-DMZ rule 15 action accept
set firewall name LAN-to-DMZ rule 15 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 15 destination port 80
set firewall name LAN-to-DMZ rule 15 protocol tcp
set firewall name LAN-to-DMZ rule 15 description "80/tcp traffic from web01"
```
* Commit, save
```
set firewall name DMZ-to-LAN rule 15 action accept
set firewall name DMZ-to-LAN rule 15 state established enable
```
* commit, save

### LAN-to-WAN
* Config
```
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set firewall name LAN-to-WAN rule 1 action accept
```
* Commit, save

### WAN-to-LAN
* Config
```
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set firewall name WAN-to-LAN rule 1 action accept
```
* Commit, save

### Nat Port Forwarding
* On fw01, config
```
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
```
* Commit, Save

# Configuring fw-mgmt
* wks01 should be able to ping log01 and browse to splunk on log01 before you start this configuration
  * ping 172.16.200.10
  * http://172.16.200.10:8000/


# Create LAN and MGMT zones on fw-mgmt
* Config
```
set zone-policy zone MGMT interface eth1
set zone-policy zone LAN interface eth0
```
* Commit, save
```
set firewall name LAN-to-MGMT default-action drop
set firewall name LAN-to-MGMT  enable-default-log
set firewall name MGMT-to-LAN default-action drop
set firewall name MGMT-to-LAN enable-default-log 
set zone-policy  zone LAN from MGMT firewall name MGMT-to-LAN
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
```
* Commit, Save

```
set firewall name LAN-to-MGMT rule 1 action accept
```
* Commit, Save

```
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 514
set firewall name LAN-to-MGMT rule 10 protocol udp
```
* Commit, save
```
set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 20 protocol icmp
```
* Commit, save
```
set firewall name MGMT-to-LAN rule 1 action accept
```
* commit, save

