# Notification Service Overview
Notification Service is an implementation to send Email Notifications using the Graph APIs/DirectSend, and supports sending more than 10k emails in a day. This service has robust retry mechanisms and logging to ensure proper tracking of email notifications. the service also contains configurable logging and storage options to give the customer choice to prefer between different storage options.

Contributions and suggestions are most welcome! Please open issues using the issue template. Contributions to the repository are encouraged for adding new features/bug fixes and other recommendations.

## Benefits of using Notification Service
1. Uses Asynchronous processing of emails
2. Accepts email in batches
3. Extendible solution for your choice of storage and Notification Providers
4. Already supports GraphAPI/DirectSend as NotificationProviders
5. Already supports Azure Table Storage(recommended) and Cosmos DB as storage for email tracking
6. Uses Application Insights for logging, log level can be configured
7. Have different endpoints for resend/getting history/sending a single email/sending emails in batches etc.
8. Supports Attachments/Templates and more to come.
9. Supports Meeting invites with DirectSend NotificationProvider.
10. Differnt API Endpoints for Template management