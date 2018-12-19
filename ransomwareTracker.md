**Ransomare Tracker - Dashboard**
1. Manually download data feed (one-time only)  
```
| ransomwareTracker feed
```
2. Switch to the **Ransomare Tracker** dashboard in the OSweep™ app.  
3. Add the list of IOCs to the 'Domain, IP, Malware, Status, Threat, URL (+)' textbox.  
4. Select whether the results will be grouped and how from the dropdowns.  
5. Click 'Submit'.  

![Ransomare Tracker - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/ransomwareTracker_dashboard.png)  

**Ransomare Tracker - Adhoc**
```
| ransomwareTracker <DOMAINS>
| fillnull value="-" 
| search NOT "firstseen (utc)"="-"
| dedup "firstseen (utc)" threat malware host "ip address(es)" url status registrar asn(s) country
| table "firstseen (utc)" threat malware host "ip address(es)" url status registrar asn(s) country
| sort "firstseen (utc)"
```