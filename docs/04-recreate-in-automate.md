# 04 – Recreate in Quick Automate

First complete [doc 01](01-prerequisites-and-connectors.md). Then create the automation project **inside the `ai-aws-digest` group**, so it can use the AWS AI Digest Space and the AWS Knowledge MCP connector.

## Building with AI: expect some variation

In plan mode, Quick Automate builds the automation through a conversation with an AI assistant, so the exact flow is not deterministic. Depending on the session, it may:

- propose a slightly different plan, or split or merge steps and actions (for example, combining the filename and file creation steps)
- use different names for steps, actions or variables
- ask follow-up questions, for example which Space, connector or agent mode to use, or ask you to confirm the plan before building it
- need a few rounds of refinement before the result matches this repo

That's expected. What matters is the **result**: an automation that matches [doc 02](02-automation-steps.md) and passes the [Test your setup](#test-your-setup) checklist. If plan mode goes off track, describe the difference in a follow-up message (for example *"use the AWS Knowledge MCP connector in the agent step"*) rather than starting over.

## Single prompt (plan mode)

Paste this whole prompt into Quick Automate plan mode. It creates the complete automation, including the inline research agent and its full instruction, so you don't need a second paste.

````text
Create an automation called "AWS AI Weekly Digest" that generates a weekly AWS AI news digest and publishes it to a Quick Space. Build it with these steps:

STEP 1 – Calculate the previous week's date range (code block)
- From today's date, calculate the previous full week: start_date = last Monday, end_date = the Sunday after it.
- Format both as YYYY-MM-DD and set period_type = "weekly".
- Log the date range.

STEP 2 – Research, format and publish

2.1 Inline agent (agents.agents.use_inline_agent), Pro mode.
Tools: External Search (search, web_fetch) and the "AWS Knowledge MCP" connector.
Use exactly this instruction for the agent:

"""
You are an expert AWS AI/ML news researcher. Your task is to find the latest AWS AI news and announcements published between {start_date} and {end_date}.

Search for news across these topics:
1. Amazon Bedrock updates and new features
2. Amazon Bedrock AgentCore announcements
3. Amazon SageMaker updates and new features
4. Amazon Q updates and new features
5. New AI/ML models available on AWS (new model releases, new model providers)
6. AI/ML models being deprecated or removed from AWS
7. New AI service features launched on AWS
8. Deprecated AI service features on AWS (include deprecation date, potential impact, and migration guidance)
9. AWS service renaming announcements
10. AI/ML use cases and implementations highlighted by AWS
11. AI security matters for AWS services (security incidents, vulnerabilities, security enhancements, compliance updates, and best practices)

For each news item found, provide:
- title: The headline of the news
- publication_date: Date in YYYY-MM-DD format
- summary: A detailed, human-friendly summary (2-3 sentences minimum)
- source_url: Direct link to the source
- category: One of [New Models, Deprecated Models, New AI Service Features, Deprecated Features, Service Renaming, AI Security, Use Cases & Implementations]
- For deprecated items, also include: deprecation_date, potential_impact, migration_guidance

Use the AWS Knowledge MCP tools to search AWS documentation, What's New posts and AWS blogs, and use web search for other reliable sources such as security advisories and press coverage. Be thorough and search multiple sources. Include only news from the specified date range.
"""

The agent must return JSON: {"news_items": [ {title, publication_date, summary, source_url, category, deprecation_date?, potential_impact?, migration_guidance?} ]}

2.2 Format as Markdown (code block)
- Header: "# AWS AI Weekly Digest", then "**Period: {start_date} to {end_date}**", then this intro: "This digest provides a comprehensive overview of AWS AI updates and announcements for architects working with clients. Stay informed on the latest developments across AWS AI services."
- Group the items into sections in this order: New Models, Deprecated Models, New AI Service Features, Deprecated Features, Service Renaming Information (for category "Service Renaming"), AI Security, Use Cases & Implementations. Skip empty sections.
- Each item: "### [title](source_url)", then "**Published:** publication_date", then the summary.
- Deprecated items also get "**Deprecation Date:**", "**Potential Impact:**" and "**Migration Guidance:**".
- Footer: "---" followed by "*Generated on: <current UTC timestamp> UTC*".

2.3 Generate the filename (code block): aws_ai_{period_type}_digest_{start_date}_to_{end_date}.md

2.4 Create the file (file.create_file) with file_format "Text" and the Markdown content.

2.5 Upload the file (quick_spaces.upload_file) to the "AWS AI Digest" Quick Space with the generated filename and to_replace = True.

2.6 Log: "Successfully created and uploaded digest: {filename} for period {start_date} to {end_date}"

STEP 3 – Log: "AWS AI News Digest automation completed successfully."
````

After plan mode builds the automation, open action 2.1 and check that its instruction matches the text above and that its tools are **External Search** and **AWS Knowledge MCP**.

## Incremental prompts (optional)

Use these if you'd rather build and check one step at a time. For step 2, paste the full agent instruction from [doc 03](03-agent-prompt.md).

**Step 1**
```text
Calculate the previous week's Monday-to-Sunday date range and store start_date, end_date, and period_type as variables.
```

**Step 2**
```text
Use an inline agent in pro mode with external search and the AWS Knowledge MCP connector. Have it search for AWS AI news between start_date and end_date across 11 topic areas. Return structured JSON with news_items containing title, publication_date, summary, source_url, category, and optional deprecation fields.
```

**Step 3**
```text
Format the agent's news_items into a markdown digest grouped by category. Create the file and upload it to the AWS AI Digest Quick Space with to_replace enabled. Log the result.
```

## Test your setup

Run the automation **once manually** before you schedule it. A run normally takes a few minutes.

### Expected result

A new file in the **AWS AI Digest** Space covering the previous Monday–Sunday. For example, a run on Wednesday, Dec 23, 2026 creates:

```
aws_ai_weekly_digest_2026-12-14_to_2026-12-20.md
```

### Checklist

| # | Check | If it fails |
|---|---|---|
| 1 | The run finished, and both log lines (actions 2.6 and 3) are in the run log | Open the run in Automate and find the step that failed |
| 2 | The file is in the AWS AI Digest Space with the expected name | Check that the Space is in the `ai-aws-digest` group and the runner can write to it |
| 3 | The header shows the correct **Period** (previous Monday to Sunday) | Check the date calculation in step 1 |
| 4 | It has several sections. Not all seven appear every week, but New Models and New AI Service Features almost always do | Check that the agent has the AWS Knowledge MCP and External Search tools |
| 5 | Every **Published** date falls within the period | Tighten the date-range line in the agent instruction |
| 6 | Each item has a summary of two or more sentences, and open a few links to check they work | Check the agent instruction was pasted in full (11 topics) |
| 7 | Deprecated items show Deprecation Date, Potential Impact and Migration Guidance | Check the formatting code (action 2.2) |
| 8 | The file ends with a `*Generated on: … UTC*` footer | Check the formatting code (action 2.2) |
| 9 | Running it again the same week **replaces** the file instead of adding a duplicate | Check that `to_replace = True` is set in action 2.5 |

To compare, see the template in [`examples/digest-structure.md`](../examples/digest-structure.md).

### Schedule it

Once all checks pass, add a weekly schedule to the project, for example **Tuesday 11:00 Europe/Warsaw**. See [doc 05](05-operations.md) for why Tuesday works better than Monday.
