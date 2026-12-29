# Detections

Three alerts for Microsoft Sentinel. They watch the Dataverse log for changes to agents, because the main audit log has missed some of these changes ([CSB-16](../rules/CSB-16-logging.md)).

| Alert | What it catches | Rules |
|---|---|---|
| [agent-opened-up.kql](agent-opened-up.kql) | Someone turned off sign-in for an agent, or let anyone chat with it | CSB-01, CSB-04 |
| [agent-shared-or-reassigned.kql](agent-shared-or-reassigned.kql) | Someone shared an agent, changed who has access, or gave it a new owner | CSB-04, CSB-15 |
| [agent-created-in-unapproved-environment.kql](agent-created-in-unapproved-environment.kql) | Someone created an agent in an environment that isn't approved for agents | CSB-14 |

## What has been tested

- The queries passed a syntax and column check with Microsoft's own KQL language service.
- They gave the expected results on made-up rows in a local KQL runner ([duckdb-kql](https://github.com/mmaitre314/duckdb-kql)).
- They haven't run on a live tenant. Check the values in your own log before you rely on them.

To try one yourself, copy a file from [tests](tests) into Microsoft's free [Log Analytics demo environment](https://portal.azure.com/#blade/Microsoft_Azure_Monitoring_Logs/DemoLogsBlade) and run it. You need a Microsoft account, but no Azure subscription. The first lines of each file say what you should see.

## Set them up

1. Turn on Dataverse auditing for the environment, then for the Agent (`bot`) table and its columns. [Microsoft's steps](https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing)
2. In Microsoft Sentinel, install the **Microsoft Business Applications** solution and connect **Microsoft Dataverse**. [Microsoft's steps](https://learn.microsoft.com/en-us/azure/sentinel/business-applications/deploy-power-platform-solution)
3. Turn on Microsoft's own rules first. These four help most:
   - Dataverse - Audit logging disabled
   - Dataverse - Audit log data deletion
   - Power Platform - DLP policy updated or removed
   - Copilot - Jailbreak Attempt Detected (in the **Microsoft Copilot** solution)
4. Put your own admin accounts and approved environments in the queries, then save each one as a scheduled rule that runs every hour.

Microsoft sends the Dataverse log for production environments only. For developer and test environments, check the Power Platform inventory instead.

## Monthly log test

A log you haven't tested is a guess. Once a month:

1. Use a test agent in a production environment. It should hold no real data.
2. Change its sign-in setting and save. For example, on an agent that uses **Authenticate manually**, turn off **Require users to sign in**.
3. Wait up to 24 hours.
4. **First record:** in Microsoft Purview, search the audit log for `BotUpdateOperation-BotAuthUpdate`.
5. **Second record:** in Microsoft Sentinel, run this query:

   ```kusto
   DataverseActivity
   | where TimeGenerated > ago(1d)
   | where EntityName =~ "bot" and Message =~ "Update"
   | project TimeGenerated, UserId, EntityId, Fields
   ```

6. Check that the alert **agent-opened-up** fired.
7. Put the setting back, and add a line to a table like this one:

   | Date | Change | Seen in Purview | Seen in Dataverse | Alert fired | Notes |
   |---|---|---|---|---|---|
   | | | | | | |

If one record misses the change, report it to Microsoft and rely on the other one until it's fixed.

## Ready-made hunting queries

Microsoft publishes [hunting queries for AI agents](https://github.com/Azure/Azure-Sentinel/tree/master/Hunting%20Queries/AI%20Agents). They run in Microsoft Defender and use the `AgentsInfo` table, which needs a Microsoft Agent 365 license.

| Query | Helps with |
|---|---|
| AI Agents - Organization-wide Shared | CSB-04 |
| AI Agents - Sharing expanded to organization-wide | CSB-04 |
| AI Agents - Hard-coded credentials in Tools or Configuration | CSB-06 |
| AI Agents - MCP Tool Configured | CSB-07 |
| AI Agents - Newly observed MCP server on existing agent | CSB-07 |
| AI Agents - Published Agents without Instructions | CSB-08 |
| AI Agents - Published Agents with Short Instructions | CSB-08 |
| AI Agents - Orphaned Agents with Disabled Owners | CSB-15 |
| AI Agents - Owner added to MCP-enabled agent | CSB-15 |
| AI Agents - Instructions changed on previously published agent | CSB-16 |
