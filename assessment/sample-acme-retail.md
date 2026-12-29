# Sample report: Acme Retail

Acme Retail is a made-up company, and so is everything in this report. It shows what a finished assessment can look like.

**Checked:** 43 agents in five environments, against the 18 rules.

## Short answer

Acme has three serious gaps. Fix these first:

1. **Nine agents lend out their maker's access ([CSB-05](../rules/CSB-05-user-access.md)).** One of them shows customer orders to 300 store staff through a manager's account.
2. **Two agents are open without sign-in ([CSB-01](../rules/CSB-01-sign-in.md)).** One of them holds a supplier price list.
3. **One agent has a live API key typed into it ([CSB-06](../rules/CSB-06-no-secrets.md)).** Anyone who can edit the agent can read the key.

Acme also couldn't notice a bad agent or stop one. Nobody gets alerts ([CSB-16](../rules/CSB-16-logging.md)), and nobody knew how to block an agent ([CSB-18](../rules/CSB-18-stop-an-agent.md)).

## Results

| Result | Number | Rules |
|---|---|---|
| Met | 3 | [CSB-02](../rules/CSB-02-channels.md), [CSB-11](../rules/CSB-11-autonomous-agents.md), [CSB-17](../rules/CSB-17-transcripts.md) |
| Partly met | 8 | [CSB-01](../rules/CSB-01-sign-in.md), [CSB-06](../rules/CSB-06-no-secrets.md), [CSB-07](../rules/CSB-07-approved-tools.md), [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-09](../rules/CSB-09-sensitive-files.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md), [CSB-14](../rules/CSB-14-approved-makers.md), [CSB-15](../rules/CSB-15-identity-and-owner.md) |
| Not met | 6 | [CSB-04](../rules/CSB-04-sharing.md), [CSB-05](../rules/CSB-05-user-access.md), [CSB-10](../rules/CSB-10-confirmation.md), [CSB-13](../rules/CSB-13-runtime-checks.md), [CSB-16](../rules/CSB-16-logging.md), [CSB-18](../rules/CSB-18-stop-an-agent.md) |
| Doesn't apply | 1 | [CSB-03](../rules/CSB-03-website-token.md) |

## Every gap, most serious first

| Rule | Rating | What we found | Fix | Owner | Due |
|---|---|---|---|---|---|
| [CSB-01](../rules/CSB-01-sign-in.md) | High | 41 of 43 agents require sign-in. Two test agents don't, and one of them holds a supplier price list. | Block both agents. Then require Entra sign-in in every environment. | Power Platform team | Week 1 |
| [CSB-06](../rules/CSB-06-no-secrets.md) | High | Most secrets are in Azure Key Vault. One agent has a live API key typed into a topic. | Change the key and move it to Key Vault. | Agent owner | Week 1 |
| [CSB-05](../rules/CSB-05-user-access.md) | High | Nine agents run tools with the maker's account. One shows customer orders to 300 store staff through a manager's account. | Move the nine agents to the user's own access. Then turn off maker credentials. | Agent owners | Week 4 |
| [CSB-18](../rules/CSB-18-stop-an-agent.md) | Medium | Nobody knew how to block an agent. | Give two people on call the right role. Practice on a test agent. | Security team | Week 1 |
| [CSB-04](../rules/CSB-04-sharing.md) | Medium | Six agents are shared with the whole company. Nobody reviewed them, and no limits are set. | Review the six agents. Allow at most 20 viewers outside production. | Power Platform team | Week 4 |
| [CSB-10](../rules/CSB-10-confirmation.md) | Medium | Five agents can send email or update records. None of them asks first. | Turn on the confirmation for those tools. | Agent owners | Week 4 |
| [CSB-15](../rules/CSB-15-identity-and-owner.md) | Medium | The inventory was downloaded once. Four agents belong to people who have left. | Give the four agents new owners. Repeat the check every month. | Power Platform team | Week 4 |
| [CSB-16](../rules/CSB-16-logging.md) | Medium | Purview auditing is on. Dataverse auditing is off, and nobody gets alerts. | Turn on Dataverse auditing and the three alerts. Run the first monthly test. | Security team | Week 4 |
| [CSB-07](../rules/CSB-07-approved-tools.md) | Medium | Web calls are blocked. MCP servers aren't, and three agents use a server that nobody approved. | Approve or remove the server. Try advanced connector policies with a pilot group. | Security team | Week 8 |
| [CSB-08](../rules/CSB-08-untrusted-content.md) | Medium | Web search is off in production. Twelve agents have no written instructions. | Write instructions for the twelve agents and run the hidden-instruction test. | Agent owners | Week 8 |
| [CSB-09](../rules/CSB-09-sensitive-files.md) | Medium | Sensitivity labels are on. Two SharePoint sites that agents use are open to everyone. | Fix access to both sites. | Site owners | Week 8 |
| [CSB-14](../rules/CSB-14-approved-makers.md) | Medium | Makers are in a group. Eleven live agents are still in the default environment. | Move them to a production environment. | Power Platform team | Week 12 |
| [CSB-12](../rules/CSB-12-computer-use-and-code.md) | Low | Computer use is on in every environment, but no agent uses it. | Turn it off. | Power Platform team | Week 1 |
| [CSB-13](../rules/CSB-13-runtime-checks.md) | Low | Not set up. | Accept for now. Look again when the feature leaves preview. | Security team | Week 26 |

## Plan

- **By week 1:** Close the open doors. [CSB-01](../rules/CSB-01-sign-in.md), [CSB-06](../rules/CSB-06-no-secrets.md), [CSB-12](../rules/CSB-12-computer-use-and-code.md), [CSB-18](../rules/CSB-18-stop-an-agent.md).
- **By week 4:** Limit access and turn on the alarms. [CSB-04](../rules/CSB-04-sharing.md), [CSB-05](../rules/CSB-05-user-access.md), [CSB-10](../rules/CSB-10-confirmation.md), [CSB-15](../rules/CSB-15-identity-and-owner.md), [CSB-16](../rules/CSB-16-logging.md).
- **By week 8:** Limit what agents can reach. [CSB-07](../rules/CSB-07-approved-tools.md), [CSB-08](../rules/CSB-08-untrusted-content.md), [CSB-09](../rules/CSB-09-sensitive-files.md).
- **By week 12:** Move agents to the right place. [CSB-14](../rules/CSB-14-approved-makers.md).
- **By week 26:** Look again. [CSB-13](../rules/CSB-13-runtime-checks.md).

## One risk to accept for now

Acme doesn't check tool calls while an agent runs ([CSB-13](../rules/CSB-13-runtime-checks.md)). The feature is in preview, and Microsoft's own version needs an extra license. The other fixes reduce more risk for less money, so look at this again in six months.

## How we checked

- We downloaded the inventory and read the settings in each environment.
- We tested ten agents with an ordinary user account.
- We searched the exported solutions for keys and passwords.
- We asked the people on call to block a test agent.

The filled-in checklist is in [sample-acme-retail.csv](sample-acme-retail.csv).
