**URLhaus - Dashboard**
1. Manually download data feed (one-time only)  
```
| urlhaus feed
```
2. Switch to the **URLhaus** dashboard in the OSweep™ app.  
3. Add the list of IOCs to the 'Domain, IP, MD5, SHA256, URL (+)' textbox.  
4. Select whether the results will be grouped and how from the dropdowns.  
5. Click 'Submit'.  

![URLhaus - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/urlhaus_dashboard.png)  

**URLhaus - Adhoc**
```
| urlhaus <IOCs>
| fillnull value="-"
| search NOT "provided ioc"="-"
| dedup id dateadded url payload "url status" threat tags "urlhaus link"
| table id dateadded url payload "url status" threat tags "urlhaus link"
```