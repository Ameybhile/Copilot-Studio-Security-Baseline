# CSB-10: A person confirms before anything important happens

> Before an agent sends, pays, deletes or changes access, a person confirms it.

| | |
|---|---|
| **When** | Next |
| **Status** | Available. You set it for each tool. |
| **Origin** | New in this project |

## Why it matters

- Agents can misread a request, and people can trick them. A confirmation is the last chance to stop a bad action.
- The setting is off by default for each tool.

## How to set it

1. Open the tool's page. Under **Details**, set **Ask the end user before running** to **Yes** for every tool that sends, pays, deletes or changes access.
2. For the most serious actions, add an approval by a second person in the flow behind the tool. The person in the chat may be the one who is being tricked.

## How to check it

- List every tool that changes something. Each one should be set to **Yes** or have an approval step.
- Run one action from start to finish and refuse it. Nothing should change.

**Evidence to keep:** The list of tools with their setting, and the result of the refusal test.

## Watch out for

- Too many questions make people click yes without reading. Ask only for actions that matter.
- The consent card that users see the first time an agent uses a connector is not the same thing. It doesn't ask before each action.
- Agents that start by themselves have no user to ask. They need an approval step in the flow. See [CSB-11](CSB-11-autonomous-agents.md).

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP asks for a person to approve high-impact actions. |
| OWASP Top 10 for LLM Applications (2025) | LLM01 Prompt Injection | OWASP also lists human approval as a defense against prompt injection. |
| OWASP Top 10 for Agentic Applications (2026) | ASI02 Tool Misuse and Exploitation | It stops a tool from being misused without anyone noticing. |
| OWASP Top 10 for Agentic Applications (2026) | ASI09 Human-Agent Trust Exploitation | Clear, rare questions make blind approval less likely. |
| NIST AI RMF 1.0 | MAP 3.5 Define human oversight | It defines when a person must step in. |
| ISO/IEC 42001 Annex A | A.9.2 Processes for responsible use of AI systems | It is a process for responsible use. |

## Sources

- [Add tools to custom agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent)
- [Bypass connector consent cards for an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-connector-consent-bypass)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
