## rw01
### Netplan
01-network-manager-all.yaml
```
network:
  version: 2
  render: NetworkManager
  ethernets:
    ens160:
     addresses:
       - 10.0.17.11
     gateway: 10.0.17.2
     namesevers:
       addresses: [10.0.17.2]
     routes:
     - to: 172.16.50.0/29
       via: 10.0.17.111

```

## web01
### firewall
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --permanent --add-port=443/tcp
* firewall-cmd --permanent --add-service=http
* firewall-cmd --permanent --add-service=https
* firewall-cmd --reload
### sec350.conf
```
user.notice @web01-blaise.sec350.local
authpriv.* @web01-blaise.sec350.local
```
### index.html
```
<html>
<head>
<title> Web01-Blaise Webpage </title>
</head>
<body>
<h1> web01-blaise webpage </h1>
</body>
</html>
```
## rsyslog
* firewall-cmd --permanent --add-port=514/tcp
* firewall-cmd --permanent --add-port=514/udp
* firewall-cmd --reload
* firewall-cmd --list-all
* vi /etc/rsyslog.conf 
* navigate to "Provides UDP syslog reception" and "Provides TCP syslog reception" -> uncomment out the appropriate lines
* systemctl restart rsyslog
* netstat -tupan : grep 514
https://github.com/bigbulse/SEC350/wiki/Logging

## FW Configuration
* `configure`
  * `set service dns forwarding listen-address 172.16.50.2`
  * `set service dns forwarding allow-from 172.16.50.0/29`
  * commit and save

```
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3
```
### DMZ-to-LAN
![DMZ-to-LAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/DMZ-to-LAN.PNG)

### DMZ-to-WAN
* configure
  * set nat source rule 10 description “NAT FROM DMZ to WAN”
  * set nat source rule 10 outbound-interface eth0
  * set nat source rule 10 source address 172.16.50.0/29
  * set nat source rule 10 translation address masquerade
* commit, save, exit
![DMZ-to-WAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/DMZ-to-WAN2.PNG)

### LAN-to-DMZ
![LAN-to-DMZ](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/LAN-to-DMZ.PNG)

### LAN-to-WAN
![LAN-to-WAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/LAN-to-WAN.PNG)

### WAN
![WAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/WAN.PNG)

### WAN-to-DMZ
![WAN-to-DMZ](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/WAN-to-DMZ.PNG)

### WAN-to-LAN
![WAN-to-LAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/WAN-to-LAN.PNG)