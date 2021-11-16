## Prep Work
### MGMT01 RDP
* enable RDP from Server Manager - Local Server
  * Enable Firewall Exceptions to allow RDP
### RW01
* Have remmina installed 

## Open VPN
### CA
```
cd /etc/pki
echo 1000 > CA/crlnumber
openssl ca -gencrl
```

### Create a CSR KeyPair on FW01
```
set service ssh listen-address 172.16.150.2
commit
save
```
* ssh from mgmt01 to fw01
```
sudo -i
mkdir cert;cd cert
opensll req -new -newkey rsa:2048 -nodes -keyout fw01-blaise.key -out fw01-blaise.csr
```
* move csr to ca and sign it
```
cd /etc/pki/CA/newcerts
openssl ca -in fw01-blaise.csr -out fw01-blaise.cert
```
* transfer cert and cacert.pem to fw01 /root/cert
* Copy cacert.pem, dh2048.pem, fw01-harry.cert and fw01-harry.key to /config/auth. 
### FW01 openvpn vtun0 interface
* config
```
set interfaces openvpn vtun0 mode server
set interfaces openvpn vtun0 presistent-tunnel
set interfaces openvpn vtun0 protocl udp
set interfaces openvpn vtun0 server push-route 172.16.150.0/24
set interfaces openvpn vtun0 server subnet 172.16.99.0/24
set interfaces openvpn vtun0 tls ca-cert-file /config/auth/cacert.pem
set interfaces openvpn vtun0 tls cert-file  /config/auth/fw01-blaise.cert
set interfaces openvpn vtun0 tls dh-file  /config/auth/dh2048/pem
set interfaces openvpn vtun0 tls key-file  /config/auth/fw01-blaise.key
commit
save
```

```
set zone-policy zone WAN interface vtun0
set firewall name VPN-to-LAN default-action drop
set firewall name LAN-to-VPN default-action drop
set firewall name VPN-to-LAN default-action drop
set firewall name LAN-to-VPN default-action drop
set firewall name VPN-to-DMZ default-action drop
set firewall name DMZ-to-VPN default-action drop
```

## Provisioning VPN clients
### CA01
