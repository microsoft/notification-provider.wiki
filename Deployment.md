## Create the Required Azure Resources using ARM Templates
There are two ways you can deploy the resources

* One by cloning/forking the [Notification Service](https://github.com/microsoft/notification-provider) repository, creating build pipeline and pointing those build artifacts in your release definition or You could create a release definition that points to the artifacts from our build definition.

* Create the resources using **Deploy to Azure** button from [here](https://github.com/microsoft/notification-provider/blob/main/README.md#benefits-of-notification-provider) **or** clone the ARM Templates from [here](https://github.com/microsoft/notification-provider/tree/main/NotificationService/NotificationService.IaaC) and create a Azure Pipelines or Github Actions release to deploy. Please check a reference release [here](https://microsoftit.visualstudio.com/OneITVSO/_release?definitionId=15101) _(Microsoft Employees only)_ **or** you could _Export_ that reference release pipeline and create a new release pipeline by selecting _Import release pipeline_ and editing the release definition as per your choice.

Your ARM Template deployment Release in Azure Pipelines would look like this.

1. Use *ARM template deployment* task 
2. Select *Azure Resource Manager Connection*, *Subscription*, *Resource group* and *Location* as shown below.

![image](https://user-images.githubusercontent.com/40478560/103342900-afdb0c80-4ab0-11eb-8309-e6471407b9fe.png)

3. Browse the Template and template json and provide the values for ARM Template parameters ash shown below(Here it is reading from Release Variables, but you can hard code too) and edit the release definition variables as per your choice.
![image](https://user-images.githubusercontent.com/18652526/108166545-59866380-711a-11eb-8a94-f0e20379ad4d.png)

The resources will be prefixed with the value present in AppName variable. For example if the AppName is given as **cspnotificationarmcd**, then following resources will be created:

```
cspnotificationarmcd-NotificationHandler
cspnotificationarmcd-NotificationService
cspnotificationarmcd-Function
cspnotificationarmcd-NotificationAppPlan
cspnotificationarmcd-appInsights
```
Apart from the above, one storage account and one azure app configuration will be created with the name given in variable section for StorageName and ConfigStoreName respectively. Please note that the storagename should be unique and has 3-24 characters.
The variables are:

![image](https://user-images.githubusercontent.com/40478560/107917065-5742ce80-6f8d-11eb-9e8c-c052eed0f517.png)

## Deploying Notification Service in your Azure Subscription
After the Azure Resources are created from the ARM Template above, please follow the below steps to deploy the Notification Service to the resources.
* Create a Azure DevOps Build/Github Action using the YML Template [here](https://github.com/microsoft/notification-provider/blob/main/NotificationService-CI.yml). Please check this build [here](https://microsoftit.visualstudio.com/OneITVSO/_build?definitionId=30070) for reference. _(Microsoft Employees only)_. Refer to this [link](https://github.com/microsoft/notification-provider/wiki/Configure-Azure-DevOps-Build-pipeline) for creating a AzureDevOps Build pipeline pointing to this repo.
* Create a release to deploy the artifacts created from the build above. Refer to the Release pipeline [here](https://microsoftit.visualstudio.com/OneITVSO/_release?_a=releases&view=mine&definitionId=15238) _(Microsoft Employees only)_ for Reference or Export that reference release pipeline and create a new release pipeline by selecting Import release pipeline and editing the release definition as per your choice. Please provide the Service connection to your Azure Subscription. There would be 6 stages of the pipeline as shown below(3 for Pre-Prod and 3 for Prod):

![image](https://user-images.githubusercontent.com/40478560/103343321-d77ea480-4ab1-11eb-928e-c98f83923d26.png)

![image](https://user-images.githubusercontent.com/40478560/103343347-e36a6680-4ab1-11eb-9eaf-bd7d42eb8557.png)

* Once the release is configured, build and deploy the artifacts.
> Please follow [Configuration](https://github.com/microsoft/notification-provider/wiki/Configuration) after the above steps have been completed.