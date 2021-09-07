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
* `configure`
* `set system syslog host 172.16.50.5 facility authpriv level info`
* `commit`
* `save`
* exit and log back into vyos to force it to send authentication logs to log01 

### Back to Log01
* Install tree
* `yum install tree`
* `tree /var/log/remote-syslog/`

### splunk on log01
* Make sure you are in the home dir
* `wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`
* install splunk
  * `rpm -ivh splunk-8.0.5.rpm`
* Start splunk
  * `cd /opt/splunk/bin`
  * `./splunk start --accept-license`
  * `./splunk enable boot-start`
* `firewall-cmd --permanent --add-port=8000/tcp`
* `firewall-cmd --reload`
* `firwall-cmd --list-all`

### Splunk web gui 
* Log into rw01
* navigate to `http://172.16.50.5:8000/`
* log into splunk using the admin account created earlier

### Adding data to Splunk
* In the splunk gui, navigate to `Settings → Data Inputs → Files and Directories → New Local File and Directory`
* Under file directory put `/var/log/remote-syslog`, then click continously monitor, then click next at the top
* Click the select button and Select a source type of of Operating System->linux_messages_syslog 
* Select segment 4 of the log path to be the host name example:  /var/log/remote-syslog/hostname.
* Create a new index called remote-syslog (accept defaults for the new index)
* fw1 and web01 should be under hosts if done correctly

### Generate auth logs on vyOS and web01
* From rw01, ssh into fw01 and then to web01 to test the logs (fail a few times)
* When you reach web01 type the following command
  * `logger -t SEC350 "SSH from SEC350.cyber.local -> Fw01 -> WEB01"`
* Verify the log in logs
* On the Splunk gui, go to fields on the left, process -> sshd
* useuful search time: `source="/var/log/remote-syslog/*" 



