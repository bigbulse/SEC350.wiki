### Log01
* Re-comment the UDP and TCP syslog reception in /etc/rsyslog.conf
* restart rsyslog
* pull down the Splunk file from the sec350 webserver
* `cd /etc/rsyslog.d/`
* `wget http://10.0.17.3/sec350/03-sec350.conf`
* restart rsyslog
* Move to web01
* `logger -t SEC350 Test from Web01 to Log01 with Custom RsysLog config`
* Return to Log01
* `ls -IR --color /var/log/remote-syslog/`
* `cat /var/log/remote-syslog/Web01-blaise/...` Use tab to complete the query
* If done correctly, will print the logger message

### Web01 authpriv logging
* Add the following line to sec350.conf in /etc/rsyslog.d on web01
  * `authpriv.*  @172.16.50.5` where the IP is the IP of log01
* restart rsyslog

### rw01->web01
* SSH into web01 from rw01, make sure you type the wrong password at least once.
* `/var/log/remote-syslog/web01-blaise/date.sshd.log` on Log01 should show the password failure


### FW01 authpriv configuration
* Adjust vyos to send authentication messages from fw01 to log01

