# Copilot Studio Security Baseline

18 security rules for AI agents built in Microsoft Copilot Studio. Each rule says what to do, why it matters, how to set it, how to check it, and what can go wrong when you turn it on.

**Status:** first version, December 2026. Written from Microsoft's public documentation. Not tested on a live tenant yet.

**Credit:** Ten of the rules and one alert start from [Power Platform Security Baseline](https://github.com/jusso-dev/power-platform-security-baseline) by Justin Middler. The other eight rules are new here. [CREDITS.md](CREDITS.md) shows what came from where.

## The idea

The risk of an agent comes down to four questions. The rules are grouped the same way.

```mermaid
flowchart LR
    U["People"] -->|"A. Who can reach it?"| G["Agent"]
    G -->|"B. What can it reach?"| D["Files, apps, other agents"]
    G -->|"C. What can it do?"| X["Send, change, run"]
    O["Owner and security team"] -->|"D. Who looks after it?"| G
```

## The rules

### A. Who can reach an agent

| Rule | What it says | When | Origin |
|---|---|---|---|
| [CSB-01](rules/CSB-01-sign-in.md) | Everyone signs in before they chat | First | Adapted |
| [CSB-02](rules/CSB-02-channels.md) | Agents appear only in approved places | Next | Adapted |
| [CSB-03](rules/CSB-03-website-token.md) | Website agents need a token | Later | Adapted |
| [CSB-04](rules/CSB-04-sharing.md) | Agents are shared only with people who need them | First | Adapted |

### B. What an agent can reach

| Rule | What it says | When | Origin |
|---|---|---|---|
| [CSB-05](rules/CSB-05-user-access.md) | Tools use the user's own access | Next | New |
| [CSB-06](rules/CSB-06-no-secrets.md) | No passwords or keys inside an agent | Next | New |
| [CSB-07](rules/CSB-07-approved-tools.md) | Connectors, MCP servers and web calls are blocked unless approved | Next | Adapted |
| [CSB-08](rules/CSB-08-untrusted-content.md) | Outside content is treated as untrusted | Next | Adapted |
| [CSB-09](rules/CSB-09-sensitive-files.md) | Sensitive files stay protected when an agent reads them | Later | New |

### C. What an agent can do

| Rule | What it says | When | Origin |
|---|---|---|---|
| [CSB-10](rules/CSB-10-confirmation.md) | A person confirms before anything important happens | Next | New |
| [CSB-11](rules/CSB-11-autonomous-agents.md) | Agents that start by themselves are kept apart | Next | New |
| [CSB-12](rules/CSB-12-computer-use-and-code.md) | Computer use and code stay off unless approved | First | New |
| [CSB-13](rules/CSB-13-runtime-checks.md) | Tool calls are checked while the agent runs | Later | New |

### D. Who looks after it

| Rule | What it says | When | Origin |
|---|---|---|---|
| [CSB-14](rules/CSB-14-approved-makers.md) | Only approved makers build agents, and in the right place | Next | Adapted |
| [CSB-15](rules/CSB-15-identity-and-owner.md) | Every agent has an identity and an owner | First | Adapted |
| [CSB-16](rules/CSB-16-logging.md) | Changes are recorded, and the record is tested | First | Adapted |
| [CSB-17](rules/CSB-17-transcripts.md) | Conversations are kept briefly and read by few | Later | Adapted |
| [CSB-18](rules/CSB-18-stop-an-agent.md) | Someone can stop a bad agent quickly | First | New |

## Where to start

- **First:** [CSB-01](rules/CSB-01-sign-in.md), [CSB-04](rules/CSB-04-sharing.md), [CSB-12](rules/CSB-12-computer-use-and-code.md), [CSB-15](rules/CSB-15-identity-and-owner.md), [CSB-16](rules/CSB-16-logging.md), [CSB-18](rules/CSB-18-stop-an-agent.md). List your agents, close the open doors, and make sure you can see and stop a bad agent.
- **Next:** [CSB-02](rules/CSB-02-channels.md), [CSB-05](rules/CSB-05-user-access.md), [CSB-06](rules/CSB-06-no-secrets.md), [CSB-07](rules/CSB-07-approved-tools.md), [CSB-08](rules/CSB-08-untrusted-content.md), [CSB-10](rules/CSB-10-confirmation.md), [CSB-11](rules/CSB-11-autonomous-agents.md), [CSB-14](rules/CSB-14-approved-makers.md). Limit what agents can reach and do. Start with a pilot group, because some of these changes can stop working agents.
- **Later:** [CSB-03](rules/CSB-03-website-token.md), [CSB-09](rules/CSB-09-sensitive-files.md), [CSB-13](rules/CSB-13-runtime-checks.md), [CSB-17](rules/CSB-17-transcripts.md). Add depth. These depend on licenses, on data cleanup, or on having website agents.

## Three choices behind the rules

1. **Most agents use the user's access, but agents that start by themselves can't.** No user is there to sign in. So the two kinds live in separate environment groups with different policies ([CSB-05](rules/CSB-05-user-access.md), [CSB-11](rules/CSB-11-autonomous-agents.md)).
2. **Two connector controls run side by side.** The newer one blocks everything that isn't approved. But it doesn't cover web calls, custom connectors or MCP servers that makers add themselves, so the older data policy covers those ([CSB-07](rules/CSB-07-approved-tools.md)).
3. **Changes are logged twice, and the logs are tested every month.** Researchers found that the main log missed some important changes ([CSB-16](rules/CSB-16-logging.md)).

## What's in here

| Folder | What it holds |
|---|---|
| [rules](rules) | One page for each rule |
| [threat-model](threat-model/README.md) | The rules used on a sample HR agent, before anyone builds it |
| [assessment](assessment/README.md) | A checklist, and a sample report for a made-up company |
| [detections](detections/README.md) | Three Microsoft Sentinel alerts, with test data |
| [mapping](mapping/README.md) | Links to OWASP, NIST AI RMF and ISO/IEC 42001 |

## Limits

- Nobody has tested these rules on a live tenant yet. Try each one in a test environment first.
- Microsoft changes these settings often. The menu paths come from its documentation as of 29 December 2026.
- The rules are for agents on Copilot Studio's standard harness. Agents on other harnesses may work differently.
- They don't cover network controls, encryption keys, data residency, voice agents or the rest of Power Platform. For the wider platform, use Justin's project.
- A framework link means that a rule supports that item. It doesn't mean that you comply with it.

## License

The queries are under the [MIT License](LICENSE). The text is under [CC BY 4.0](LICENSE-docs). This project isn't produced or endorsed by Microsoft, OWASP, NIST, ISO, MITRE or Justin Middler.
