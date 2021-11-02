## ca01
* LAN
* IP: 172.16.150.12/24

## Disable SSH root login
* Open the /etc/ssh/sshd_config file in your preferred text editor (nano, vi, etc.).
  * Locate the following line:
    * `PermitRootLogin yes`
  * Modify the line as follows:
    * `PermitRootLogin no`
  * Add the following line. Replace username with the name of the user you created in the previous procedure:
    * AllowUsers username
* `service sshd restart`

## Creating a CA
* cd /etc/pki/tls/misc
```
./CA -newca
```
* Enter
* Remember Password
* Do Not set a Challenge Password or optional organization name
* Enter the PEM phrase pass you just entered when prompted
* verify with `more /etc/pki/CA/cacert.pem/

## Web01 CSR
* Create a Firewall rule on FW01 for LAN-to-DMZ 
```
Action accept
Destination port 22
Protocol tcp
```
* SSH into web01 from mgmt01 using powershell as a user
* create a private key with passphrase for web01. 
```
openssl genrsa -aes256 -out web01.secure.key
```
* `ls -l`
* remove the passphrase
```
openssl rsa -in web01.secure.key -out web01.key
```
* `ls -l`
* The first key is protected by a password, the second must be protected by file access controls
* Create a Certificate Signing Request (CSR) that will be sent to your CA.  Use the same variables you used when creating the CA except your Common Name will be the hostname you set for web01 
```
openssl req -new -key web01.key -out web01.csr
```

## Signing the CSR
* We are using Windows MGMT to transfer the csr
* Open a new powershell tab
```
scp bnotter@172.16.50.5:/home/bnotter/web01.csr .
```
* Now let us copy the web01.csr file to our CA
```
scp web01.csr bnotter@172.16.150.12:
```
* Now ssh into ca01 and elevate to root
* move the web01.csr file to the /etc/pki/CA/newcerts
* Sign it
```
openssl ca -in web01.csr -out web01.cert
```
* cp web01.cert /home/bnotter/
* cd /home/bnotter
```
openssl x509 -in web01.cert -out web01.cert
```
*  cat the web01.cert file, it should be PEM encoded only
```
scp bnotter@172.16.150.12:/home/bnotter/web01.cert .
```
```
scp web01.cert bnotter@172.16.50.5:
```
openssl x509 -in web01.cert -text -noout
```

## Trust
* cao01
  * cd /etc/pki/CA/
  * openssl x509 -in cacert.pem -out /home/bnotter/cacert.pub
  * cat cacert.pub and make sure it is in PEM format
* On MGMT
```
scp bnotter@172.16.150.12:/home/bnotter/cacert.pub .
```
```
scp cacert.pub bnotter@172.16.50.5:
```
* On Web01
```
openssl x509 -in cacert.pub -noout -text
```

## Web01 SSL