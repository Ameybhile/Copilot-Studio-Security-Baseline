# CSB-03: Website agents need a token

> Every agent on a website or in a mobile app has **Require secured access** turned on, and its secret never reaches the browser.

| | |
|---|---|
| **When** | Later. Do it first if you have website agents. |
| **Status** | Available. |
| **Origin** | Adapted from PP-CS-004 |

## Why it matters

- Without this setting, anyone who knows the agent ID can connect through the demo website and custom website channels.
- The setting checks the app, not the person. It doesn't tell you who the user is, so [CSB-01](CSB-01-sign-in.md) still applies.

## How to set it

1. In the agent, go to **Settings** > **Security** > **Web channel security** and turn on **Require secured access**.
2. Keep the secret on your server. The server swaps it for a token, and only the token goes to the browser. A token works for one conversation.
3. Use the two secrets that Copilot Studio gives you to change secrets without downtime.

## How to check it

- Try to connect with only the agent ID. It should fail.
- Search the website's code and network calls for the secret. It should not be there.

**Evidence to keep:** The failed connection test, and the date the secret was last changed.

## Watch out for

- Turning this on or off can take up to two hours to work.
- Making a new secret disconnects anyone who is still using the old one.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | It stops unknown apps from pulling answers out of the agent. |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | MEASURE 2.7 Evaluate security and resilience | The connection test is evidence that the control works. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Configure web and Direct Line channel security](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-web-security)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
