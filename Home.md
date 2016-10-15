## How to access data in Google Tag Manager
IDs are provides as a field. To access single values you need to parse it via dataLayer variable in GTM. 

1. Create DataLayer variable
2. Use version 2 of dataLayer and a path uniqueid.0 for client ID
3. Path uniqueid.1 for user ID
4. Create tag for Google Analytics
5. Use trackid custom event as a trigger.

You can use these data as custom dimensions in Google Analytics, Piwik or send to your CRM.