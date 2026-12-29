# CSB-07: Connectors, MCP servers and web calls are blocked unless approved

> An agent can use only the connectors, actions, MCP servers, skills, web addresses and other agents on an approved list.

| | |
|---|---|
| **When** | Next |
| **Status** | Available, except **ACP-only mode** and the connected agents setting, which are in preview. |
| **Origin** | Adapted from PP-CS-006 |

## Why it matters

- Each tool is a way for the agent to act or to send data out. If someone tricks the agent, the damage is limited to the tools it has.
- An MCP server can offer many tools at once, and someone outside your team may run it.

## How to set it

1. **Ready-made connectors and MCP servers:** go to **Manage** > **Environment groups** > your group > **Rules** > **Advanced connector policies**. Add what you approve and remove what you don't need. Save, then select **Publish rules**. Everything else is blocked, including new connectors.
2. **Actions:** for each connector, allow only the actions you need, such as read but not delete.
3. **Web calls, custom connectors and MCP servers that makers add themselves:** advanced connector policies don't cover these yet, so use a data policy. Block **HTTP**, or allow only named addresses with endpoint filtering. Do the same for custom connectors.
4. **Skills:** go to **Security** > **Data and privacy** > **Skills in Copilot Studio** and turn off what you don't use.
5. **Other agents:** go to **Copilot** > **Settings** > **Connected Agents Copilot Studio** and turn connections off where you don't need them.

## How to check it

- In a test agent, try to add a connector that isn't on the list, a ready-made MCP server, and an MCP server by its web address. All three should be blocked.
- Review the approved list every quarter. Write down who owns each entry and why it's needed.

**Evidence to keep:** The approved list with owners and review dates, and the result of the blocked-connector test.

## Watch out for

- The list starts with some connectors already on it. Review those too.
- An MCP server that a maker adds by its web address becomes a custom connector. It isn't covered by the approved list in step 1, only by the data policy in step 3.
- You can block a whole MCP server, but not one tool inside it. Approve a server only if you accept all of its tools.
- Don't switch to **ACP-only mode** while you still need data policies for web calls, custom connectors or event triggers. That mode ignores data policies.
- Start with a pilot group. Apps and flows in the group also lose any connector that isn't on the list.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM06 Excessive Agency | OWASP says to limit tools, limit what each tool can do, and avoid open-ended ones such as fetching any URL. |
| OWASP Top 10 for LLM Applications (2025) | LLM03 Supply Chain | OWASP says to vet suppliers. The people behind connectors and MCP servers are suppliers. |
| OWASP Top 10 for Agentic Applications (2026) | ASI02 Tool Misuse and Exploitation | Fewer and narrower tools leave less to misuse. |
| OWASP Top 10 for Agentic Applications (2026) | ASI04 Agentic Supply Chain Vulnerabilities | It controls which outside tools and servers can get in. |
| OWASP Top 10 for Agentic Applications (2026) | ASI07 Insecure Inter-Agent Communication | Where connections between agents are off, there are no messages between agents to tamper with. |
| NIST AI RMF 1.0 | GOVERN 6.1 Have policies for third-party AI risk | It is a written policy for third-party tools. |
| NIST AI RMF 1.0 | MANAGE 3.1 Monitor and control third-party risk | The quarterly review monitors them. |
| ISO/IEC 42001 Annex A | A.10.3 Suppliers | It covers how suppliers of tools are approved and reviewed. |

## Sources

- [Advanced connector policies](https://learn.microsoft.com/en-us/power-platform/admin/advanced-connector-policies)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Connect your agent to an existing MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent)
- [Configure skills in the Power Platform admin center](https://learn.microsoft.com/en-us/power-platform/admin/skills-copilot-studio-rule)
- [Configure channel publishing and connected agent access (preview)](https://learn.microsoft.com/en-us/power-platform/admin/security/configure-channel-connected-agent-publishing)
- [Microsoft Security Blog: common agent misconfigurations (February 2026)](https://www.microsoft.com/en-us/security/blog/2026/02/12/detecting-and-mitigating-common-agent-misconfigurations/)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
