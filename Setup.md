To get started:  
1. If installing manually, open a terminal and run the following commands as the user running Splunk. If installing from Splunk web, skip this step:  
```bash
cd /opt/splunk/etc/apps
git clone https://github.com/ecstatic-nobel/osweep.git || wget https://github.com/ecstatic-nobel/osweep/archive/master.zip
ls osweep || unzip -o osweep-master.zip && mv osweep-master osweep && mv osweep.zip .osweep.zip
sudo -H -u $SPLUNK_USER /opt/splunk/bin/splunk restart # $SPLUNK_USER = User running Splunk
```
2. Edit "config.py" and add the necessary values as strings (surrounded by quotes) to the config file:  
```bash
vim ./osweep/etc/config.py
```
Note: Values for the proxies should be the full URL including the port (ex. http://\<IP Adress\>:\<Port\>).  
3. Save "config.py" and close the terminal.  
4. Install Pip packages:  
```bash
cd /opt/splunk/etc/apps/osweep/bin
bash py_pkg_update.sh
```

Go to [Commands](https://github.com/leunammejii/osweep/wiki/Commands)  