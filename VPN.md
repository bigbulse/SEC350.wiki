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