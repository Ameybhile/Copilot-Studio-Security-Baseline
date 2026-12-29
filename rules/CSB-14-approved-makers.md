# CSB-14: Only approved makers build agents, and in the right place

> Only people in an approved group can build agents. Live agents run in a production environment, never in the default one.

| | |
|---|---|
| **When** | Next |
| **Status** | Available. |
| **Origin** | Adapted from PP-CS-008 |

## Why it matters

- Everyone with a license can build in the default environment. Agents built there are hard to find and harder to control.
- A small, trained group of makers makes every other rule here easier to apply.

## How to set it

1. Create separate environments for building, testing and production. Don't build agents in the default environment.
2. Assign a Microsoft Entra security group to each one, with only the people who need it.
3. Give the **Environment Maker** role only to people who build agents.
4. In **Manage** > **Tenant settings**, turn on **Environment routing**. It sends new makers to their own developer environment instead of the default one. It is a premium feature and is off by default.
5. Move agents to production as solutions, and require an approval first.

## How to check it

- Sign in as someone outside the group. They should not be able to create an agent in these environments.
- In the inventory, look for published agents in the default environment. There should be none.
- Turn on the alert [agent-created-in-unapproved-environment.kql](../detections/agent-created-in-unapproved-environment.kql).

**Evidence to keep:** The members of each group with a review date, and the list of agents in each environment.

## Watch out for

- Don't rely on the tenant setting **Copilot Studio authors**. It gives a group access, but it doesn't remove access that people already have through a license or a role.
- You can't assign a security group to the default environment or to developer environments.
- Find out who already builds agents before you start, or their work will stop.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | No direct match | |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | GOVERN 2.1 Make roles and responsibilities clear | It makes clear who may build and who approves. |
| ISO/IEC 42001 Annex A | A.3.2 AI roles and responsibilities | It assigns roles for building and approving agents. |
| ISO/IEC 42001 Annex A | A.6.2.5 AI system deployment | It adds an approval before an agent goes live. |

## Sources

- [Copilot Studio access outside the authors security group](https://learn.microsoft.com/en-us/troubleshoot/power-platform/copilot-studio/licensing/authors-access)
- [Environment routing](https://learn.microsoft.com/en-us/power-platform/admin/default-environment-routing)
- [Work with Power Platform environments](https://learn.microsoft.com/en-us/microsoft-copilot-studio/environments-first-run-experience)
- [Power Platform environments overview](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
