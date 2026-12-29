# CSB-15: Every agent has an identity and an owner

> Every agent is on a list with an active owner, a backup owner and a purpose. Someone reviews its permissions, and agents nobody uses are retired.

| | |
|---|---|
| **When** | First |
| **Status** | Available. Since May 2026, every new agent gets a Microsoft Entra Agent ID automatically. |
| **Origin** | Adapted from PP-CS-010 (the inventory part) |

## Why it matters

- When a maker leaves, the agent keeps running with its access, and nobody watches it.
- An agent identity shows which connectors the agent can call. Security teams can see this in Microsoft Entra without opening the agent.

## How to set it

1. Download the inventory from **Manage** > **Inventory**. Add a backup owner, a purpose and a review date for each agent.
2. In the Microsoft Entra admin center, open each agent identity and review its API permissions.
3. For high-risk agents, use Conditional Access on those permissions, for example to require a known network location.
4. Find older agents that have no Entra Agent ID, and plan their move.
5. Every month, find agents whose owner has left and agents nobody has used for 30 days. Give them a new owner, block them or delete them.

## How to check it

- Every agent in the inventory has an owner whose account is active.
- Pick five agents. For each permission, ask the owner why it's needed.

**Evidence to keep:** The inventory with owners and review dates, and notes from the permission review.

## Watch out for

- Classic chatbots aren't in the inventory. Look for them in **Manage** > **Copilot Studio** > **Classic chatbots**.
- Deleting an agent also deletes its Entra Agent ID. Save your evidence first.
- Don't turn off the enterprise app **Microsoft Copilot Studio agent identity blueprint**. New agent identities and environment copies would fail.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | No direct match | |
| OWASP Top 10 for Agentic Applications (2026) | ASI03 Identity and Privilege Abuse | A reviewed identity limits what the agent can do and shows who approved it. |
| OWASP Top 10 for Agentic Applications (2026) | ASI10 Rogue Agents | An agent without an owner can drift with nobody to notice. |
| NIST AI RMF 1.0 | GOVERN 1.6 Keep an inventory of AI systems | It is the inventory of AI systems. |
| NIST AI RMF 1.0 | GOVERN 1.7 Retire AI systems safely | Unused agents are retired in a planned way. |
| NIST AI RMF 1.0 | GOVERN 2.1 Make roles and responsibilities clear | Each agent has a named person responsible. |
| ISO/IEC 42001 Annex A | A.4.2 Resource documentation | It documents what each agent is made of. |
| ISO/IEC 42001 Annex A | A.3.2 AI roles and responsibilities | It names who is responsible. |

## Sources

- [Power Platform inventory](https://learn.microsoft.com/en-us/power-platform/admin/power-platform-inventory)
- [Agent inventory fields](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-agent-inventory)
- [Microsoft Entra Agent IDs for Copilot Studio agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-use-entra-agent-identities)
- [Reassign ownership of orphaned agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-api-reassign-ownership-orphaned-agent)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
