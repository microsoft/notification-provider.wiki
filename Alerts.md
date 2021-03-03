## Alert on send notification failures
This alert triggers email whenever the notification failure count is greater than the threshold count configured. 
 * Follow [Steps to create alert](## Steps to create alert) to create alert for mailbox limit exhausted.
 * Use below query for placeholder [QueryPlaceholder] 
    > * `customEvents|where name contains 'Mail Send Failed'`

## Alert on mailbox limit exhausted
This alert triggers email whenever there mailbox limit is exhausted for a mailbox in use. 
 * Follow 'Steps to create alert' to create alert for mailbox limit exhausted.
 * Use below query for placeholder [QueryPlaceholder] 
    > * `customEvents|where name contains 'Mail Box Exhausted'`

## Steps to create alert
 1. Create alert rule in application insights by following the [link](https://docs.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-log)
 2. Add condition with following details
    > * Query for the alert rule [QueryPlaceHolder]
    > * Configure Threshold on failure count, to trigger email alert. 
    > * Configure timespan for the query.
    > * Configure frequency for the alert rule.
 3. Create/use existing action group for sending email. 
 4. Select Email subject checkbox. 
 5. Provide subject line, alert rule name, description, resource group and severity. 
    
