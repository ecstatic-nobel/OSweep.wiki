**GreyNoise - Dashboard**  
1. Manually download data feed (one-time only)  
```
| greyNoise feed
```
2. Switch to the **GreyNoise** dashboard in the OSweep™ app.  
3. Add the list of IOCs to the 'Domain, IP, Scanner Name (+)' textbox.  
4. Select whether the results will be grouped and how from the dropdowns.  
5. Click 'Submit'.  

![GreyNoise - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/greynoise_dashboard.png)  

**GreyNoise - Adhoc**  
```
| greynoise <IOCs>
| fillnull value="-" 
| search NOT "last updated"="-" 
| dedup category confidence "last updated" name ip intention "first seen" datacenter tor "rdns parent" link org os asn rdns
| table category confidence "last updated" name ip intention "first seen" datacenter tor "rdns parent" link org os asn rdns
| sort - "Last Updated"
```