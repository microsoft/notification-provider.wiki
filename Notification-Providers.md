The Notification Service supports multiple providers, such as Graph API and Direct Send. The service is structured with common contracts and interfaces to enable adding additional providers as required.

# Graph API
Microsoft Graph (MSGraph) is the gateway to data and intelligence. It provides unified programmability model to access tremendous amount of data in Office 365, Windows 10 & Security Internals. Internally MSGraph interacts with O365 to send emails. Graph is a reliant, robust service, with many applications depending on it for a host of functionalities.

More details on Graph API to send emails here: https://docs.microsoft.com/en-us/graph/outlook-mail-concept-overview
Graph API does support the functionality of batching the email requests and sending the mail notifications together. Further details on this here: https://docs.microsoft.com/en-us/graph/json-batching

## Benefits of using Graph API
1. Uses modern authentication and security protocols. 
2. Uses standard MIME Content.
3. Can send email on behalf of other.
4. Most of outlook related features are supported like Attachments/Meeting Invites/Outlook Item etc.

## Limitations
1. Have throttling limits per batch/No. of requests per minute etc. Please refer to Microsoft Graph throttling guidance [here](https://docs.microsoft.com/en-us/graph/throttling) and the throttling section below.
2. Maximum number of emails per mailbox/service account in 24 hours in 10k.
3. Have to configure and maintain more number of mailbox/service accounts, if we want to send more than 10k emails in 24 hours.
4. Maintenance of service accounts.

## Throttling
Since Graph is an open platform allowing any application to call the API and take advantage of the features offered, there are some throttling limits in place. Graph has a limitation of sending 10k mails per day using a mailbox to send out the notifications, and a max of 30 emails per minute can be sent out using graph. Post these limits, graph returns 429 Exception with proper message and backoff time in the header, which can be utilized in the retry scenario. More details on it here: https://docs.microsoft.com/en-us/graph/throttling#service-specific-limits
and https://docs.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits#sending-limits

# Direct Send
Direct Send uses SMTP in the background to send email notifications. It allows to inject notifications in Office365 directly, as if the user is outside the organization. However, the mail notification has to be sent from a subdomain, such as _myservice.microsoft.com_ to enable the necessary security settings to allow sending through this method.

More details on Direct Send can be found here: https://microsoft.sharepoint.com/sites/mywork/SitePages/Email/Exchange-Online-Direct-Send-Overview.aspx
and here: https://microsoft.sharepoint.com/sites/mywork/SitePages/Email/Sending-Email-at-Microsoft.aspx#direct-send (These links are valid for Microsoft Employees only)

## Benefits of using Direct Send
* Allows large number of email notifications to be sent, thereby bypassing the throttling limits through Graph based mechanisms.
* It doesn't use basic authentication, which might be helpful for some applications.
* It uses TLS to secure the message traffic.
* If the application is using an existing SMTP implementation, this method would work with that.
* It uses SPF to secure email traffic.
* No need to of maintaining multiple mail boxes/Service accounts.
  * Creation of multiple account, if you want to send more than 10k emails/per day.
  * Maintaining/Renewing Passwords.
  * Cleaning up of mail box sent items folder.
* Better performance when compared to Graph.
* No Admin Consent is Required for sending emails. (Microsoft Employees only)

## Limitations
* Subdomain account will be used for _From Address_ for external participants. For eg. service@csp.microsoft.com
* Save and Send Option is not available (cannot see the emails sent in _Sent Items_ Folder)
* Static IP Address should be used for sending the emails.
* Cannot use multiple From Address in an application.