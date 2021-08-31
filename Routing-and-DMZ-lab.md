## rw01
* Log into champuse, password: Ch@mpl@1n!21
* promote to root: `sudo -i`
* Add new sudo user:
   * adduser bnotter (follow prompts)
   * usermod -aG sudo bnotter
   * hostnamectl set-hostname rw01-blaise
   * reboot
* Log into bnotter
* Open a terminal and navigate to `/etc/netplan/01-network-manager-all.yaml`
* Edit the network manager:
  > network:
    >> version: 2

    >> render: NetworkManager
    
    >> ethernets:
    
    >> eth01:
  
    >> addresses:
    >>>  10.0.17.11

    >> gateway: 10.0.17.2

    >> namesevers:
    >>>  [10.0.17.2]

* sudo netplan apply

   

