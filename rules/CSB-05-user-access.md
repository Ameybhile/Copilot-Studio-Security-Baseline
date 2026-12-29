# CSB-05: Tools use the user's own access

> When an agent uses a tool, the tool runs with the access of the person who is chatting, not the person who built the agent.

| | |
|---|---|
| **When** | Next |
| **Status** | Available as an environment setting. The environment group rule is in preview. |
| **Origin** | New in this project |

## Why it matters

- A maker can connect a tool with their own account. Everyone who chats with the agent then borrows the maker's access. A junior employee could read or change things that only the maker is allowed to.
- Both kinds of credentials are allowed by default, so an admin has to choose.

## How to set it

1. For one environment, go to **Manage** > **Environments** > your environment > **Settings** > **Product** > **Features**. Under **Control maker credential options**, select only **End-user credentials**.
2. For an environment group, open the group's **Rules** tab, select **Add rules**, then **Control maker credential options (preview)**.
3. If you can't do that yet, find **Sharing agents with embedded maker credentials** on the same **Features** page and choose the option that blocks sharing.

## How to check it

- Open each tool in a sample of agents. Under **Details**, **Authentication** should say **End user**.
- Sign in as a test user with little access. Ask the agent for something only the maker can see. It should ask you to sign in, or refuse.

**Evidence to keep:** A screenshot of the setting for each environment, and the result of the test-user check.

## Watch out for

- The change is immediate. Users will be asked to sign in to connected services, so warn them first.
- Agents that run on a schedule or react to events will fail, because no user is there to sign in. Keep them in their own environment group. See [CSB-11](CSB-11-autonomous-agents.md).
- Blocking the sharing of agents with maker credentials doesn't undo sharing that already happened.
- Computer use is an exception. It starts with the maker's credentials. See [CSB-12](CSB-12-computer-use-and-code.md).

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP says to run tools in the user's context, with the fewest permissions needed. |
| OWASP Top 10 for Agentic Applications (2026) | ASI03 Identity and Privilege Abuse | This risk includes inherited credentials. The rule removes them. |
| NIST AI RMF 1.0 | MAP 4.2 Document risk controls for each component | It is a documented control on how each tool gets its access. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Control maker-provided credentials for authentication](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-no-maker-authentication)
- [Configure sharing agents with embedded maker credentials](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-sharing-agents-embedded-maker-credentials)
- [Add tools to custom agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
