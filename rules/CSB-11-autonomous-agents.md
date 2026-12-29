# CSB-11: Agents that start by themselves are kept apart

> Event triggers are blocked everywhere except in one environment group for approved autonomous agents.

| | |
|---|---|
| **When** | Next |
| **Status** | Available in the commercial cloud. Not available in GCC or GCC High. |
| **Origin** | New in this project |

## Why it matters

- An event trigger starts the agent without a person, for example when an email arrives. Whoever writes the email also writes part of the agent's input.
- Event triggers can use only the maker's credentials. A maker with wide access therefore creates an agent with wide access.

## How to set it

1. In your main data policy, block the **Microsoft Copilot Studio** connector. Makers then can't add event triggers.
2. Create a separate environment group for approved autonomous agents. Leave its environments out of the main data policy. Give them a policy that allows this connector and keeps the other blocks.
3. In that group, build the connections with a dedicated account that has only the access the agent needs. Don't use someone's everyday account.
4. Set a monthly credit limit for each agent, with a hard stop. A loop then can't run up a large bill.

## How to check it

- In a normal environment, try to add an event trigger. A message should name the data policy that blocks it.
- List every agent with a trigger, its owner, its connection account and its credit limit.

**Evidence to keep:** The list of approved autonomous agents, and the access held by each connection account.

## Watch out for

- This rule pulls against [CSB-05](CSB-05-user-access.md). If you block maker credentials in the same environment, these agents stop working. That's why they need their own group.
- The same connector controls automated evaluations that use signed-in accounts, so those stop too.
- Credit limits aren't instant, and they don't stop the flows that the agent calls.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP warns about giving a system more freedom to act than it needs. |
| OWASP Top 10 for LLM Applications (2025) | LLM10 Unbounded Consumption | The credit limit caps how much a runaway agent can use. |
| OWASP Top 10 for Agentic Applications (2026) | ASI03 Identity and Privilege Abuse | It limits the access that comes with the maker's credentials. |
| OWASP Top 10 for Agentic Applications (2026) | ASI08 Cascading Failures | A separate group keeps one failure from spreading. |
| NIST AI RMF 1.0 | MAP 3.5 Define human oversight | It decides where an agent may act without a person. |
| ISO/IEC 42001 Annex A | A.9.4 Intended use of the AI system | It keeps autonomous agents to the use they were approved for. |

## Sources

- [Event triggers overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-triggers-about)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Manage Copilot Credits and capacity](https://learn.microsoft.com/en-us/power-platform/admin/manage-copilot-studio-messages-capacity)
- [Control maker-provided credentials for authentication](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-no-maker-authentication)
- [Copilot Studio for US Government customers](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-gcc)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
