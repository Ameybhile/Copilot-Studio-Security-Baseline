# Framework mapping

This page shows which framework items each rule supports. A link means that the rule helps with that item. It doesn't mean that you comply with it.

The same data is in [framework-mapping.csv](framework-mapping.csv), with one line on why each link fits.

## By rule

| Rule | OWASP LLM | OWASP Agentic | NIST AI RMF | ISO/IEC 42001 |
|---|---|---|---|---|
| [CSB-01](../rules/CSB-01-sign-in.md) Everyone signs in before they chat | LLM02 | ASI03 | MEASURE 2.7 | No direct match |
| [CSB-02](../rules/CSB-02-channels.md) Agents appear only in approved places | LLM02 | No direct match | MAP 1.1 | A.6.2.5 |
| [CSB-03](../rules/CSB-03-website-token.md) Website agents need a token | LLM02 | No direct match | MEASURE 2.7 | No direct match |
| [CSB-04](../rules/CSB-04-sharing.md) Agents are shared only with people who need them | LLM02 | No direct match | MAP 1.1 | No direct match |
| [CSB-05](../rules/CSB-05-user-access.md) Tools use the user's own access | LLM06 | ASI03 | MAP 4.2 | No direct match |
| [CSB-06](../rules/CSB-06-no-secrets.md) No passwords or keys inside an agent | LLM07 | ASI03 | MEASURE 2.7 | No direct match |
| [CSB-07](../rules/CSB-07-approved-tools.md) Connectors, MCP servers and web calls are blocked unless approved | LLM06, LLM03 | ASI02, ASI04, ASI07 | GOVERN 6.1, MANAGE 3.1 | A.10.3 |
| [CSB-08](../rules/CSB-08-untrusted-content.md) Outside content is treated as untrusted | LLM01, LLM09 | ASI01, ASI06 | MAP 4.2 | A.4.3 |
| [CSB-09](../rules/CSB-09-sensitive-files.md) Sensitive files stay protected when an agent reads them | LLM02, LLM08 | No direct match | MEASURE 2.10 | A.4.3 |
| [CSB-10](../rules/CSB-10-confirmation.md) A person confirms before anything important happens | LLM06, LLM01 | ASI02, ASI09 | MAP 3.5 | A.9.2 |
| [CSB-11](../rules/CSB-11-autonomous-agents.md) Agents that start by themselves are kept apart | LLM06, LLM10 | ASI03, ASI08 | MAP 3.5 | A.9.4 |
| [CSB-12](../rules/CSB-12-computer-use-and-code.md) Computer use and code stay off unless approved | LLM06 | ASI05, ASI02 | MAP 4.2 | A.9.4 |
| [CSB-13](../rules/CSB-13-runtime-checks.md) Tool calls are checked while the agent runs | LLM01, LLM06 | ASI01, ASI02 | MEASURE 2.4 | A.6.2.6 |
| [CSB-14](../rules/CSB-14-approved-makers.md) Only approved makers build agents, and in the right place | No direct match | No direct match | GOVERN 2.1 | A.3.2, A.6.2.5 |
| [CSB-15](../rules/CSB-15-identity-and-owner.md) Every agent has an identity and an owner | No direct match | ASI03, ASI10 | GOVERN 1.6, GOVERN 1.7, GOVERN 2.1 | A.4.2, A.3.2 |
| [CSB-16](../rules/CSB-16-logging.md) Changes are recorded, and the record is tested | LLM06 | ASI10 | MANAGE 4.1 | A.6.2.8 |
| [CSB-17](../rules/CSB-17-transcripts.md) Conversations are kept briefly and read by few | LLM02 | No direct match | MEASURE 2.10 | No direct match |
| [CSB-18](../rules/CSB-18-stop-an-agent.md) Someone can stop a bad agent quickly | No direct match | ASI10, ASI08 | MANAGE 2.4, MANAGE 4.3 | A.8.4 |

## How the links were made

- A rule is linked only when the item's description covers what the rule does. Where nothing fits, the table says so.
- The item names and numbers were checked against these sources on 29 December 2026:
  - OWASP Top 10 for LLM Applications 2025: [OWASP's own files on GitHub](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications/tree/main/2_0_vulns).
  - OWASP Top 10 for Agentic Applications 2026: [Microsoft's summary of the list](https://www.microsoft.com/en-us/security/blog/2026/03/30/addressing-the-owasp-top-10-risks-in-agentic-ai-with-microsoft-copilot-studio/), which names all ten items.
  - NIST AI RMF 1.0: [NIST's own page](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/). The short descriptions below are written for this project.
  - ISO/IEC 42001: control names from [NIST's crosswalk between the two](https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf). The standard itself is a paid document and wasn't used, so read it before you rely on these links.
- Many rules here are plain access control. ISO/IEC 42001 is about managing AI, so those rules have no direct match in it. Look at ISO/IEC 27001 for them.

## OWASP Top 10 for LLM Applications (2025)

| Item | Name | Rules |
|---|---|---|
| LLM01 | Prompt Injection | [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-10](../rules/CSB-10-confirmation.md), [CSB-13](../rules/CSB-13-runtime-checks.md) |
| LLM02 | Sensitive Information Disclosure | [CSB-01](../rules/CSB-01-sign-in.md), [CSB-02](../rules/CSB-02-channels.md), [CSB-03](../rules/CSB-03-website-token.md), [CSB-04](../rules/CSB-04-sharing.md), [CSB-09](../rules/CSB-09-sensitive-files.md), [CSB-17](../rules/CSB-17-transcripts.md) |
| LLM03 | Supply Chain | [CSB-07](../rules/CSB-07-approved-tools.md) |
| LLM04 | Data and Model Poisoning | Not covered |
| LLM05 | Improper Output Handling | Not covered |
| LLM06 | Excessive Agency | [CSB-05](../rules/CSB-05-user-access.md), [CSB-07](../rules/CSB-07-approved-tools.md), [CSB-10](../rules/CSB-10-confirmation.md), [CSB-11](../rules/CSB-11-autonomous-agents.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md), [CSB-13](../rules/CSB-13-runtime-checks.md), [CSB-16](../rules/CSB-16-logging.md) |
| LLM07 | System Prompt Leakage | [CSB-06](../rules/CSB-06-no-secrets.md) |
| LLM08 | Vector and Embedding Weaknesses | [CSB-09](../rules/CSB-09-sensitive-files.md) |
| LLM09 | Misinformation | [CSB-08](../rules/CSB-08-untrusted-content.md) |
| LLM10 | Unbounded Consumption | [CSB-11](../rules/CSB-11-autonomous-agents.md) |

Two items are outside these rules:

- **LLM04** is about poisoned training data and models. Microsoft and its partners supply the models, so no rule here covers that.
- **LLM05** is about other systems trusting what an agent writes. Check it in the systems that receive the agent's output.

## OWASP Top 10 for Agentic Applications (2026)

| Item | Name | Rules |
|---|---|---|
| ASI01 | Agent Goal Hijack | [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-13](../rules/CSB-13-runtime-checks.md) |
| ASI02 | Tool Misuse and Exploitation | [CSB-07](../rules/CSB-07-approved-tools.md), [CSB-10](../rules/CSB-10-confirmation.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md), [CSB-13](../rules/CSB-13-runtime-checks.md) |
| ASI03 | Identity and Privilege Abuse | [CSB-01](../rules/CSB-01-sign-in.md), [CSB-05](../rules/CSB-05-user-access.md), [CSB-06](../rules/CSB-06-no-secrets.md), [CSB-11](../rules/CSB-11-autonomous-agents.md), [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| ASI04 | Agentic Supply Chain Vulnerabilities | [CSB-07](../rules/CSB-07-approved-tools.md) |
| ASI05 | Unexpected Code Execution | [CSB-12](../rules/CSB-12-computer-use-and-code.md) |
| ASI06 | Memory and Context Poisoning | [CSB-08](../rules/CSB-08-untrusted-content.md) |
| ASI07 | Insecure Inter-Agent Communication | [CSB-07](../rules/CSB-07-approved-tools.md) |
| ASI08 | Cascading Failures | [CSB-11](../rules/CSB-11-autonomous-agents.md), [CSB-18](../rules/CSB-18-stop-an-agent.md) |
| ASI09 | Human-Agent Trust Exploitation | [CSB-10](../rules/CSB-10-confirmation.md) |
| ASI10 | Rogue Agents | [CSB-15](../rules/CSB-15-identity-and-owner.md), [CSB-16](../rules/CSB-16-logging.md), [CSB-18](../rules/CSB-18-stop-an-agent.md) |

## NIST AI RMF 1.0

| Item | Name | Rules |
|---|---|---|
| GOVERN 1.6 | Keep an inventory of AI systems | [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| GOVERN 1.7 | Retire AI systems safely | [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| GOVERN 2.1 | Make roles and responsibilities clear | [CSB-14](../rules/CSB-14-approved-makers.md), [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| GOVERN 6.1 | Have policies for third-party AI risk | [CSB-07](../rules/CSB-07-approved-tools.md) |
| MAP 1.1 | Document the purpose, users and setting | [CSB-02](../rules/CSB-02-channels.md), [CSB-04](../rules/CSB-04-sharing.md) |
| MAP 3.5 | Define human oversight | [CSB-10](../rules/CSB-10-confirmation.md), [CSB-11](../rules/CSB-11-autonomous-agents.md) |
| MAP 4.2 | Document risk controls for each component | [CSB-05](../rules/CSB-05-user-access.md), [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md) |
| MEASURE 2.4 | Monitor behavior in production | [CSB-13](../rules/CSB-13-runtime-checks.md) |
| MEASURE 2.7 | Evaluate security and resilience | [CSB-01](../rules/CSB-01-sign-in.md), [CSB-03](../rules/CSB-03-website-token.md), [CSB-06](../rules/CSB-06-no-secrets.md) |
| MEASURE 2.10 | Examine privacy risk | [CSB-09](../rules/CSB-09-sensitive-files.md), [CSB-17](../rules/CSB-17-transcripts.md) |
| MANAGE 2.4 | Be able to switch the system off | [CSB-18](../rules/CSB-18-stop-an-agent.md) |
| MANAGE 3.1 | Monitor and control third-party risk | [CSB-07](../rules/CSB-07-approved-tools.md) |
| MANAGE 4.1 | Monitor after launch | [CSB-16](../rules/CSB-16-logging.md) |
| MANAGE 4.3 | Handle and communicate incidents | [CSB-18](../rules/CSB-18-stop-an-agent.md) |

## ISO/IEC 42001 Annex A

| Item | Name | Rules |
|---|---|---|
| A.3.2 | AI roles and responsibilities | [CSB-14](../rules/CSB-14-approved-makers.md), [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| A.4.2 | Resource documentation | [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| A.4.3 | Data resources | [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-09](../rules/CSB-09-sensitive-files.md) |
| A.6.2.5 | AI system deployment | [CSB-02](../rules/CSB-02-channels.md), [CSB-14](../rules/CSB-14-approved-makers.md) |
| A.6.2.6 | AI system operation and monitoring | [CSB-13](../rules/CSB-13-runtime-checks.md) |
| A.6.2.8 | AI system recording of event logs | [CSB-16](../rules/CSB-16-logging.md) |
| A.8.4 | Communication of incidents | [CSB-18](../rules/CSB-18-stop-an-agent.md) |
| A.9.2 | Processes for responsible use of AI systems | [CSB-10](../rules/CSB-10-confirmation.md) |
| A.9.4 | Intended use of the AI system | [CSB-11](../rules/CSB-11-autonomous-agents.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md) |
| A.10.3 | Suppliers | [CSB-07](../rules/CSB-07-approved-tools.md) |
