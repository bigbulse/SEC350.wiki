## WKS01
* Configure to the LAN
* New user in Powershell
```shell
$Password = Read-Host -AsSecureString
```

* Type Password
```shell
New-LocalUser "NEW_ACCOUNT_NAME" -Password $Password -FullName "USER_NAME" -Description "DESCRIPTION"
Add-LocalGroupMember -Group "Administrators" -Member "deployer"
```
* Open Network & Internet settings-> Ethernet-> Change adapter settings
* Click properties->IPv4
  * Ad IP, Netmask, Gateway, and DNS
* Allow network discovery
* Change hostname
  * settings->system->about->rename pc
* Restart

## fw01
* configure
``` 
set nat source rule 15 description “NAT FOR LAN”
set nat source rule 15 outbound-interface eth0
set nat source rule 15 source address 172.16.150.0/24
set nat source rule 15 translation address masquerade
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```
* commit, save, exit

##fw-mgmt
* Configure adapter 1 to LAN and adapter 2 to MGMT
* eth0:  LAN-172.16.150.3/24
* eth1:  MGMT-172.16.200.2/28
* Log in: username - vyos
* set the hostname via the following command format:
  * `configure`
  * `set system host-name fw1-mgmt-yourname`
  * `commit`
  * `save`
  * `exit` 
* Exit again to return to the log in page 
* After verifying the hostname, log back in
* Type `configure`
* `show interfaces`
* delete any dhcp interfaces with: `delete interfaces ethernet eth0 address dhcp`
* `set interface ethernet eth0 address 172.16.150.3/24`
* `set interface ethernet eth1 address 172.16.200.2/28`

* commit and save
* `set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`
* `set system name-server 172.16.150.2`
* commit and save

## Log01
* Time to move the logging service
* Switch adapter to mgmt
* Change log01's IP and Default Gateway via nmtui
```
IP: 172.16.200.10/28
Gateway:  172.16.200.2
DNS: 172.16.200.2	
```
* `systemctl restart network`
* verify with `ip a`

## fw-mgmt NAT and DNS configuration
* Create NAT source rules and DNS forwarding for the MGMT Network.
* configure
``` 
set nat source rule 10 description “NAT FROM MGMT TO LAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.200.0/28
set nat source rule 10 translation address masquerade
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
```
* commit, save, exit
* ping 172.16.200.2 and google on Log01 to verify

## web01 to log01 fails
* A ping from web01 to your new log01 IP Address fails because the route is unknown

## fw01 Static Route
```
set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
```
* `ping -c1 172.16.200.10` from web01

## logging
* move to web01
* Edit the following line to sec350.conf in /etc/rsyslog.d on web01
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
```
* systemctl restart rsyslog
* GO TO FW1
```
configure
set system syslog host 172.16.200.10 facility authpriv level info
commit
save
```
* GO TO FW1-MGMT
```
configure
set system syslog host 172.16.200.10 facility authpriv level info
commit
save
```
* verify on log01
  * cd /var/log/remote-syslog/


* Move to log01 /opt/splunk/bin
* `cd/opt/splunk/bin`
* `./splunk restart`

## MGMT01
* set adapter to MGMT
* Configure the Virtual Network for mgmt01 to be SEC350-MGMT. If prompted for a product key, skip that step. If prompted to be discoverable by other devices on your network, allow that.
```
HostName: 	mgmt01-yourname
Account: yourname-adm in Admin group
IP Address: 	172.16.200.11
Netmask: 	255.255.255.240
Gateway & DNS: 172.16.200.2
```