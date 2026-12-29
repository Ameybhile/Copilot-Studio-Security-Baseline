# CSB-01: Everyone signs in before they chat

> No agent uses the **No authentication** option. The only exception is a public agent that holds only public information and has written approval.

| | |
|---|---|
| **When** | First |
| **Status** | The data policy control is available. The newer setting, **Authentication for agents**, is in preview. |
| **Origin** | Adapted from PP-CS-001 and PP-CS-002 |

## Why it matters

- With **No authentication**, anyone who has the link can chat with the agent. The agent can't tell one person from another, so it can't limit its answers to what each person may see.
- New agents start with **Authenticate with Microsoft**, which is safe. The risk is a maker who switches it off later.

## How to set it

1. In the Power Platform admin center, go to **Security** > **Identity and access** > **Authentication for agents**. Pick the environment group or environment, then select **Set up**.
2. Choose **Require Entra authentication**. For the strictest option, choose **Require Microsoft authentication**.
3. Keep the older control too. In your data policy, block **Chat without Microsoft Entra ID authentication in Copilot Studio**. When both controls apply, the stricter one wins.
4. For any agent that uses **Authenticate manually**, turn on **Require users to sign in**.

## How to check it

- Download the Power Platform inventory. No agent should show **None** for authentication, except approved public agents.
- In a test agent, try to select **No authentication**. It should not be available.
- Turn on the alert [agent-opened-up.kql](../detections/agent-opened-up.kql).

**Evidence to keep:** The inventory download, and a screenshot of the setting for each environment group.

## Watch out for

- A published agent that breaks the rule stops answering users until someone fixes it. List the affected agents before you turn this on.
- **Require Entra authentication** also blocks manual sign-in with generic OAuth 2.
- The inventory shows the published version of an agent. It doesn't show a change that is still in draft.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | OWASP asks for strict access control. Sign-in is what makes access per person possible. |
| OWASP Top 10 for Agentic Applications (2026) | ASI03 Identity and Privilege Abuse | Without sign-in, unknown people can use the agent's access, and nobody can tell who did what. |
| NIST AI RMF 1.0 | MEASURE 2.7 Evaluate security and resilience | The check gives written evidence of who can reach each agent. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Configure authentication for agents (preview)](https://learn.microsoft.com/en-us/power-platform/admin/security/configure-authentication-controls-for-agents)
- [Configure user authentication in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configuration-end-user-authentication)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Agent inventory fields](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-agent-inventory)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
