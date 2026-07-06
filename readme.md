# RealVNC Portal Logs to Azure Log Analytics

This project pulls RealVNC portal audit logs and forwards them into a Microsoft Log Analytics custom table (`RealVNC_PortalLogs_CL`), so you can query them alongside the rest of your security data.

It started life as a Python script that ran on a cron job on a machine of your choosing. It now also comes as an Azure Function you can deploy in one click, which is handy if you are feeding a SIEM.

There are two ways to run it, and both write the same schema, so you can switch between them without touching your queries.

## Azure Function App (recommended)

A serverless, one-click deployable version. An ARM template stands up everything you need: the custom table, a Direct DCR, Key Vault, storage, Application Insights, a Flex Consumption Python 3.12 function app, and the managed identity role assignments. The only thing it does not create is your Log Analytics workspace, since you almost certainly already have one.

It runs on a timer (every 10 minutes by default), authenticates to Azure with a managed identity, and keeps the RealVNC secrets in Key Vault.

See [`Portal_Logs_2_Log_Analytics_FunctionApp/`](Portal_Logs_2_Log_Analytics_FunctionApp/) for the Deploy to Azure button and the full instructions.

## Legacy on-prem script

The original standalone Python script, which is a good fit if you would rather run it on-prem via cron, Jenkins, or any other scheduler. It authenticates with a service principal (client secret), reads its settings from a `.env` file, and expects you to have created the DCE, DCR, and custom table by hand.

See [`Portal_Logs_2_Log_Analytics/`](Portal_Logs_2_Log_Analytics/).
