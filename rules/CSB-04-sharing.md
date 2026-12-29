# CSB-04: Agents are shared only with people who need them

> No agent is shared with the whole organization without a review. In personal and test environments, an agent has at most 20 viewers and no shared editors.

| | |
|---|---|
| **When** | First |
| **Status** | Available. It needs Managed Environments. |
| **Origin** | Adapted from PP-CS-007 |

## Why it matters

- Microsoft lists agents shared with the whole organization first among ten common agent misconfigurations.
- An untested agent can give wrong answers, or show data, to far more people than the maker expected.

## How to set it

1. In the Power Platform admin center, go to **Manage** > **Environments**, pick the environment, then select **Edit Managed Environments**. Open **Manage sharing**.
2. Select **Only share with individuals (no security groups)** and set **Limit number of viewers who can access each agent** to 20. The number is a starting point.
3. Clear **Let people grant Editor permissions when agents are shared**.
4. In production, allow security groups, and review the group before launch.

## How to check it

- In the inventory, look for agents shared with the entire tenant. Each one needs an approval.
- With PowerShell, read `bot-limitSharingMode`, `bot-maxLimitUserSharing` and `bot-authoringSharingDisabled` in each environment's extended settings. Apps have their own separate limits, so check the names that start with `bot-`.
- Turn on the alert [agent-shared-or-reassigned.kql](../detections/agent-shared-or-reassigned.kql).

**Evidence to keep:** The three `bot-` values for each environment, and the approval for each widely shared agent.

## Watch out for

- The limits work only for agents that require sign-in. Do [CSB-01](CSB-01-sign-in.md) first.
- The limits don't remove people who already have access. Clean those up by hand.
- A change can take up to an hour to apply.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | OWASP asks for access based on need. This limits who can ask the agent anything. |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | MAP 1.1 Document the purpose, users and setting | It ties each agent to the users it was built for. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Limit sharing](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-sharing-limits)
- [Control how agents are shared](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-sharing-controls-limits)
- [Agent inventory fields](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-agent-inventory)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
