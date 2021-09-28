### Add Kern Facility
* On Fw01, config
* `set system syslog host 172.16.200.10 facility kern level debug`
* Commit, Save
* Kernal logs should now be available in splunk