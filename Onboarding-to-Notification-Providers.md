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

## Procuring a mail-box and configuring Send-As permission
> _The below steps are specific to Microsoft Employees. Customers can take reference from it, and follow their guidelines for procuring mailboxes._

Configure Dedicated Mailbox and Provide Send-As Permission by following the steps below.
For dedicated mailbox configuration, first we need to setup an e-mail enabled service account.
Please follow below steps to create a new account:
* Navigate to Account Management Tool (https://amtweb/)
* Click on ‘New System Account’

![image](https://user-images.githubusercontent.com/40478560/103337714-30ded780-4aa2-11eb-9392-e31935aca541.png)

* Enter the new system account related details in the account, domain and owners list information sections as per below screen.

![image](https://user-images.githubusercontent.com/40478560/103337736-4522d480-4aa2-11eb-89ea-9217cdb1edaf.png)

* Check the I accept the User Agreement check box and Click on Submit button.

![image](https://user-images.githubusercontent.com/40478560/103337768-579d0e00-4aa2-11eb-9ae6-adb722a9ce49.png)

* A pop-up will appear with Success Message. Click on OK.

![image](https://user-images.githubusercontent.com/40478560/103337783-65eb2a00-4aa2-11eb-9f95-e33e8af92583.png)

* The account creation is completed successfully; you should receive an automated e-mail like as below. 

![image](https://user-images.githubusercontent.com/40478560/103337876-99c64f80-4aa2-11eb-8497-e1dad398fda5.png)

* You need to change the password of created service account. For this, click on ‘Obtain the login and temporary password’ link in the automated e-mail.
* Once the password is changed, navigate to account management tool (https://amtweb/).
* Check the checkbox next to the account which is the ‘From’ Address of your application email and select ‘Modify Mailbox Permission’ as below. For example if frombox@microsoft.com is the mail account of your application's from address, and you have created mailbox@microsoft.com now, then modify permissions of "frombox" and give "mailbox" in the userlist.

![image](https://user-images.githubusercontent.com/40478560/103337913-ba8ea500-4aa2-11eb-8a69-fdc3dc7a6313.png)

* You will be navigated to ‘Modify mailbox permissions’ pop-up.
* ‘GRANT’ the ‘Send-As Rights’ for the new account which was just created.

![image](https://user-images.githubusercontent.com/40478560/103337946-d003cf00-4aa2-11eb-9003-350c747188c1.png)

* Click on Submit button.
* Below success message should be displayed and click on Close button.

![image](https://user-images.githubusercontent.com/40478560/103337974-e873e980-4aa2-11eb-906b-558518f835b2.png)

* Once the permissions are applied to the newly created system, the below e-mail shall be received by the Account Owner.

![image](https://user-images.githubusercontent.com/40478560/103338001-fe81aa00-4aa2-11eb-835e-45d2aef810ef.png)

> Note: This complete process of account setup and permission of assignments will take up to 24 hours!