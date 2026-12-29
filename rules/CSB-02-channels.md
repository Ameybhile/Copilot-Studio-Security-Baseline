# CSB-02: Agents appear only in approved places

> Makers can publish only to approved channels. Start with Microsoft Teams and Microsoft Copilot. Any other channel needs approval.

| | |
|---|---|
| **When** | Next |
| **Status** | The channel controls in data policies are available. The newer setting, **Agent access channels**, is in preview. |
| **Origin** | Adapted from PP-CS-003 |

## Why it matters

- The channel decides who can find the agent. Facebook, WhatsApp or a website can put an internal agent in front of the public.
- Direct Line channels are allowed by default. They include the demo website and custom websites, so someone has to block them.

## How to set it

1. In the Power Platform admin center, go to **Security** > **Identity and access** > **Agent access channels**. Pick the environment group or environment, then select **Set up**.
2. Clear every channel you haven't approved, then select **Save**.
3. Block the same channels in your data policy, for example **Direct Line channels in Copilot Studio** and **Facebook channel in Copilot Studio**. A block in either place is enough.

## How to check it

- Open the **Channels** page of a test agent. Blocked channels should be unavailable, with a reason shown.
- In the inventory, compare each agent's channels with your approved list.

**Evidence to keep:** A screenshot of the allowed channels for each environment group, and the approval for each extra channel.

## Watch out for

- If a live agent uses a channel that you block, it stops working there.
- If you allow no channels, nobody can publish anything.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | Fewer places to reach the agent means fewer ways for internal answers to leak. |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | MAP 1.1 Document the purpose, users and setting | It records the setting each agent is meant to run in. |
| ISO/IEC 42001 Annex A | A.6.2.5 AI system deployment | It sets a condition that an agent must meet before it goes live. |

## Sources

- [Configure channel publishing and connected agent access (preview)](https://learn.microsoft.com/en-us/power-platform/admin/security/configure-channel-connected-agent-publishing)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Agent inventory fields](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-agent-inventory)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
