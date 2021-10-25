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