### Reverse Zone
IP Adress -> Host Name

## MGMT-01
* Make sure this is on the SEC350-MGMT adepter
* log into server manager and click Add Roles and Features
  * Next
  * Role-based or feature-based installation, next
  * Select a server from the server pool, Next
  * DNS Server, Next
  * Next
  * Install
* On the Server Dashboard, go to Tools then DNS
  * Right click the MGMT machine
  * Configure a DNS Server
  * Create a forward lookup zone
  * This server maintains the zone
  * Zone name: `sec350.local`
  * Create a new file with this file name: `sec350.local.dns`
  * Do not allow dynamic updates
  * Yes, it should forward... then type:  IP address of your fw01 LAN interface : `172.16.150.2`
  * Finish
* Open the sec350.local zone by clicking on it from the DNS Manager
  * New Host (A or AAA)
  * name: mgmt01-blaise
  * IP: 172.16.200.11
  * Repeat for all hosts (log01, fw01, proxy01, wks01, web01)
  * Note for fw1-blaise: 172.16.150.2
* Right click "Reverse Lookup Zones"
  * New Zone
  * Zone Type -> Primary
  * IPv4 Reverse Lookup Zone
  * network id: 172.16.200
  * Leave the rest default settings
* Right click the new reverse zone and click “New Pointer (PTR)”
  * Host IP: 172.16.200.11
  * Host name: mgmt01-blaise.sec350.local
  * Repeat the same for all hosts in the Management zone
* Repeat whole Reverse Lookup Zone process for the DMZ and LAN zones
### Configuring the Hosts to use Our Local DNS Server
* Currently, DNS is set up but not working
* We will fix this by making hosts ask the DNS server
* Change the MGMT01 network adapter settings (in windows) to have the DNS set to mgmt01 (172.16.200.11)
  * Verify
  * `ping mgmt01-blaise.sec350.local -n 1`
  * `nslookup mgmt01-blaise.sec350.local`
  * `nslookup 172.16.200.11`

## FW-MGMT
```
set firewall name LAN-to-MGMT rule 30 action accept
set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 30 destination port 53
set firewall name LAN-to-MGMT rule 30 protocol udp
```
* `set service dns forwarding domain sec350.local server 172.16.200.11`
* `reset dns forwarding all`

## FW1
```
set firewall name DMZ-to-LAN rule 30 action accept
set firewall name DMZ-to-LAN rule 30 destination address 172.16.200.11
set firewall name DMZ-to-LAN rule 30 destination port 53
set firewall name DMZ-to-LAN rule 30 protocol udp
```
```
set firewall name LAN-to-DMZ rule 30 action accept
set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11
set firewall name LAN-to-DMZ rule 30 source port 53
set firewall name LAN-to-DMZ rule 30 protocol udp
```
* `set service dns forwarding domain sec350.local server 172.16.200.11`
* `reset dns forwarding all`

## Web01
* verfiy with `Nslookup`
* `nslokup`
```
>server 172.16.200.11
>172.16.200.11
>exit
```
* Change the IPs in /etc/rsyslog.d/sec350.conf to host names 

