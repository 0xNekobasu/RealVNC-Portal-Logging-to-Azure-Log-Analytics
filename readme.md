# RealVNC Portal Logs to Azure Log Analytics

This project pulls RealVNC portal audit logs and forwards them into a Microsoft Log Analytics custom table (`RealVNC_PortalLogs_CL`), so you can query them and run additional analytics on them.

There are two ways to run it, and both write the same schema, so you can switch between them without touching your queries.

## Azure Function App (recommended)

A serverless, one-click deployable version. An ARM template stands up everything you need: 
- Custom table in Log Analytics 
- Azure Monitor Data collection rule
- Key Vault
- Storage
- Application Insights
- Flex Consumption Python 3.12 function app 
- managed identity role assignments. 

This does not create your Log Analytics workspace, please ensure you have one prior to deployment.

It runs on a timer (every 10 minutes by default), authenticates to Azure with a managed identity, and keeps the RealVNC secrets in Key Vault.

See [`Portal_Logs_2_Log_Analytics_FunctionApp/`](Portal_Logs_2_Log_Analytics_FunctionApp/) for the Deploy to Azure button and the full instructions.

## On-prem script

A standalone Python script, if you would rather run it on-prem via cron, Jenkins, or any other scheduler. It authenticates with a service principal (client secret), reads its settings from a `.env` file, and expects you to have created the DCE, DCR, and custom table by hand.

See [`Portal_Logs_2_Log_Analytics/`](Portal_Logs_2_Log_Analytics/).
