## Network
* rw01: WAN
* fw01:
  * Adapter 1: WAN
  * Adapter 2: DMZ
  * Adapter 3: LAN
  * Web01: DMZ
  * Log01: DMZ

## rw01
* Log into champuse
* promote to root: `sudo -i`
* Add new sudo user:
   * adduser bnotter (follow prompts)
   * usermod -aG sudo bnotter
   * hostnamectl set-hostname rw01-blaise
   * reboot
* Log into bnotter
* Open a terminal and navigate to `/etc/netplan/01-network-manager-all.yaml`
* Edit the network manager:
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
* sudo netplan apply
* If the netplan doesnt work try adding this:
```
    routes:
    - to: 172.16.50.0/29
      via: 10.0.17.111
```

## fw01
* Set the network adapters for the vm as follows:
  * Network Adapter 1: WAN
  * Network Adapter 2: DMZ
  * Network Adapter 3: LAN (note, this adapter must be added manually via `add new device` in the top right)
* Log in: username - vyos
* set the hostname via the following command format:
  * `configure`
  * `set system host-name fw1-yourname`
  * `commit`
  * `save`
  * `exit` 
* Exit again to return to the log in page 
* After verifying the hostname, log back in
* Type `configure`
* `show interfaces`
* delete any dhcp interfaces with: `delete interfaces ethernet eth0 address dhcp`
* `set interface ethernet eth0 address 10.0.17.111/24`
* commit and save
* `set interface ethernet eth0 description SEC350-WAN`
* commit, save, exit
* repeat this process with eth1 being DMZ and eth2 being LAN
  * BLAISE-DMZ: 172.16.50.2/29
  * BLAISE-LAN: 172.16.150.2/24
* `configure`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* ping google.com to test connectivity

## web01
* Set the vm net adapter to the dmz 
* `useradd bnotter`
* `moduser -aG wheel bnotter`
* `passwd bnotter`
* hostnamectl set-hostname web01-blaise
* set network with nmtui, IP = 172.16.50.3/29, default = 172.16.50.2

## Configuring fw01 for NAT and DNS Forwarding on fw01 
* go back into fw01-blaise and run the following commands:
  * configure
  * set nat source rule 10 description “NAT FROM DMZ to WAN”
  * set nat source rule 10 outbound-interface eth0
  * set nat source rule 10 source address 172.16.50.0/29
  * set nat source rule 10 translation address masquerade
* commit, save, exit

## Configuring fw01 for DNS forwarding
* log into fw01 and do the following commands:
  * `configure`
  * `set service dns forwarding listen-address 172.16.50.2`
  * `set service dns forwarding allow-from 172.16.50.0/29`
  * commit and save
* Now you can ping hostnames on web01!

## log01
* Set log01 vm to the DMZ
* log in as root and set ip address to `172.16.50.5/29` via nmtui
* set host name to log01-blaise

## Configuring httpd on web01
* Install httpd on web01
  * `yum install httpd`
  * `systemctl start httpd`
  * `systemctl enable httpd`

## Configuring firewall on web01
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --permanent --add-port=443/tcp
* firewall-cmd --permanent --add-service=http
* firewall-cmd --permanent --add-service=https
* firewall-cmd --reload

## Testing httpd on web01 from rw01
* log into fw01
* edit /etc/netplan/01-network-manager-all.yaml
* Add connection: 
> routes:
  >> [-] to: 172.16.50.0/29

  >>   via: 10.0.17.111
* sudo netplan apply
* Open the web broswer -> http://172.16.50.3

## Configuring rsyslog services on log01
* firewall-cmd --permanent --add-port=514/tcp
* firewall-cmd --permanent --add-port=514/udp
* firewall-cmd --reload
* firewall-cmd --list-all
* vi /etc/rsyslog.conf 
* navigate to "Provides UDP syslog reception" and "Provides TCP syslog reception" -> uncomment out the appropriate lines
* systemctl restart rsyslog
* netstat -tupan : grep 514

## Configuring rsyslog client on web01
* log into web01
* Create the following file: /etc/rsyslog.d/sec350.conf
  * user.notice @172.16.50.5
* restart rsyslog
* Test rsyslog messaging from web01 to log01
  * logger -t test TESTFROMWEB01TOLOG01
* On log01 -> tail /var/log/messages

## rw01->SSH->web01->SSH->log01
* From rw01, use a SSH session to login to web01, from that SSH session login to log01.
* `ssh bnotter@172.16.50.3`

[Next step is logging](https://github.com/bigbulse/SEC350/wiki/Logging)