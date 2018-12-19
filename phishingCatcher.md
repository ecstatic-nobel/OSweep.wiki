**Phishing Catcher - Dashboard**  
1. Switch to the **Phishing Catcher** dashboard in the OSweep™ app.  
2. Select whether you want to monitor the logs in realtime or add a list of domains.  
3. If Monitor Mode is "Yes":  
    - Add a search string to the 'Base Search' textbox.  
    - Add the field name of the field containing the domain to the "Field Name" textbox.  
    - Select the time range to search.  
4. If Monitor Mode is "No":  
    - Add the list of domains to the 'Domain (+)' textbox.  
5. Click 'Submit'.  

![Phishing Catcher - Dashboard](https://github.com/leunammejii/osweep/blob/master/static/assets/phishingCatcher_dashboard.png)  

**Phishing Catcher - Adhoc**
```
| phishingCatcher <DOMAINS>
| table domain "threat level" score
```