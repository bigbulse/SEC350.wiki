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
* Create a DMZ-to-WAN firewall rule to allow source 172.16.50.5 and destination port 80
* Create a WAN-to-DMZ rule to allow state established
* On Web01
  * `sudo yum install mod_ss`
* sudo mkdir /etc/httpd/ssl
* sudo cp cacert.pub web01.cert web01.key /eyc/httpd/ssl/
* sudo chown -R root:apache: /etc/httpd/ssl
* sudo chmod 640 /etc/httpd/ss/*
* sudo ls -l /etc/httpd/ssl/
* Modify the ssl configuration file on web01 /etc/httpd/conf.d/ssl.conf to reference the new certificate and key locations. Uncomment SSLCertificateChainFile and remember to use cacert.pub as the filename and not cacert.pem as in the screensh
* sudo restorecon -R /etc/httpd
* restart httpd
* LAN-to-DMZ firewall rule for port 443 https

## Trust on windows
* Using the Manage computer certificates Control Panel app, figure out how to import cacert.pub into your Trusted Root Certification Authorities Certificate Store. (you will have to adjust the “browse file extension” to *.* so that it shows up in the dialog box). You should have a copy of cacert.pub on MGMT01, but if not, you can scp it from ca01.

## Hostname mismatch
Because we do not currently have a DNS server in our architecture, the mismatch between the IP address (172.16.50.5) and the hostname (web01-yourname) will display an error even though the certificate is deemed OK. You can fix this by adding an entry to the hosts file on mgmt01.

* Note: administrative privileges are required to edit the file C:\Windows\System32\drivers\etc\hosts
