**Twitter - Dashboard**
1. Switch to the **Twitter** dashboard in the OSweep app.
2. Add the list of IOCs to the "Search Term (+)" textbox.
3. Click "Submit".

![Twitter - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/twitter_dashboard.png)  

**Twitter - Adhoc**
```
| twitter <IOCs>
| eval epoch=strptime(timestamp, "%+")
| fillnull value="-" 
| search NOT timestamp="-" 
| dedup timestamp tweet url 
| sort - epoch
| table timestamp tweet url hashtags "search term"
```