# CSB-09: Sensitive files stay protected when an agent reads them

> Agents read company files through SharePoint or Dataverse, with the user's own permissions. Files with the highest sensitivity labels are off limits to agents.

| | |
|---|---|
| **When** | Later |
| **Status** | Available, but only for some sources. |
| **Origin** | New in this project |

## Why it matters

- An agent makes it easy to find a file that was shared too widely years ago. The agent isn't breaking a rule. It shows a problem that was already there.
- Microsoft Purview labels still count when an agent reads a file. If a label encrypts the file, the user needs the rights to view it and to extract from it.

## How to set it

1. Before you connect a SharePoint site, check who can open it. Remove access for "everyone".
2. Turn on sensitivity labels for Office files in SharePoint and OneDrive.
3. In Microsoft Purview, create a data loss prevention policy for the **Microsoft 365 Copilot** location. Use it to stop agents from processing files with your highest labels.
4. Prefer SharePoint to uploaded files. Microsoft documents label support for SharePoint, OneDrive and Dataverse.

## How to check it

- Sign in as a test user who can't open a certain file. Ask the agent about it. It should not reveal anything.
- Ask about a file with a blocked label. The agent should not use it.

**Evidence to keep:** The access review for each connected site, and the results of both tests.

## Watch out for

- The label policy works only when the source is SharePoint and the agent runs in Teams, SharePoint or Microsoft 365 Copilot.
- Cleaning up SharePoint access takes longer than any setting here. Start with the sites that agents already use.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | It limits which data the agent can show to each person. |
| OWASP Top 10 for LLM Applications (2025) | LLM08 Vector and Embedding Weaknesses | OWASP asks for retrieval that respects permissions, and for data to be classified. |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | MEASURE 2.10 Examine privacy risk | It tests whether personal or sensitive data can leak through the agent. |
| ISO/IEC 42001 Annex A | A.4.3 Data resources | The site review records which data each agent uses. |

## Sources

- [Use Microsoft Purview with Copilot Studio](https://learn.microsoft.com/en-us/purview/ai-copilot-studio)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
