## WKS01
* New user in Powershell
```shell
$Password = Read-Host -AsSecureString
```

* Type Password
```shell
New-LocalUser "NEW_ACCOUNT_NAME" -Password $Password -FullName "USER_NAME" -Description "DESCRIPTION"
Add-LocalGroupMember -Group "Administrators" -Member "deployer"
```
* Open Network & Internet settings-> Ethernet-> Change adapter settings
* Click properties->IPv4
  * Ad IP, Netmask, Gateway, and DNS
* Allow network discovery
* Change hostname
  * settings->system->about->rename pc
* Restart

## fw01
* configure
``` 
set nat source rule 15 description “NAT FROM DMZ to LAN”
set nat source rule 15 outbound-interface eth2
set nat source rule 15 source address 172.16.50.0/29
set nat source rule 15 translation address masquerade
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
```
* commit, save, exit