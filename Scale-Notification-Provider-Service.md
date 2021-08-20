# Scale In/Out
  All the services in notification provider can be scaled in/out independently.
* **Notification Handler**: This service exposes endpoints to be consumed and is forefront for most of the actions such sending asynchronous notifications, managing templates, getting notifications history etc. As per the load requirement this service can be scaled in/out. The important point to note here is, whenever this service is scaled, the other services _Notification queue processor_ (Function App) and _Notification Service_ (Azure App Service) must also be scaled. 

* **Notification Service**: This service is consumed by Function App to process queued notifications. This service can be scaled in/out as per load requirement to send notifications. This service can be used to send synchronous notifications in some scenarios which requires notifications be sent immediately such as sending OTP. 

* **Notification Queue Processor**: This service consumes the notification message from queue and gets those processed with _Notification Service_. This service can be scaled in/out without any issues. No duplicate message will be processed even if this service has multiple instance running. 


# Improve notification processing
  The default batch-size for message consumption from queue using _Queue Triggered Function Apps_ (Notification Queue Processor) is 1. We can set the default batch-size of message consumption using configuration key **AzureFunctionsJobHost_extensions_queues_batchSize**. This setting will improve the notification message processing performance drastically. Please see the below table for more insights.

 