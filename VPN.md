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
set zone-policy zone VPN interface vtun0
set firewall name VPN-to-LAN default-action drop
set firewall name LAN-to-VPN default-action drop
set zone-policy zone VPN from LAN firewall name LAN-to-VPN
set zone-policy zone LAN from VPN firewall name VPN-to-LAN
set firewall name VPN-to-DMZ default-action drop
set firewall name DMZ-to-VPN default-action drop
set zone-policy zone VPN from DMZ firewall name DMZ-to-VPN
set zone-policy zone DMZ from VPN firewall name VPN-to-DMZ
```

## Provisioning VPN clients
### CA01
* cd /etc/pki/CA
* mkdir -p vpn/rw01
* cd vpn/rw01
* openssl req -new -nodes -keyout fw01.pem -out rw01.csr
* openssl ca -in rw01.csr 0out rw01.cert
### Transfer
* cp /etc/pki/CA/cacert.pem .
* cd ..
* zip -er client_keys.zip rw01
* scp client_keys.zip cyber.local_creds@cyber@10.0.17.3:
* ssh cyber.local_creds@cyber@10.0.17.3 ls

### RW01
* scp cyber.local_creds@cyber@10.0.17.3:~/client_keys.zip .
* unzip client_keys.zip

**Creating a New Connection**

* Configure a new VPN connection.  Make sure to use the WAN IP (10.0.17.XX) of your fw01 as the VPN gateway.
  * install  network-manager-openvpn-gnome package and then restart your network-manager using systemct
* connect to the vpn via the internet button at the top

### FW01
*  allow VPN clients to SSH to ca01 and RDP to MGMT01
```
set firewall name VPN-to-LAN rule 1 action accept
set firewall name VPN-to-LAN rule 1 state established enbale
```
```
set firewall name LAN-to-VPN rule 1 action accept
set firewall name LAN-to-VPN rule 1 state established enbale
```
```
set firewall name VPN-to-LAN rule 10 action accept
set firewall name VPN-to-LAN rule 10 description "VPN SSH to CA01"
set firewall name VPN-to-LAN rule 10 destination address 172.16.150.12
set firewall name VPN-to-LAN rule 10 destination port 22
set firewall name VPN-to-LAN rule 10 protocol tcp
```
```
set firewall name VPN-to-LAN rule 15 action accept
set firewall name VPN-to-LAN rule 15 description "VPN RDP to MGMT01"
set firewall name VPN-to-LAN rule 15 destination address 172.16.150.5
set firewall name VPN-to-LAN rule 15 destination port 3389
set firewall name VPN-to-LAN rule 15 protocol tcp
```
