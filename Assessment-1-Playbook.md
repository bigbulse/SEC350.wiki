## rw01
### Netplan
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
```

## web01
###sec350.conf
```
###index.html


## FW Configuration
### DMZ-to-LAN
![DMZ-to-LAN](https://github.com/bigbulse/SEC350/blob/main/Firewall%20Screenshots/DMZ-to-LAN.PNG)

### DMZ-to-WAN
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