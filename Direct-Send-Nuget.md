## Summary
We have also created a .Net Core(3.1) [nuget](https://microsoftit.visualstudio.com/OneITVSO/_packaging?_a=package&feed=HR&package=MS.GTA.DirectSend.NetCore&protocolType=NuGet) package for DirectSend to help teams to save a lot of time for seamless onboarding to DirectSend. _(Nuget link is Microsoft internal currently)_

This package uses [MailKit](https://github.com/jstedfast/MailKit) SmtpClient instead of OOB [SmtpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient?view=netcore-3.1) as per the recommendation [here](https://docs.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient?view=netcore-3.1#remarks) 

## Supported Features
This package supports below features as of now
* Simple Email
* Attachments
* Meeting Invites

## Message Model
Below is the input Model which this package accepts email message

> **Note:** _FromAddresses_ team give any On Behalf of email address here.
```C#
public class EmailMessage
    {
        /// <summary>
        /// Initializes a new instance of the <see cref="EmailMessage"/> class.
        /// </summary>
        public EmailMessage()
        {
            this.ToAddresses = new List<EmailAddress>();
            this.FromAddresses = new List<EmailAddress>();
        }

        /// <summary>
        /// Gets or sets converts to addresses.
        /// </summary>
        /// <value>
        /// To addresses.
        /// </value>
        public IEnumerable<EmailAddress> ToAddresses { get; set; }

        /// <summary>
        /// Gets or sets from addresses.
        /// </summary>
        /// <value>
        /// From addresses.
        /// </value>
        public IEnumerable<EmailAddress> FromAddresses { get; set; }

        /// <summary>
        /// Gets or sets the subject.
        /// </summary>
        /// <value>
        /// The subject.
        /// </value>
        public string Subject { get; set; }

        /// <summary>
        /// Gets or sets the content.
        /// </summary>
        /// <value>
        /// The content.
        /// </value>
        public string Content { get; set; }
    }

public class EmailAddress
    {
        public string Name { get; set; }
        public string Address { get; set; }
    }
```
## Config Settings
* Config Settings required for ILogger. 
```yaml
  {    
    "APPINSIGHTS_INSTRUMENTATIONKEY": "Application insights key",
    "EnvironmentName": "Local",
    "ComponentId": "",
    "ComponentName": "",
    "Service": "",
    "ServiceLine": "",
    "ServiceOffering": "",
    "TraceLevel": "Information",    
  }
```
* ComponentId, ComponentName, ComponentName, Service, ServiceLine, ServiceOffering are required for TelemetryInitializer, which is optional. But it is recommended to have these TelemetryInitializer, so that your telemetry data will be onboarded to UTP.

* Config Settings required for SMTP
  * **SendAccountDisplayName** - This will be displayed, only if the from account you are using is resolved. For eg, if you use youremail@microsoft.com as From email(in your EmailMessage model mentioned in above section) internal microsoft participants will have this email resolved and actual from account email will be displayed. But for External recipients will be able to see this display name
  * **MailEndPoint** - will be provided by DirectSend Team once you onboarded
  * **MailAccount** - Email account you mentioned in the onboarding request
```yaml
{
    //This will be displayed, only if the from account you are using is resolved. 
    "SendAccountDisplayName": "From Account DisplayName", 
    "MailEndPoint": "microsoft-com.mail.protection.outlook.com",
    "MailAccount": "mailbox@myservice.microsoft.com",
  }
```
## Code Sample
Here is the [Sample](https://dev.azure.com/microsoftit/OneITVSO/_git/HR-HRS-SS-CSP-NotificationSamples?path=%2Fsamples%2FNotificationProvider.Samples%2FSampleQueueTriggeredFunctionDirectSend) Service Bus Queue Triggered Azure Function, which uses this package and sends the email. Based on your architecture, you can use this package and can start sending the email. _(The sample is Microsoft internal only presently)_