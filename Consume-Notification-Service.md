## Authorization for API
Head-on to `https://<app-name>-notificationhandler.azurewebsites.net/swagger`.

This API uses OAuth 2.0. To generate bearer token, use the below endpoint
```
Action       : POST
URL          : https://login.windows.net/microsoft.onmicrosoft.com/oauth2/token
Content-Type : application/x-www-form-urlencoded
Request Body :
    client_id:
    client_secret:
    grant_type:client_credentials
    resource:_<same as client-id>_
```
Note: In the azure portal, check for the **accessTokenAcceptedVersion** in the app registration -> manifest setting of your AAD app, if its version 2 or not. It looks like below, change it to version 2 to generate tokens using version2 end points.
> "accessTokenAcceptedVersion": 2

## Queue Emails
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/queue/{ApplicationName}
Request Body:
[
  {
    "notifyType": 0,
    "priority": 0,
    "from": "string",
    "to": "string",
    "cc": "string",
    "bcc": "string",
    "subject": "string",
    "body": "string",
    "header": "string",
    "footer": "string",
    "attachments": [
      {
        "fileName": "string",
        "fileBase64": "string",
        "isInline": true
      }
    ],
    "sensitivity": 0,
    "replyTo": "string",
    "templateName": "string",
    "templateData": "string",
    "notificationId": "string",
    "sendOnUtcDate": "2020-10-30T06:35:30.270Z",
    "trackingId": "string"
  }
]
```
## Resend Email
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/resend/{applicationName}
Request Body:
[
  "<<notificationId>>"
]
```
## Upload Template
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/mailTemplate/{applicationName}
Request Body:
{
  "templateName": "string",
  "description": "string",
  "content": "string",
  "templateType": "string"
}
```
## Get All Templates
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/mailTemplate/{applicationName}/{mailTemplateName}
```
## Queue meeting notification
>**_Note_:** Currently meeting invite is implemented only with Provider as DirectSend. This API will not work, if NotificationProvider is Graph
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net//v1/meetinginvite/queue/{applicationName}
Request Body:
[
  {
    "notifyType": 0,
    "priority": 0,
    "from": "string",
    "requiredAttendees": "string",
    "optionalAttendees": "string",
    "subject": "string",
    "body": "string",
    "attachments": [
      {
        "fileName": "string",
        "fileBase64": "string",
        "isInline": true
      }
    ],
    "reminderMinutesBeforeStart": "string",
    "location": "string",
    "meetingStartTime": "2020-12-18T06:01:34.637Z",
    "meetingEndTime": "2020-12-18T06:01:34.637Z",
    "recrurrenceEndDate": "2020-12-18T06:01:34.637Z",
    "recurrencePattern": 0,
    "iCalUid": "string",
    "recurrenceInterval": 0,
    "recurrenceDaysOfWeek": "string",
    "recurrenceDayofMonth": 0,
    "recurrenceDayOfWeekByMonth": "string",
    "recurrenceMonthOfYear": 0,
    "noOfMeetingOcurrences": 0,
    "isAllDayEvent": true,
    "isOnlineMeeting": true,
    "isResponseRequested": true,
    "isCancel": true,
    "isPrivate": true,
    "templateName": "string",
    "templateData": "string",
    "occurrenceId": "2020-12-18T06:01:34.637Z",
    "sequenceNumber": 0,
    "notificationId": "string",
    "sendOnUtcDate": "2020-12-18T06:01:34.637Z",
    "trackingId": "string"
  }
]
```