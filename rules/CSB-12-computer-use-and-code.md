# CSB-12: Computer use and code stay off unless approved

> An agent can't operate a computer or run code unless that agent has written approval.

| | |
|---|---|
| **When** | First |
| **Status** | Available. Code interpreter isn't offered in sovereign clouds. |
| **Origin** | New in this project |

## Why it matters

- Computer use lets an agent click and type in websites and apps. By default it isn't limited to certain sites, and it uses the maker's credentials.
- A web page can hide instructions that change what the agent does. Microsoft advises running these agents only in trusted, isolated environments.
- Code interpreter lets an agent write and run Python code. Microsoft runs the code in a sandbox without network access, so the risk is lower. It should still be a decision, not an accident.

## How to set it

1. **Computer use:** go to **Manage** > **Environments** > your environment > **Settings** > **Product** > **Features** and turn off **Computer use**.
2. **Hosted browser:** go to **Manage** > **Tenant settings** > **Hosted browser in computer use** and turn it off.
3. **Code interpreter:** it is off by default for the tenant. Leave it off until someone needs it.
4. If you approve computer use for an agent, give it a separate machine and an account with little access. Turn on **Access control** with a list of allowed sites and apps, and turn on **Enforce HTTPS**.

## How to check it

- In a test agent, go to **Tools** > **Add a tool**. **Computer use** should be greyed out.
- For each approved agent, compare the allowed sites and apps with the approval.

**Evidence to keep:** Screenshots of the switches, and the approval for each exception.

## Watch out for

- **Access control** stops the agent from acting on other sites. It doesn't stop the agent from opening them.
- Don't rely on human supervision to catch everything. Microsoft says the model may not ask for a review every time it should.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP says to avoid open-ended tools, such as running any command. |
| OWASP Top 10 for Agentic Applications (2026) | ASI05 Unexpected Code Execution | It limits when an agent can create and run code. |
| OWASP Top 10 for Agentic Applications (2026) | ASI02 Tool Misuse and Exploitation | Computer use can misuse any app it can open. Off by default removes that. |
| NIST AI RMF 1.0 | MAP 4.2 Document risk controls for each component | It records which powerful features are allowed, and for which agent. |
| ISO/IEC 42001 Annex A | A.9.4 Intended use of the AI system | The approval ties each feature to an intended use. |

## Sources

- [Administer computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/administer-computer-use)
- [Automate web and desktop apps with computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/computer-use)
- [Human supervision of computer use](https://learn.microsoft.com/en-us/microsoft-copilot-studio/human-supervision-computer-use)
- [FAQ for code interpreter](https://learn.microsoft.com/en-us/microsoft-copilot-studio/faq-code-interpreter)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
