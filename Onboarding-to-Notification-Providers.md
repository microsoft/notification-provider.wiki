Please follow the below steps based on the Notification Provider of your choice, to onboard. _(Some steps might be specific to Microsoft Employees, they have been mentioned as they occur)_

## Onboarding to Graph API
* Create mail-boxes using AMTWeb portal, follow the steps mentioned in the Procure Mail Box section below. _(Microsoft Employees only for the below process. Please follow your guidelines for procuring the mailboxes and setting up Send-As permission)_.
* Get the below Graph permissions for your Client-ID from Security, it takes time to get it approved, so ensure you start it as early as possible.
  * To send emails: Microsoft Graph **Mail.Send** (It is required to be able to send email)

### Steps to follow to get above set of permissions:
* Ensure your SDL is compliant & Privacy Review is done. _(Microsoft Employees only)_
* Go to App Registration -> API Permissions.
* Add all the aforementioned permissions by clicking on "Add A Permission". It should look like below snip. The status Granted for Microsoft will be enabled with green tick once you get the admin consent. _(Microsoft Employees only for Admin Consent)_

![image](https://user-images.githubusercontent.com/40478560/103337146-61257680-4aa0-11eb-95ad-41f974b6413c.png)

* Fill the form for Admin Consent :-  https://aadadminconsent.azurewebsites.net/ _(Microsoft Employees only)_
* Once Admin consent is granted you are ready to be on boarded to Notification Services! _(Microsoft Employees only)_

> **The emails will be sent to whoever you put "to" in request-body. Please make note of this point when testing in DEV/Non-Prod environments**

## Onboarding to Direct Send
Before onboarding to Direct Send, please be aware of the below aspects:
* Proposed Sub-domain you wish to send from (e.g., myservice.microsoft.com)
  * This subdomain will be used for sending the emails. 
* Static (Public facing!) IP Addresses or Network Block.
  * Only the requests sent from this IP Addresses will be accepted by Direct Send.
* Do you expect replies from the emails being sent? If so, please enter the service account and proposed email address you are planning to use (e.g., address@myservice.microsoft.com)
  * Have a mail enabled service account created from http://aka.ms/amtweb and use that for sending the emails, so that recipients can reply to that email.
  * If you are not expecting replies, you can skip this and use noreply@service.microsoft.com in your from account field.
* If you want to use a mailbox as "From Address", create mail-boxes using AMTWeb portal, follow the steps mentioned in the Procure Mail Box section below. _(Microsoft Employees only for the below process. Please follow your guidelines for procuring the mailboxes and setting up Send-As permission)_
* If you want to use something like no-reply@service.microsoft.com, you can ignore this step.

Once you have the above details. Please use the link http://aka.ms/directsend to get onboarded. _(Microsoft Employees only)_

Note: Generally it take 48 hours to get this onboarded.

