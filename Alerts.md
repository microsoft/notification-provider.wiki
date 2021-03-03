## Alert on send notification failures
 1. Create alert rule in application insights by following the [link](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)
 2. Add condition with following details
      *a. Query for the alert rule
        `customEvents
         | where name contains 'Mail Send Failed'`
      *b. Configure Threshold on failure count, to trigger email alert. 
      *c. Configure timespan for the query.
      *d. Configure frequency for the alert rule.  
     ![alert rule screenshot](C:\Users\saprajap\Desktop\alert-rule.png)
## Alert on mailbox limit exhausted
