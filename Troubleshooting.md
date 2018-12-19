If you are experiencing issues with OSweep, please check the following first:  
- Check the connection to the Internet  
- Ensure that the correct user recursively owns $SPLUNK_HOME  
- Ensure that OSweep is installed in `$SPLUNK_HOME/etc/apps/osweep`  

Here are some other issues you might experience:  
- The `Feed Overview` dashboard is not populating:   
  - Try to manually download the feed  
    ```
    | <OSWEEP_COMMAND> feed
    ```
- You're API key is not working:  
  - Ensure that the key values are in quotes.  


Go to [Coming Soon](https://github.com/leunammejii/osweep/wiki/Coming-Soon)