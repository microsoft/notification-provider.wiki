Notification Provider Client is an user interface for notification history, filters on notifications displayed, Resend functionality to resend selected notifications, view email content.

**Note** This notifications service is limited for Microsoft Tenants. 

## Setup

 ## Pre-Requisites 
  * AAD app registration.
    **Note**: do not use the same AAD app used while onboarding Notification Provider Service.
  * Requires AAD V2 App Registration for both Notification Provider Service and Notification Client AAD Apps.
  * A Storage Account with static-website hosting capability. 

 ## AAD App Configurations 
  Configuration for Notification Service AAD app
  * Go to "Expose an Api" and add a scope by clicking on '+ Add a Scope'. This scope will be used for Authorizing the Notification ui requests at Notitication service level. 
  * Add ClientID of the Notification Service Client to the scope by clicking on '+ Add a Client Application'.
  * Go to Manifest and add the cliendId of the Notification Service Client in "knownClientApplications".

  Configuration for Notification Client AAD App.
  * Go to "API Permissions", click on "+ Add a Permission". 
  * Go to "My APIs" Tab and select the AAD App for Notification Provider Service and Add this permission. 
  * Go to Authentication and add Notification Client URL in Redirect URL list under Single-page Application.
 
 ## Update Notification Service KeyVault Config
 Please add the AAD App CliendId used in Notification Service Client, to ValidAppIdList under the respective Application in ApplicationAccounts setting in keyvault.

## Build Pipeline
   Create build pipeline with following tasks as shown in the screenshot below, for continuous integration.
  <img width="908" alt="clientBuidpipeline" src="https://user-images.githubusercontent.com/75619211/112593687-dbf6f700-8e2d-11eb-8ef6-53bd9bd8e195.PNG">
## Release Pipeline
  To 


 
 

