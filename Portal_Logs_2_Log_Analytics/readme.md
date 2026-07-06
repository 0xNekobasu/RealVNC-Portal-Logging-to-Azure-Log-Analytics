# RealVNC Portal Logs to Azure Log Analytics (legacy on-prem script)

The original standalone Python script. It pulls RealVNC portal audit logs and pushes them into a Log Analytics custom table (`RealVNC_PortalLogs_CL`). Run it on whatever schedule you like with cron, Jenkins, or any other scheduler.

If you would rather not manage a machine or a scheduler, take a look at the [Azure Function App version](../Portal_Logs_2_Log_Analytics_FunctionApp/) instead. It deploys in one click and sets up the Azure side for you.

## How it works

Each run does three things:

1. Authenticates to the RealVNC portal API and gets a short-lived bearer token.
2. Pulls the audit events from the last 15 minutes, following pagination until it has them all.
3. Uploads them to Log Analytics through a Data Collection Rule, using an Azure service principal for auth.

If there are no events in the window, it logs that and exits. Activity is written to `rvncPortalLogs.log` next to the script.

> Note: the 15 minute window is fixed, so schedule the script to run every 15 minutes to avoid gaps or overlaps. Log Analytics has no upsert, so overlapping runs can create duplicate rows. If that matters to you, de-duplicate at query time with `RealVNC_PortalLogs_CL | summarize arg_max(TimeGenerated, *) by id`.

## Prerequisites

- Python 3.11 or later.
- An existing Log Analytics workspace.
- A custom table, DCE, and DCR that you have created by hand. The table schema is in [`RealVNC_PortalLogs_CL.json`](RealVNC_PortalLogs_CL.json).
- RealVNC portal API credentials (`accessKey` and `accessKeyId`).
- An Azure service principal (tenant id, client id, and client secret) with the Monitoring Metrics Publisher role on the DCR.

## Setup

Install the dependencies:

```bash
pip install -r requirements.txt
```

Provide the settings below as environment variables, or put them in a `.env` file next to the script (it is loaded automatically):

| Variable | What it is |
| --- | --- |
| `RVNC_API_KEY` | RealVNC portal `accessKey` |
| `RVNC_API_KEY_ID` | RealVNC portal `accessKeyId` |
| `VENV_AZURE_TENANT_ID` | Azure AD tenant id |
| `VENV_AZURE_CLIENT_ID` | Service principal client id |
| `VENV_AZURE_CLIENT_SECRET` | Service principal client secret |
| `DCR_IMMUTABLE_ID` | Immutable id of your Data Collection Rule |
| `DCE_ENDPOINT` | Logs ingestion endpoint of your Data Collection Endpoint |

## Running it

```bash
python3 rvncPortalLogs.py
```

To run it on a schedule, drop that command into a cron job, a Jenkins job, or whatever scheduler you already use. Every 15 minutes matches the script's time window:

```cron
*/15 * * * * cd /path/to/Portal_Logs_2_Log_Analytics && python3 rvncPortalLogs.py
```
