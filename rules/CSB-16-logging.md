# CSB-16: Changes are recorded, and the record is tested

> Changes to an agent's sign-in, sharing and publishing are recorded in two places. Once a month, someone makes a test change and checks that both records show it.

| | |
|---|---|
| **When** | First |
| **Status** | Available, with known gaps. |
| **Origin** | Adapted from PP-CS-009 |

## Why it matters

- Datadog's researchers found that Copilot Studio didn't record some important changes in August and September 2025, such as turning off sign-in. Microsoft fixed this. In later tests, two of the events were still missing some of the time. Microsoft said it couldn't reproduce that.
- You can't be sure a log works until you test it. The second record covers gaps in the first.

## How to set it

1. **First record:** make sure auditing is on in Microsoft Purview. Look for events such as `BotCreate`, `BotUpdateOperation-BotAuthUpdate`, `BotUpdateOperation-BotShare` and `BotUpdateOperation-BotPublish`.
2. **Second record:** turn on Dataverse auditing for the environment, then for the Agent (`bot`) table and its columns.
3. Send the Dataverse log to Microsoft Sentinel with the Microsoft Dataverse connector. It arrives in the `DataverseActivity` table.
4. Turn on the three alerts in [detections](../detections/README.md).

## How to check it

- Every month, change the sign-in setting on a test agent and look for the change in both records. The [steps are here](../detections/README.md#monthly-log-test).
- Check that the alert fired.

**Evidence to keep:** A table of monthly tests: date, change made, seen in Purview, seen in Dataverse, alert fired.

## Watch out for

- Microsoft sends Dataverse activity logs for production environments only. Put the test agent in one of those.
- Dataverse audit logs use storage and are kept forever by default. Set a retention period.
- If an agent has no sign-in, its chats may leave no record of who asked what. That's one more reason for [CSB-01](CSB-01-sign-in.md).

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP says to log and monitor what tools do, to limit the damage. |
| OWASP Top 10 for Agentic Applications (2026) | ASI10 Rogue Agents | It helps you notice when someone has changed an agent. |
| NIST AI RMF 1.0 | MANAGE 4.1 Monitor after launch | It is a working plan for monitoring after launch. |
| ISO/IEC 42001 Annex A | A.6.2.8 AI system recording of event logs | It covers which events are recorded. |

## Sources

- [Datadog Security Labs: agent logging gaps in Copilot Studio](https://securitylabs.datadoghq.com/articles/copilot-studio-logging-gaps/)
- [Manage Dataverse auditing](https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing)
- [Connect Power Platform to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/business-applications/deploy-power-platform-solution)
- [DataverseActivity table reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/dataverseactivity)
- [Agent (bot) table reference](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/reference/entities/bot)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
