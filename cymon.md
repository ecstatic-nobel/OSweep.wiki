**Cymon - Dashboard**
1. Switch to the **Cymon** dashboard in the OSweep™ app.  
2. Add the list of IOCs to the "Domain, IP, MD5, SHA256 (+)" textbox.  
3. Select whether the results will be grouped and how from the dropdowns.  
4. Click "Submit".  

![Cymon - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/cymon_dashboard.png)  

**Cymon - Adhoc**
```
| cymon <IOCs>
| table "feed id" feed title description tags timestamp ip url hostname domain md5 sha1 sha256 ssdeep "reported by" country city lat lon
```