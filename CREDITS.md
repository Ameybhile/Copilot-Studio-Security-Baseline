# Credits

## The project this one starts from

**[Power Platform Security Baseline](https://github.com/jusso-dev/power-platform-security-baseline)** by Justin Middler, version 1.0.0 (commit `d666666`, 22 November 2026).

- His text is under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). His code is under the [MIT License](https://github.com/jusso-dev/power-platform-security-baseline/blob/main/LICENSE).
- His project has 38 settings for the whole Power Platform, a read-only checking tool and Microsoft Sentinel content. It is mapped to Australian government guidance.
- He hasn't reviewed or endorsed this project.

Three things here come from his work:

1. The idea of a baseline where each rule has a reason, a way to set it and a way to check it.
2. The starting point for ten rules, listed below.
3. The first version of the alert [agent-opened-up.kql](detections/agent-opened-up.kql).

## What changed

This version covers only Copilot Studio agents. The text is newly written, and the settings were checked again on Microsoft's site on 29 December 2026. The Australian mapping is replaced with OWASP, NIST AI RMF and ISO/IEC 42001.

| Rule here | Starting point | What changed |
|---|---|---|
| [CSB-01](rules/CSB-01-sign-in.md) Everyone signs in before they chat | PP-CS-001 and PP-CS-002 | Combined into one rule. Added the newer admin setting and a check that uses the inventory. |
| [CSB-02](rules/CSB-02-channels.md) Agents appear only in approved places | PP-CS-003 | Added the newer admin setting and what happens to live agents when a channel is blocked. |
| [CSB-03](rules/CSB-03-website-token.md) Website agents need a token | PP-CS-004 | Rewritten, with a connection test and the two-hour delay. |
| [CSB-04](rules/CSB-04-sharing.md) Agents are shared only with people who need them | PP-CS-007 | Uses the setting names that Microsoft documents for agents. Added the inventory check and the sign-in dependency. |
| [CSB-07](rules/CSB-07-approved-tools.md) Connectors, MCP servers and web calls are blocked unless approved | PP-CS-006 | Moved to advanced connector policies, which block everything that isn't approved. Added connected agents and the gap for MCP servers that makers add themselves. |
| [CSB-08](rules/CSB-08-untrusted-content.md) Outside content is treated as untrusted | PP-CS-005 | Updated to the current settings. Added the split between untrusted content and powerful tools, and a hidden-instruction test. |
| [CSB-14](rules/CSB-14-approved-makers.md) Only approved makers build agents, and in the right place | PP-CS-008 | Added environment routing, two checks, and a warning about the setting called Copilot Studio authors. |
| [CSB-15](rules/CSB-15-identity-and-owner.md) Every agent has an identity and an owner | PP-CS-010 (the inventory part) | Split from transcripts. Added agent identities, permission reviews, backup owners and retirement. |
| [CSB-16](rules/CSB-16-logging.md) Changes are recorded, and the record is tested | PP-CS-009 | Added a monthly test of both logs, the limit to production environments, and two more alerts. |
| [CSB-17](rules/CSB-17-transcripts.md) Conversations are kept briefly and read by few | PP-CS-010 (the transcript part) | Split from the inventory. Added who can read transcripts and the 28-day copy. |

These eight rules are new here:

- [CSB-05](rules/CSB-05-user-access.md) Tools use the user's own access
- [CSB-06](rules/CSB-06-no-secrets.md) No passwords or keys inside an agent
- [CSB-09](rules/CSB-09-sensitive-files.md) Sensitive files stay protected when an agent reads them
- [CSB-10](rules/CSB-10-confirmation.md) A person confirms before anything important happens
- [CSB-11](rules/CSB-11-autonomous-agents.md) Agents that start by themselves are kept apart
- [CSB-12](rules/CSB-12-computer-use-and-code.md) Computer use and code stay off unless approved
- [CSB-13](rules/CSB-13-runtime-checks.md) Tool calls are checked while the agent runs
- [CSB-18](rules/CSB-18-stop-an-agent.md) Someone can stop a bad agent quickly

The threat model, the sample assessment, two of the alerts, the test data and the monthly log test are also new.

## Other sources

| Source | Used for | License |
|---|---|---|
| Microsoft Learn and the Microsoft Security Blog | Settings, menu paths and limits. Each rule page links to its sources. | Facts only, with links |
| [Datadog Security Labs](https://securitylabs.datadoghq.com/articles/copilot-studio-logging-gaps/), by Katie Knowles | The logging gap behind [CSB-16](rules/CSB-16-logging.md) | Facts only, with a link |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | Item names and numbers | CC BY-SA 4.0 |
| [NIST AI Risk Management Framework](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) | Item numbers. The short descriptions are written for this project. | US government work |
| [MITRE ATLAS](https://atlas.mitre.org/), release 2026.12 | Technique names and numbers in the threat model | Apache 2.0 |
| [Shostack's Four Question Frame for Threat Modeling](https://github.com/adamshostack/4QuestionFrame) | The structure of the threat model | CC BY |
