# RealVNC Portal Logs to Azure Log Analytics (Azure Function App)

A serverless, one-click deployable version of the RealVNC portal audit-log forwarder. It runs on a timer in an Azure Functions Flex Consumption plan (Python 3.12), authenticates to Azure with a managed identity, reads the RealVNC API keys from Key Vault, and ingests audit events into a Log Analytics custom table through a Direct Data Collection Rule.

> Would you rather run it on-prem with cron or Jenkins? Use the legacy script in [`../Portal_Logs_2_Log_Analytics/`](../Portal_Logs_2_Log_Analytics/).

## Deploy

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2F0xNekobasu%2FRealVNC_Logs_2_Log_Analytics%2Fmain%2FPortal_Logs_2_Log_Analytics_FunctionApp%2Finfra%2Fazuredeploy.json/createUIDefinitionUri/https%3A%2F%2Fraw.githubusercontent.com%2F0xNekobasu%2FRealVNC_Logs_2_Log_Analytics%2Fmain%2FPortal_Logs_2_Log_Analytics_FunctionApp%2Finfra%2FcreateUiDefinition.json)

### Prerequisites

- An existing Log Analytics workspace. This template does not create one, so deploy into the same resource group as your workspace.
- A region that supports the [Flex Consumption plan](https://learn.microsoft.com/azure/azure-functions/flex-consumption-how-to#view-currently-supported-regions).
- RealVNC portal API credentials (`accessKey` and `accessKeyId`).

### What gets deployed

Everything goes into one resource group, and everything except the Log Analytics workspace is created for you:

| Resource | Purpose |
| --- | --- |
| `Microsoft.OperationalInsights/workspaces/tables` | The `RealVNC_PortalLogs_CL` custom table in your existing workspace |
| `Microsoft.Insights/dataCollectionRules` (`kind: Direct`) | Schema and the `timestamp` to `TimeGenerated` transform. It exposes its own logs-ingestion endpoint, so there is no separate DCE |
| `Microsoft.KeyVault/vaults` (plus 2 secrets) | Stores the RealVNC API key and key id |
| `Microsoft.Storage/storageAccounts` (plus container) | Host and deployment storage (identity-based, no shared keys) |
| `Microsoft.Insights/components` | Application Insights (workspace-based) |
| `Microsoft.Web/serverfarms` (`FC1`) | The Flex Consumption plan |
| `Microsoft.Web/sites` | The Python 3.12 function app with a system-assigned identity |
| 3 x `roleAssignments` | Storage Blob Data Owner, Key Vault Secrets User, and Monitoring Metrics Publisher (on the DCR) |
| `Microsoft.Web/sites/extensions/onedeploy` | Pulls `released-package.zip` and activates the code |

Resource names follow the pattern `<appNamePrefix>-<kind>-<6-char-hash>`, so repeated deployments do not collide.

### Parameters

| Parameter | Default | Notes |
| --- | --- | --- |
| `appNamePrefix` | none | Your common name. 2 to 11 letters or numbers, prefixed to every resource |
| `logAnalyticsWorkspaceName` | none | Name of the existing workspace in this resource group |
| `rvncApiKey` / `rvncApiKeyId` | none | RealVNC credentials (securestring, stored in Key Vault) |
| `scheduleNcrontab` | `0 */10 * * * *` | Timer cadence, editable later as an app setting |
| `lookbackMs` | `900000` | First-run lookback in milliseconds. Keep it at or above the schedule interval |
| `pythonVersion` | `3.12` | `3.11` or `3.12` |
| `packageUri` | latest GitHub release | URL of `released-package.zip` |
| `maximumInstanceCount` / `instanceMemoryMB` | `40` / `2048` | Flex Consumption scale settings |

### CLI deploy (alternative to the button)

```bash
az deployment group create \
  --resource-group <rg-with-your-workspace> \
  --template-file Portal_Logs_2_Log_Analytics_FunctionApp/infra/azuredeploy.json \
  --parameters appNamePrefix=realvnc \
               logAnalyticsWorkspaceName=<workspace> \
               rvncApiKey=<accessKey> \
               rvncApiKeyId=<accessKeyId>
```

## Changing the schedule

Edit the `SCHEDULE_NCRONTAB` application setting on the function app. There is no need to redeploy. For example, `0 */10 * * * *` runs every 10 minutes (the default), `0 */1 * * * *` runs every minute, and `0 0 * * * *` runs hourly.

## How duplicates are avoided (watermark and checkpoint)

Log Analytics has no primary key and no upsert, so naively re-pulling overlapping time windows would create duplicate rows. To avoid that, the function keeps a checkpoint blob (`checkpoints/realvnc-watermark.json` in the function's storage account). It records the last ingested event time along with the unique RealVNC event `id`s seen at that exact millisecond. Each run pulls from `lastTimestamp` (inclusive, so same-millisecond events are never missed) and skips any `id` it has already ingested. The watermark only advances after a successful upload, so a failed run safely re-pulls next time.

- `LOOKBACK_MS` is now only the first-run bootstrap window, meaning how far back to reach when there is no checkpoint yet. The default is `900000` (15 minutes).
- If the checkpoint store is ever unavailable, the function falls back to the `LOOKBACK_MS` window and logs a warning (at-least-once delivery). As cheap defence in depth, you can still de-duplicate by `id` at query time: `RealVNC_PortalLogs_CL | summarize arg_max(TimeGenerated, *) by id`.
- To re-pull from scratch, for example after a gap, delete the checkpoint blob. The next run bootstraps from `LOOKBACK_MS`.

## App settings

| Setting | Source |
| --- | --- |
| `RVNC_API_KEY`, `RVNC_API_KEY_ID` | Key Vault references (`@Microsoft.KeyVault(...)`) |
| `DCR_IMMUTABLE_ID`, `DCE_ENDPOINT` | Set from the Direct DCR (immutable id and logs-ingestion endpoint) |
| `SCHEDULE_NCRONTAB` | Timer cadence. `LOOKBACK_MS` is the first-run bootstrap window |
| `AzureWebJobsStorage__accountName` / `__credential` | Identity-based host storage, also used for the checkpoint blob |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | Monitoring |

## Local development

```bash
cd Portal_Logs_2_Log_Analytics_FunctionApp
python -m venv .venv && . .venv/Scripts/activate   # Windows; use bin/activate on *nix
pip install -r requirements.txt
cp local.settings.json.example local.settings.json   # fill in your values
func start
```

`DefaultAzureCredential` uses your Azure CLI or VS Code sign-in locally, and the managed identity once it is running in Azure. To ingest locally, you need the Monitoring Metrics Publisher role on the DCR.
