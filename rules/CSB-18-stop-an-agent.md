# CSB-18: Someone can stop a bad agent quickly

> At least two people on call can block an agent. They practice it twice a year.

| | |
|---|---|
| **When** | First |
| **Status** | Available. |
| **Origin** | New in this project |

## Why it matters

- When an agent leaks data or sends wrong messages, stopping it comes first. The investigation comes second.
- Blocking is safer than deleting. You can undo it, and the agent stays there for the investigation.

## How to set it

1. In the Power Platform admin center, go to **Manage** > **Inventory**, select the agent, then select **Block**.
2. Give at least two people on call the admin role they need for this. The Power Platform API needs a Global, AI or Power Platform administrator.
3. Write down who decides, who to tell, and how to unblock the agent.
4. Optional: let a security playbook block an agent through the Power Platform API.

## How to check it

- Block a test agent and time it. Users should lose access in every channel. Makers can still open and test the agent in Copilot Studio.

**Evidence to keep:** The date of each practice, the time it took and who did it.

## Watch out for

- Blocking works only on published agents.
- It doesn't undo what the agent already did. Check what it sent, and change any secrets it used.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | No direct match | |
| OWASP Top 10 for Agentic Applications (2026) | ASI10 Rogue Agents | It contains an agent that has gone wrong. |
| OWASP Top 10 for Agentic Applications (2026) | ASI08 Cascading Failures | It stops a fault from spreading to other tools and agents. |
| NIST AI RMF 1.0 | MANAGE 2.4 Be able to switch the system off | It is the way to switch an agent off, with named people responsible. |
| NIST AI RMF 1.0 | MANAGE 4.3 Handle and communicate incidents | The plan says who decides and who is told. |
| ISO/IEC 42001 Annex A | A.8.4 Communication of incidents | The plan says who to tell. |

## Sources

- [Power Platform inventory](https://learn.microsoft.com/en-us/power-platform/admin/power-platform-inventory)
- [Quarantine agents with the Power Platform API](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-api-quarantine)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
