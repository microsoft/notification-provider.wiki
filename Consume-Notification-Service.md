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
    "templateId": "string",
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
>Note: Use below Resend endpoint to resend emails of a specific period, by mentioning startDate and endDate
## Resend Email
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/resend/{applicationName}/bydaterange
Request Body:
{
  "startDate": "DateTime",
  "endDate": "DateTime"
}

**Note** The Days between startDate and endDate must not exceed the maximum allowed duration(in days) configured by key 'AllowedMaxResendDurationInDays' in Notification Handler service.
```
## Upload Template
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/mailTemplate/{applicationName}
Request Body:
{
  "templateId": "string",
  "description": "string",
  "content": "string",
  "templateType": "string"
}
```
## Get Template by TemplateName
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/email/mailTemplate/{applicationName}/{mailTemplateName}
```
## Queue meeting notification
>**_Note_:** Currently meeting invite is implemented only with Provider as DirectSend. This API will not work, if NotificationProvider is Graph
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/meetinginvite/queue/{applicationName}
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
## Get Application
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1​/report​/applications
```
## Get Email Notifications History
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/report/notifications
Request Body:
{
  "notificationTypeFilter": [
    0
  ],
  "notificationPriorityFilter": [
    0
  ],
  "applicationFilter": [
    "string"
  ],
  "notificationIdsFilter": [
    "string"
  ],
  "accountsUsedFilter": [
    "string"
  ],
  "notificationStatusFilter": [
    0
  ],
  "mailSensitivityFilter": [
    0
  ],
  "createdDateTimeStart": "string",
  "createdDateTimeEnd": "string",
  "updatedDateTimeStart": "string",
  "updatedDateTimeEnd": "string",
  "sendOnUtcDateStart": "string",
  "sendOnUtcDateEnd": "string",
  "skip": 0,
  "take": 0,
  "token": {
    "nextPartitionKey": "string",
    "nextRowKey": "string",
    "nextTableName": "string",
    "targetLocation": 0
  }
}
```
## Get Email Notification Content
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/report/notificationMessage/{applicationName}/{notificationId}
```
## Get Meeting Notifications History
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/report/meetingInvites
Request Body:
{
  "notificationPriorityFilter": [
    0
  ],
  "applicationFilter": [
    "string"
  ],
  "notificationIdsFilter": [
    "string"
  ],
  "trackingIdsFilter": [
    "string"
  ],
  "accountsUsedFilter": [
    "string"
  ],
  "notificationStatusFilter": [
    0
  ],
  "createdDateTimeStart": "string",
  "createdDateTimeEnd": "string",
  "updatedDateTimeStart": "string",
  "updatedDateTimeEnd": "string",
  "sendOnUtcDateStart": "string",
  "sendOnUtcDateEnd": "string",
  "skip": 0,
  "take": 0,
  "token": {
    "nextPartitionKey": "string",
    "nextRowKey": "string",
    "nextTableName": "string",
    "targetLocation": 0
  }
}
```
## Get Meeting Notification Content
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/report/meetingMessage/{applicationName}/{notificationId}
```
## Get All Templates
```
Action      : GET
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/report/templates/{applicationName}
```
## Resend Meeting Invite
```
Action      : POST
URL         : https://<app-name>-notificationhandler.azurewebsites.net/v1/meetinginvite/resend/{applicationName}
Request Body:
[
  "<<notificationId>>"
]
```