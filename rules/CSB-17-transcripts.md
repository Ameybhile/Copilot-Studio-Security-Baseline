# CSB-17: Conversations are kept briefly and read by few

> Chat transcripts have an agreed retention period, and only named people can read them.

| | |
|---|---|
| **When** | Later |
| **Status** | Available. |
| **Origin** | Adapted from PP-CS-010 (the transcript part) |

## Why it matters

- People type private things into a chat. A transcript can hold health details, pay questions or passwords.
- Transcripts also help with investigations, so the answer isn't always to delete everything.

## How to set it

1. Go to **Manage** > **Environments** > your environment > **Settings** > **Product** > **Features** > **Copilot Studio agents**. Decide whether owners and editors may see transcripts, and whether to save them in Dataverse at all.
2. Give the **Bot Transcript Viewer** role only to people who need it.
3. A built-in job deletes transcripts that are more than a month old. If you need a different period, replace that job.

## How to check it

- List everyone who has the **Bot Transcript Viewer** role.
- Find the oldest transcript in each environment. It should be inside the agreed period.

**Evidence to keep:** The list of people with the role, and the agreed retention period with who approved it.

## Watch out for

- Turning off saving breaks some reports that use transcripts. It can take up to 24 hours to stop.
- Copilot Studio keeps its own copy for up to 28 days. This setting doesn't change that.

## Framework links

| Framework | Item | Why it fits |
|---|---|---|
| OWASP Top 10 for LLM Applications (2025) | LLM02 Sensitive Information Disclosure | Transcripts hold sensitive information, so access and retention matter. |
| OWASP Top 10 for Agentic Applications (2026) | No direct match | |
| NIST AI RMF 1.0 | MEASURE 2.10 Examine privacy risk | It deals with the privacy risk in stored conversations. |
| ISO/IEC 42001 Annex A | No direct match | |

## Sources

- [Control transcript access and retention](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-transcript-controls)
- [Conversation transcripts in Power Apps](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-transcripts-powerapps)

Checked on 29 December 2026. [Back to all rules](../README.md#the-rules)
