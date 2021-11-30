## Prep Work
### Zeek
* Network Adapter 1 on DMZ
* Network Adapter 2 on LAN
### FW01
* DMZ-to-WAN has an action accept rule to allow all outbound traffic
* WAN-to-DMZ needs and action accept state established enable rule

## Lab
### Zeek
* `hostnamectl set-hostname zeek-blaise`
* Add sudo user
* Set IP Addresses
   * vi /etc/netplan/00...
```
network:
  version: 2
  render: NetworkManager
  ethernets:
    ens160:
     addresses:
       - 172.16.50.4/29
     gateway4: 172.16.50.2
     namesevers:
       addresses: [172.16.50.2]
    ens192:
     addresses:
       - 172.16.150.13/24
```
  * `netplan apply`
* Zeek should have internet access
* Run these commands if Zeek can ping google
```
apt-get update && apt-get install ntp
systemctl start ntp
ntpq -p
date
```
* Reconfig the cloud-init file with these commands
```
dpkg-reconfigure cloud-init
apt-get purge cloud-init
mkdir backup
mv /etc/cloud/ ~/backup
mv /var/lib/cloud/ ~/backup/cloud-lib
```
### Install Zeek
**MGMT-01**
* go to 10.0.17.3/sec350/zeek/lab-13-notes.txt
  * copy and paste commands from here via ssh to zeek
* All zeek files will be under the path: /opt/zeek
* All configurations will be under the directory: /opt/zeek/etc
* All log files will be under the directory: /opt/zeek/logs
* Open `node.cfg`
  * Comment out the top section [zeek] and update the cluster section as below
  * uncomment logger through worker. Set hostnames to `zeek-blaise`
  * worker1 interface ens160, worker2 interface ens192
* edit  networks.cfg 
  * comment out whats in there already
* add the following:
```
172.16.50.0/29 SEC-350-DMZ
172.16.150.0/24 SEC-350-LAN
```
* edit zeekctl.cfg
  * Change Zeek’s log retention policy to 86400
* edit /etc/environment
* zeekctl
  * deploy
  * status

### Web01
* nslookup cnn.com
* wget champlain.edu

### Zeek
* these should appear in /opt/zeek/logs/current/dns.log and /http.log respectively

### RW01
* Navigate to 10.0.17.3/sec350/zeek/lab-13-notes.txt
* Run the attacks
