# CSB-06: No passwords or keys inside an agent

> Nobody types a password, key or token into an agent's instructions, topics or tools.

| | |
|---|---|
| **When** | Next |
| **Status** | Available. |
| **Origin** | New in this project |

## Why it matters

- Anyone who can edit the agent can read a key that is typed into it.
- Instructions can leak. OWASP says to keep secrets out of them.

## How to set it

1. Store each secret in Azure Key Vault and use it through an environment variable.
2. Cover this in maker training, and check for it before an agent goes to production.

## How to check it

- Search exported solutions for words such as `key`, `secret`, `password` and `Bearer`.
- If you have Microsoft Agent 365, run Microsoft's hunting query for hard-coded credentials. See [ready-made hunting queries](../detections/README.md#ready-made-hunting-queries).

**Evidence to keep:** The search results for each production agent, with the date.

## Watch out for

- If you find a secret, change it as well as removing it. Someone may already have a copy.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM07 System Prompt Leakage | OWASP's first step here is to keep sensitive data out of system prompts. |
| OWASP Top 10 for Agentic Applications (2026) | ASI03 Identity and Privilege Abuse | A leaked key gives an attacker the agent's access without using the agent. |
| NIST AI RMF 1.0 | MEASURE 2.7 Evaluate security and resilience | The search is a repeatable security test with a recorded result. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Use environment variables for Azure Key Vault secrets](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables-azure-key-vault-secrets)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)
- [Microsoft's hunting queries for AI agents](https://github.com/Azure/Azure-Sentinel/tree/master/Hunting%20Queries/AI%20Agents)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
