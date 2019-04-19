1. Switch to the **psbdmp** dashboard in the OSweep™ app.  
2. Add the list of IOCs to the 'IOC (+)' textbox.  
3. Click 'Submit'.  

![psbdmp - Dashboard](https://github.com/ecstatic-nobel/OSweep/blob/master/static/assets/psbdmp_dashboard.png)  

**psbdmp - Adhoc**
```
| psbdmp <IOCs>
| fillnull value="-" 
| search NOT data="-"
| dedup time id tags data
| table time id tags data
| sort - time
```