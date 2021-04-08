## Pre-requisite

To create Azure DevOps Build pipeline with this git hub repo, below are the pre-requisites
1. Have active github personal account
1. Link your personal account with Microsoft Organization Git-hub account. Refer to this [link](https://docs.opensource.microsoft.com/tools/github/accounts/linking.html) for linking your personal account to an organization
1. If you don't want to link your account to Organization, for some reasons. Fork the Repo to your account. But, you have to manually sync the new updates to this notification-provider Repository.([https://github.com/microsoft/notification-provider/wiki/Syncing-a-forked-repo](https://github.com/microsoft/notification-provider/wiki/Syncing-a-forked-repo))

## Create a Azure DevOps pipeline
1. Create a new pipeline in Azure DevOps and select Github as shown below

 ![](https://user-images.githubusercontent.com/18652526/114020091-d3220e80-988c-11eb-8a3e-227e7da85f09.png)

2. Authorize the github login using the same personal Account linked to Microsoft Organization account
3. Once login is successful you will be taken back to the Azure pipelines page. Select **All Repositories** from the drop down(If you have forked the repo, you would be able to see under **My Repositories** only)
![](https://user-images.githubusercontent.com/18652526/114020492-46c41b80-988d-11eb-8289-d7d96bad8603.png)

4. Search for notification-provider Repository and select the repository

![](https://user-images.githubusercontent.com/18652526/114021128-f8fbe300-988d-11eb-8f1e-a5eb77a11595.png)

5. Select Existing Azure Pipelines Yaml file

![](https://user-images.githubusercontent.com/18652526/114021378-424c3280-988e-11eb-8861-d57deb14a7ff.png)

6. Select Main branch and Yaml file as shown below

![](https://user-images.githubusercontent.com/18652526/114021690-95be8080-988e-11eb-9fda-5fa757f2f795.png)

7. Save and run the pipeline