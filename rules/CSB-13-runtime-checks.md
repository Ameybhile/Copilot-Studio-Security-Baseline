# CSB-13: Tool calls are checked while the agent runs

> In high-risk environments, a separate security service checks each tool call before it runs. If the service doesn't answer, the call is blocked.

| | |
|---|---|
| **When** | Later |
| **Status** | In preview, so not meant for production yet. Microsoft says its Defender version has needed a Microsoft Agent 365 license since 1 July 2026. |
| **Origin** | New in this project |

## Why it matters

- Copilot Studio already blocks many prompt attacks by itself. This adds a second check, just before each tool runs, that looks at the conversation so far.
- By default, if the service doesn't answer within one second, the tool call goes ahead.

## How to set it

1. In the Power Platform admin center, go to **Security** > **Threat detection** > **Additional threat detection**. Pick the environment and select **Set up**.
2. Allow Copilot Studio to share data with the provider, then enter the app ID and the endpoint.
3. Under **Set error behavior**, choose **Block the query** for high-risk environments.

## How to check it

- In a test environment, make the service unavailable and ask the agent to use a tool. The call should be blocked.
- Send a known bad request, such as an instruction to email data outside the company. It should be stopped.
- On the **Agents** page, look at **Protection status**. Follow up every agent that says **Needs review**.

**Evidence to keep:** The setting for each environment, and the results of both tests.

## Watch out for

- If you choose to block, a slow security service also stops real work.
- The provider receives the user's prompt, recent chat history and tool inputs. It may process them outside your region, so ask your privacy team first.
- You have to turn it on for each environment, and it covers only agents that use generative orchestration.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM01 Prompt Injection | It checks for injected instructions at the moment of action. |
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP says to check every request against policy, and not to let the model decide. |
| OWASP Top 10 for Agentic Applications (2026) | ASI01 Agent Goal Hijack | It can catch an agent that has been steered off its goal. |
| OWASP Top 10 for Agentic Applications (2026) | ASI02 Tool Misuse and Exploitation | It checks each tool call before it happens. |
| NIST AI RMF 1.0 | MEASURE 2.4 Monitor behavior in production | It watches agent behavior in production. |
| ISO/IEC 42001 Annex A | A.6.2.6 AI system operation and monitoring | It is part of monitoring the system in operation. |

## Sources

- [External threat detection for custom agents (preview)](https://learn.microsoft.com/en-us/microsoft-copilot-studio/external-security-provider)
- [Agent runtime protection status](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-agent-runtime-view)
- [Agent security moves to Microsoft Agent 365](https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/transition-agent-security-to-agent-365)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
