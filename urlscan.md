**<span>urlscan</span>.io - Dashboard**
1. Switch to the **<span>urlscan</span>.io** dashboard in the OSweep™ app.  
2. Add the list of IOCs to the 'Domain, IP, SHA256 (+)' textbox.  
3. Select whether the results will be grouped and how from the dropdowns.  
4. Click 'Submit'.  

![urlscanio - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/urlscan_dashboard.png)  

**<span>urlscan</span>.io - Adhoc**
```
| urlscan <IOCs>
| fillnull value="-" 
| search NOT url="-"
| dedup url domain ip ptr server city country asn asnname filename filesize mimetype sha256 
| table url domain ip ptr server city country asn asnname filename filesize mimetype sha256 
| sort sha256
```