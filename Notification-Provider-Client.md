Notification Provider Client is an user interface for notification history, filters on notifications displayed, Resend functionality to resend selected notifications, view email content.

**Note** This notifications service is limited for Microsoft Tenants. 

## Setup

 ## Pre-Requisites 
  * AAD app registration.
    **Note**: do not use the same AAD app used while onboarding Notification Provider Service.
  * Requires AAD V2 App Registration for both Notification Provider Service and Notification Client AAD Apps.
  * A Storage Account with static-website hosting capability. 

 ## AAD App Configurations 
  * Configuration for Notification Service AAD app
    * Go to "Expose an Api" and add a scope by clicking on '+ Add a Scope'. This scope will be used for Authorizing the Notification ui requests at Notitication service level. 
    * Add ClientID of the Notification Service Client to the scope by clicking on '+ Add a Client Application'.
    * Go to Manifest and add the cliendId of the Notification Service Client in "knownClientApplications".

  * Configuration for Notification Client AAD App.
    * Go to "API Permissions", click on "+ Add a Permission". 
    * Go to "My APIs" Tab and select the AAD App for Notification Provider Service and Add this permission. 
    * Go to Authentication and add Notification Client URL in Redirect URL list under Single-page Application.
 
 ## Update Notification Service KeyVault Config
 Please add the AAD App CliendId used in Notification Service Client, to ValidAppIdList under the respective Application in ApplicationAccounts setting in keyvault.
 
 ## Setup Azure Storage Account
 * For static website deployment, please create a Storage Account with Account Kind as StorageV2 as shown in the below screenshot.

   <img width="1238" alt="StorageAccount_nsclient" src="https://user-images.githubusercontent.com/75619211/115695101-1c8b5700-a37f-11eb-94b9-5ebeddd57827.PNG">
   
 * Go to static website in left navigation and provide the "Index document name" and "Error document path" as index.html as shown in the below screenshot.

   <img width="1243" alt="static web settings" src="https://user-images.githubusercontent.com/75619211/115694998-08475a00-a37f-11eb-95c8-0c94e2f6a640.PNG">
 
 * The deployment will should go to $web container with top level file structure as shown in the below screenshot.

   <img width="1266" alt="storage deployment container" src="https://user-images.githubusercontent.com/75619211/115695066-14cbb280-a37f-11eb-8f54-0aa03fc7d734.PNG"> 


## Build Pipeline
   Create build pipeline with following tasks as shown in the screenshots below, for continuous integration.

   * Select Source/Repository from Github.  
     <img width="1052" alt="build-1" src="https://user-images.githubusercontent.com/75619211/112595281-3002db00-8e30-11eb-80d6-1e95410c9754.PNG">
   

   * NPM install task. 
     <img width="1092" alt="build-2" src="https://user-images.githubusercontent.com/75619211/112595338-4a3cb900-8e30-11eb-9ff3-e7dcb7e528d8.PNG">
   

   * NPM build Task.
     <img width="1101" alt="build-3" src="https://user-images.githubusercontent.com/75619211/112595435-71938600-8e30-11eb-8247-06a33c7a98ac.PNG">
   

   * Archive Task.
     <img width="1048" alt="build-4" src="https://user-images.githubusercontent.com/75619211/112595440-72c4b300-8e30-11eb-8fd1-fccd8eb84667.PNG">


   * Publish Artifact Task.
     <img width="1105" alt="build-5" src="https://user-images.githubusercontent.com/75619211/112595442-735d4980-8e30-11eb-845e-2918c182a3ac.PNG">
   

  * Build pipeline yaml file. 
     ```
      pool:
        name: Azure Pipelines
        demands: npm
   
      steps:
      - task: Npm@1
        displayName: 'npm install'
        inputs:
          workingDir: 'NotificationService-client'
          verbose: true
          customEndpoint: 'CSEO Coherence NPM Feed, M365 NPM Feed'
   
      - task: Npm@1
        displayName: 'npm build'
        inputs:
          command: custom
          workingDir: 'NotificationService-client'
          verbose: false
          customCommand: 'run build'
          customEndpoint: 'CSEO Coherence NPM Feed, M365 NPM Feed'

      - task: ArchiveFiles@2
        displayName: 'Archive Files'
        inputs:
          rootFolderOrFile: 'NotificationService-client/build'
          archiveFile: '$(Build.ArtifactStagingDirectory)/nsbuild.zip'

      - task: PublishBuildArtifacts@1
        displayName: 'Publish Artifact: nsdrop'
        inputs:
          ArtifactName: nsdrop

     ```


## Release Pipeline
   Pelase follow the steps below to setup release pipeline. 
   
   * Create an Agent Job for notification service client release.
     <img width="1093" alt="release-1" src="https://user-images.githubusercontent.com/75619211/112595535-912aae80-8e30-11eb-8b49-31ab20693507.PNG">


   * Extract files task to extract the artifact published in build pipeline.
     <img width="1108" alt="release-2" src="https://user-images.githubusercontent.com/75619211/112595540-925bdb80-8e30-11eb-9e42-dcff79bac02f.PNG">


   * Tokenize tokens in configuration, this step is required to replace config values in config.js file based on release environment. The value for tokens must already be added in variables in the release-pipeline.
     <img width="1101" alt="release-3" src="https://user-images.githubusercontent.com/75619211/112595544-92f47200-8e30-11eb-89b0-ab162809e7f8.PNG">


   * Azure CLI task to deploy the client code to Azure Storage Account.  
     In the inline-script, please provide the Storage Account name value for key --account-name. 
     <img width="1082" alt="release-4" src="https://user-images.githubusercontent.com/75619211/112595546-938d0880-8e30-11eb-8e99-fcba2a925abd.PNG">

  
   * Release pipeline yaml file.
     ```
      steps:
      - task: AzureCLI@2
        displayName: 'Azure CLI '
        inputs:
          azureSubscription: '<subscriptoin-name>'
          scriptType: bash
          scriptLocation: inlineScript
          inlineScript: 'az storage blob upload-batch -d "\$web" --account-name "<storage-account-name>" "$(System.DefaultWorkingDirectory)/_NotificationServiceClient-GithubCI/unzip/nsbuild/build/"'
          workingDirectory: '$(System.DefaultWorkingDirectory)/nsbuild/dist'

      ```
   
  * Add following variables in azure pipeline for providing configuratios to be replace in config.js file. 
    <img width="932" alt="release-Variables" src="https://user-images.githubusercontent.com/75619211/112599061-6a22ab80-8e35-11eb-88e9-041ca587e606.PNG">

    In the above variables, all the endpoints are absolute url from Notification Handler service.
    ApiScope: This will be the scope we have defined under AAD App for Notification Service Provider. 
    ClientID: This will be ClientId/AppId of AAD App created for Notification Service Client.
    RecordsPerPage: This represent the no. of records per page displayed in mailbox history ui. 

