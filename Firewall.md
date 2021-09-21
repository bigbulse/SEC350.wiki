## Vyos Firewall Creation
1. Create the Zones
  * `set zone-policy zone WAN interface eth0`
2. Create firewalls
  * `set firewall name WAN-to-DMZ default-action drop`
  * One firewall per direction per interface
    * 3 zones, 6 firewalls
3. Assign the firewalls to the zones
  * `set zone-policy  DMZ from WAN firewall name DMZ-to-WAN`
4. Create the rules in the firewalls
  * `set firewall name DMZ-to-WAN rule x`
***

