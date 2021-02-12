> Please follow this after the steps in the [Deployment Wiki](https://github.com/microsoft/notification-provider/wiki/Deployment) have been completed.

## Key Vault settings
* Key Vault is not included as part of the ARM Template deployment. Please utilize any existing Key Vault, or create a new one.
* In the Key Vault, add the App registration in the Access Policy for all 3 Applications for Get and List for secrets and also wrap and unwrap for keys. Refer below snips: 

![image](https://user-images.githubusercontent.com/40478560/103343973-4ad4e600-4ab3-11eb-93f4-6b6ff1caf5af.png)


![image](https://user-images.githubusercontent.com/40478560/103344067-8bccfa80-4ab3-11eb-8863-129d5a2eabf7.png)

## Encryption Settings
* Make sure the user running the program has the above access provisioned in the key vault for their identity.
* Create a new key in the Key Vault as show below:

![image](https://user-images.githubusercontent.com/40478560/103344232-0269f800-4ab4-11eb-9f29-de5bff8c8b90.png)

* Once the key is created, copy the Key URL and replace it in the code below.

![image](https://user-images.githubusercontent.com/40478560/103344293-2fb6a600-4ab4-11eb-8f53-6edccc916a09.png)

```C#
var cryptClient = new CryptographyClient(new Uri("https://keyvaultname.vault.azure.net/keys/cspRSA/5eed852d7ce046239eb1dd996edfab53"), new DefaultAzureCredential());
```
* Use the sample [here](https://microsoftit.visualstudio.com/OneITVSO/_git/HR-HRS-SS-CSP-NotificationSamples?version=GBmaster&path=%2Fsamples%2FNotificationProvider.Samples%2FKeyProtector)_(Microsoft Employees only)_ to generate a new AES Key and wrap the key, which should be stored in keyvault. Run the program and take the values of `keyValuetoPutInKeyVault` and `IVValuetoPutInKeyVault` from the below code
```C#
class Program
    {
        static async Task Main(string[] args)
        {
            Aes aes = Aes.Create();   
            var cryptClient = new CryptographyClient(new Uri("https://keyvaultname.vault.azure.net/keys/cspRSA/5eed852d7ce046239eb1dd996edfab53"), new DefaultAzureCredential());            
            var wrappedKey = cryptClient.WrapKey(JsonWebKeyEncryptionAlgorithm.RSA15, aes.Key);
            var keyValuetoPutInKeyVault = Convert.ToBase64String(wrappedKey.EncryptedKey);
            var wrappedIV = cryptClient.WrapKey(JsonWebKeyEncryptionAlgorithm.RSA15, aes.IV);
            var IVValuetoPutInKeyVault = Convert.ToBase64String(wrappedIV.EncryptedKey);
            //test unwrap
            var unwrappedKey = cryptClient.UnwrapKey(JsonWebKeyEncryptionAlgorithm.RSA15, Convert.FromBase64String(keyValuetoPutInKeyVault));
            var unwrappedIV = cryptClient.UnwrapKey(JsonWebKeyEncryptionAlgorithm.RSA15, Convert.FromBase64String(IVValuetoPutInKeyVault));
        }
    }
```
* Create a new secrets in keyvault with names as `NotificationEncryptionKey` and `NotificationEncryptionIntialVector` with values `keyValuetoPutInKeyVault` and `IVValuetoPutInKeyVault` from above step respectively.
* Also, create the below secrets in the Key Vault. A new Azure App Configuration is created as part of the deployment which would be used to store all the configuration settings. Please provide that connection string in secret `AzureAppConfigConnectionstring` as mentioned below.
```
AzureAppConfigConnectionstring: <Azure app configuration connection string>
StorageAccountConnectionString: <Storage account connection string>
MSGraphSettingClientId : <Client ID for which send.mail permissions is granted>
MSGraphSettingClientCredential: <Client Secret for which send.mail permissions is granted>
CosmosDBURI:<URI of CosmosDB(eg. https://docdb.documents.azure.com:443/). Required, only if you are using Cosmos DB as Storage>
CosmosDBKey:<Primary Key of CosmosDB. Required, only if you are using Cosmos DB as Storage>
```

## Notification Service App Configuration
The Below settings have to be configured for the Notification Services to be up and running. Refer to the Configuration section of web apps to see the settings or `appsettings.json` of Notification Handler and Notification Service or `functionSettings.json` of Notification Queue Processor if you are referring the code base.

The below settings are to be configured for **all the three apps, i.e., Notification Handler, Notification Service and Notification Queue Processor**
```yaml
  "ApplicationInsights": {
    "InstrumentationKey": "__InstrumentationKey__",
    "ComponentId": "__ComponentId__",
    "ComponentName": "__ComponentName__",
    "Service": "__Service__",
    "ServiceLine": "__ServiceLine__",
    "ServiceOffering": "__ServiceOffering__",
    "TraceLevel": "Information"
  },
  "EnvironmentSetting": {
    "EnvironmentType": "__EnvironmentType__" //Either Pre-prod/PROD
  },
  "KeyVault": {
    "SecretUri": "https://<<kv>>.vault.azure.net/",
    "RSAKeyUri": "__RSAKeyUri__"    
  },
  "KeyVaultConfigRefreshDurationSeconds": "120",
  "CosmosDB": {    
    "Database": "__CosmosDBDatabase__",
    "Container": "__CosmosDBContainer__"
  },
  "StorageAccount": {    
    "BlobContainerName": "__BlobContainerName__",
    "MailTemplateTableName": "__MailTemplateTableName__"
  },
  "StorageType": "__StorageType__" // Should be StorageAccount or DocumentDB
```

The below settings are to be configured for Notification handler and Notification Service

```yaml
"BearerTokenAuthentication": {
    "ValidAudiences": "<Valid client Ids separated by semicolon>", // required to get the calls authenticated
    "Authority": "https://login.microsoftonline.com/microsoft.onmicrosoft.com",
    "Issuer": "https://sts.windows.net/72f988bf-86f1-41af-91ab-2d7cd011db47/"
  },
  "UserTokenSetting": {   // This may not be required if you are not using Graph API as provider
    "Authority": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47",
    "ClientId": "<Client Id for which graph permission was provided>"
  },
  "RetrySetting": {
    "MaxRetries": "__MaxRetries__",
    "TransientRetryCount": "__TransientRetryCount__"
  },
"NotificationProviderType": "<DirectSend or Graph depending on your provider type.>",
"AllowedMaxResendDurationInDays": "<Maximum DateTime range allowed for resend using resend api with DateTime Range>"
"MailSettings": "[{\"ApplicationName\":\"<Your app name>\",\"MailOn\":true,\"SendForReal\":<false if you are using dev or UAT environment and don't want send notifications to actual users & true if you are using prod environment and want to send to actual users>,\"ToOverride\":\"<The to address to which emails can be sent if SendForReal setting is false, would be considered only if SendForReal is false>\"}]"
```
> Please note, the last setting above has to be the same in Notification Handler and Notification Service.

The below settings are to be **configured for Notification Handler**
```yaml
"AllowedMaxResendDurationInDays": "__AllowedMaxResendDurationInDays__"
```

The below settings are to be **configured for Notifications Queue Processor**
```yaml
"Authority": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47",
"ClientId": "__ClientID__", // This is required to communicate with the notification service
"ClientSecret": "__ClientSecret__",
"HttpTimeOutInSeconds": "500",
"NotificationServiceEndpoint": "__https://<notificationservicedeployed>.azurewebsites.net/__"
```
The below settings can be copied to the local.settings.json of Notifications Queue Processor - Azure function **for local debugging purposes**.
```yaml
{
  "Values": {
"ApplicationInsights": {
    "InstrumentationKey": "__InstrumentationKey__",
    "ComponentId": "_ComponentIdFromServiceTree_",
    "ComponentName": "__ComponentName__",
    "Service": "__Service__",
    "ServiceLine": "__ServiceLine__",
    "ServiceOffering": "__ServiceOffering__",
    "TraceLevel": "__TraceLevel__"
    },
   "EnvironmentSetting": {
    "EnvironmentType": "_Environment__PPE_or_PROD"
    },
    "StorageType": "__StorageType__", // Should be StorageAccount or DocumentDB
    "NotificationServiceEndpoint": "https://<__notificationservice__>.azurewebsites.net",
    "KeyVaultConfigRefreshDurationSeconds": "__RefershDuration__",
    "KeyVault": {    
      "SecretUri": "https://<<kv>>.vault.azure.net/"
    }
    "AzureWebJobsStorage": "__AzureWebJobsStorage__", 
    "Authority": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47",
    "ClientId": "__ClientID__",
    "ClientSecret": "__ClientSecret__",
    "FUNCTIONS_EXTENSION_VERSION": "~3",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",
    "HttpTimeOutInSeconds": "500",
    "WEBSITE_NODE_DEFAULT_VERSION": "10.14.1",
    "WEBSITES_ENABLE_APP_SERVICE_STORAGE": "false"
  },
  "IsEncrypted": false
}
```

## Direct Send Configuration Settings
### Required Application Settings for Notification Service:
#### Required Secrets in Key-Vault
Head on to your key-vault created for your applications.

Add secret Name **ApplicationAccounts** with Value in below format:
```yaml
[
  {
    "ApplicationName": {your application name},
    "ValidAppIds": {semi-colon separated client-ids which can be used for authentication}
  }
]
```

In **Azure App Service Configuration**, add below 

```
NotificationProviderType                 - DirectSend
DirectSendSetting:DisplayName            - <Service Account Display Name>
DirectSendSetting:SmtpPort               - 25
DirectSendSetting:SmtpServer             - _<SmtpServer_provided_by_directSendTeam_after_successful_onboarding>_
DirectSendSetting:FromAddressDisplayName - <serviceaccount_given_while_onboarding>
DirectSendSetting:FromAddress            - <subdomain account_given_while_onboarding. For eg. csp@serice.microsoft.com>
```
The following configurations have to be updated in the App Settings of **Notification Service**, if you want to run the service **locally**.
```yaml
"NotificationProviderType": "DirectSend"
"DirectSendSetting": {
    "DisplayName": "<Service Account Display Name>",
    "SmtpPort": "<SmtpPort>",
    "SmtpServer": "<SmtpServer>",
    "FromAddress": "<subdomain account_given_while_onboarding. For eg. csp@serice.microsoft.com>",
    "FromAddressDisplayName":"<serviceaccount_given_while_onboarding>"
  }
```
### Required Application Settings for Notification Handler
The following configurations have to be updated in the App Settings of **Notification Handler**
`NotificationProviderType - DirectSend`

### Required Application Settings for NotificationsQueueProcessor
The following configurations have to be updated in the App Settings of **NotificationsQueueProcessor**. This enabled faster processing of email notifications
`AzureFunctionsJobHost__extensions__queues__batchSize   - 16`

## Graph API configuration Settings
### Required Secrets in Key-Vault
Head on to your key-vault created for your applications.

Add secret Name **ApplicationAccounts** with Value in below format:
```yaml
[
  {
    "ApplicationName": {your application name},
    "ValidAppIds": {semi-colon separated client-id which has graph mail.send permission},
    "FromOverride": {service account user name which has "Send-As" permission which will appear in From when email will be sent},
    "Accounts": [
      {
        "AccountName": "SA1",
        "PrimaryPassword": "<mandatory>",
        "SecondaryPassword": "<optional>",
        "IsEnabled": <true-if it has to be used, false-if the account shouldn't be used> 
      },
      {
        "AccountName": "SA2",
        "PrimaryPassword": "<mandatory>",
        "SecondaryPassword": "<optional>",
        "IsEnabled": <true-if it has to be used, false-if the account shouldn't be used> 
      }
    ]
  }
]
```

[Procuring mail-box with Send-As permission](https://github.com/microsoft/notification-provider/wiki/Onboarding-to-Notification-Providers#procuring-a-mail-box-and-configuring-send-as-permission) explains how to create a new mail box and grant the send-as permission. If for example, a new mailbox  mailbox@microsoft.com has been created and its address has to be overriden with your application's from address which is frombox@microsoft.com, please configure like below.
```yaml
"fromoverride": "frombox@microsoft.com",
"Accounts": [
    {                 
        "AccountName": "mailbox@microsoft.com",         
        "PrimaryPassword": "",           
        "SecondaryPassword": "",        
        "IsEnabled": true    
    }
```

### Required Application Settings in Notification Handler and Notification Service
The following configurations have to be updated in the Azure App Service Configuration for both **Notification Handler and Notification Service**
```
NotificationProviderType         - Graph
MSGraphSetting:Authority         - https://login.windows.net/{0}
MSGraphSetting:ClientCredential  - <ClientSecret of AAD app for which graph mail.send has been consented>
MSGraphSetting:ClientId          - <ClientId of AAD app for which graph mail.send has been consented>
MSGraphSetting:GraphResourceId   - https://graph.microsoft.com
MSGraphSetting:GraphAPIVersion   - v1.0
MSGraphSetting:SendMailUrl       - me/sendMail
MSGraphSetting:TenantId          - 72f988bf-86f1-41af-91ab-2d7cd011db47
MSGraphSetting:UserAssertionType - urn:ietf:params:oauth:grant-type:jwt-bearer
MSGraphSetting:EnableBatching    - true
MSGraphSetting:BatchRequestUrl   - $batch
MSGraphSetting:BatchRequestLimit - 4
```
For local debugging, give the below settings in **appsettings.json**
```yaml
"NotificationProviderType": "Graph"

  "MSGraphSetting": {
    "Authority": "https://login.windows.net/{0}",
    "ClientCredential": "<ClientSecret of AAD app for which graph mail.send has been consented>",
    "ClientId": "<ClientId of AAD app for which graph mail.send has been consented>",
    "GraphResourceId": "https://graph.microsoft.com",
    "GraphAPIVersion": "v1.0",
    "SendMailUrl": "me/sendMail",
    "TenantId": "72f988bf-86f1-41af-91ab-2d7cd011db47",
    "UserAssertionType": "urn:ietf:params:oauth:grant-type:jwt-bearer",
    "EnableBatching": "true",
    "BatchRequestUrl": "$batch",
    "BatchRequestLimit": "4"
  }
```
>**Note:** If _EnableBatching_ is configured as false, notifications are sent individually and If it is set as true, the value present in _BatchRequestLimit_ setting would be used to send those many notifications in a single batch request to the graph API. The **maximum** value of _BatchRequestLimit_ is 4 and it is recommended to set this to 4 for better performance.