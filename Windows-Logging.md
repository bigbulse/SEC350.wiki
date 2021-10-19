## Log01
* Configure FW01 to recieve TCP on port 514
  * `firewall-cmd --add-port 514/tcp --permanent`
* Go to Splunk
  * settings-> data inputs -> TCP-> New Local TCP
  * Port: 514 
  * Source Type: Structured->_json
  * Create New Index->Index Name: windows-json



## MGMT01
* Setup mgmt to use proxy
  * go to proxy settings in network settings
  * Use a proxy server
  * Address: 172.16.50.4
  * Port: 3128
  * Entries: 172.16.200.10;
  * Don't use proxy server for local address
* Pull nxlog
  * `10.0.17.3/sec350/nxlog-ce-2.11.2190.msi -outfile “nxlog-ce-2.11.2190.msi”`
  * Run the msi
* Edit the nxlog
  * Backup
  * Add the #SEC350 section from `http://10.0.17.3/sec350/nxlog.conf
  * restart nxlog from services
 * Lock screen, fail log ins, check splunk for logs

 