# AWS AI Weekly Digest — AWS Quick Automate

An **AWS Quick Automate** project that researches AWS AI/ML news from the previous week (Monday–Sunday) every week. It turns the findings into a structured Markdown digest and publishes it to a shared **Quick Space**, so AWS architects can catch up quickly instead of monitoring many sources.

Digests are stored in a Quick Space (**AWS AI Digest**) as
`aws_ai_weekly_digest_YYYY-MM-DD_to_YYYY-MM-DD.md`, one file per week. The automation has been running since September 2026.

## Why this project exists

AWS architects working with clients have to keep up with a fast-moving AI landscape. In a typical week AWS ships new Bedrock models, AgentCore and SageMaker features, regional expansions, service renamings and security bulletins. That news is spread across the AWS News Blog, the What's New feed, service documentation, the specialist blogs, GitHub and YouTube. Following all of it by hand isn't realistic next to client work.

Missing an update has real consequences:

- **New models and features:** clients expect their architect to know the current options, for example a newer or cheaper model, in-region inference for data residency, or a managed capability that replaces custom code. Without them, recommendations go out of date quickly.
- **Deprecated models:** Bedrock models move to *Legacy* and then reach *end of life*. After that, calls fail with `ResourceNotFoundException`. Architects need to catch these early and plan migrations with clients before production workloads break. Bedrock's lifecycle dates can also differ from the model provider's own dates.
- **Deprecated features and renamed services:** retired services, closed sign-ups and renamings affect existing designs, proposals, documentation and contracts.
- **AI security issues:** CVEs in SDKs, new attack patterns against AI agents and new guardrail or governance features need fast action, both to patch affected client environments and to give advice on secure design.

This automation keeps architects current with one short, structured read each week:

- **One place, one format:** every Tuesday, the previous week's news is grouped into the same seven sections, so readers can jump to what matters to them.
- **Deprecations and security get their own sections**, so they don't get lost among launch announcements. Deprecation items also include the date, the potential impact and migration guidance.
- **Every item links to its source**, so architects can check details before advising a client.
- **A searchable archive:** the digests build up in an indexed Quick Space, so anyone can ask Quick questions such as "Which Claude models reach end of life on Bedrock in 2027?" across months of digests.
- **Hands-off:** it runs on a schedule in Quick Automate and needs no manual curation.

## What you get

Each digest is a Markdown file with these sections:

1. New Models
2. Deprecated Models
3. New AI Service Features
4. Deprecated Features (deprecation date, potential impact, migration guidance)
5. Service Renaming Information
6. AI Security
7. Use Cases & Implementations

Each item has a linked title, a publication date and a summary of two to three sentences. See [`examples/digest-structure.md`](examples/digest-structure.md).

## What you will create

| # | Asset | Where | Why |
|---|---|---|---|
| 1 | **AWS AI Digest** Space | Quick → Spaces | Stores the weekly digest files |
| 2 | **AWS Knowledge MCP** connector | Quick → Connectors | Lets the agent search AWS docs, What's New and blogs |
| 3 | Connector **added to the Space** | AWS AI Digest Space → Add | Readers chatting with the Space get live AWS answers next to the digests |
| 4 | **ai-aws-digest** group | Quick Automate | Gives the automation access to the Space and the connector |
| 5 | **AWS AI Weekly Digest** automation project | Quick Automate, inside the group | Runs the 3-step pipeline below, including the **research agent** |
| 6 | Weekly schedule | On the automation project | Runs it every week |

> **About the agent:** you don't create a separate Quick agent. The research agent is an
> **inline agent**: a step *inside* the automation (action 2.1). It is created together with the
> automation project from the single prompt in [doc 04](docs/04-recreate-in-automate.md), and its instruction is
> explained in [doc 03](docs/03-agent-prompt.md). It exists only within this automation and doesn't appear in your list of Quick agents.

## How it works

The automation project has three steps. The research agent runs inside step 2.

```
1. Date range (code)  ->  2. Inline agent (Pro) + web search + AWS Knowledge MCP   ->  3. Log result
   previous Mon-Sun          -> JSON news_items -> Markdown -> file
                             -> upload to the Quick Space
```

| Component | Details |
|---|---|
| Platform | AWS Quick **Automate** |
| Schedule | Weekly, Tuesdays at about 11:10 Europe/Warsaw (based on file upload times) |
| Agent | Inline research agent (`agents.agents.use_inline_agent`, **Pro** mode), created as part of the automation |
| Web tools | Built-in External Search: `search`, `web_fetch` |
| MCP connector | **AWS Knowledge MCP** (`https://knowledge-mcp.global.api.aws`) |
| Automate group | `ai-aws-digest` (contains the Space and the connector) |
| Output actions | `file.create_file` (Text), then `quick_spaces.upload_file` (`to_replace=True`) |
| Destination | Quick Space **AWS AI Digest** |

## Documentation

| Doc | Contents |
|---|---|
| [01 – Prerequisites & connectors](docs/01-prerequisites-and-connectors.md) | AWS AI Digest Space, AWS Knowledge MCP, `ai-aws-digest` Automate group |
| [02 – Automation steps](docs/02-automation-steps.md) | Every step and action |
| [03 – Agent prompt](docs/03-agent-prompt.md) | Full inline agent instruction and output schema |
| [04 – Recreate in Automate](docs/04-recreate-in-automate.md) | **Start here to build and test:** single plan mode prompt and the Test your setup checklist |
| [05 – Operations](docs/05-operations.md) | Scheduling, monitoring, troubleshooting |

## Requirements

> **An AWS Quick Enterprise subscription is required.** Quick Automate is included only with the **Enterprise** plan, and only for AWS Quick accounts set up through the AWS Management Console. It isn't available on Free or Plus accounts created at [aws.com/quick](https://aws.com/quick).

You also need:

- **Access to Quick Automate** in your AWS Quick account. An admin may need to grant it.
- **Permission to create** Spaces, connectors and Automate groups, or an admin who can create them for you.
- **Write access** to the AWS AI Digest Space for whoever runs the automation.

## Quick start

> **Note:** Quick Automate builds the automation together with you through an AI conversation in plan mode. The plan it proposes, the step and action names, the order of the actions and the follow-up questions it asks can **differ from one session to the next**, even with the same prompt. Use the steps and prompts in this repo as a guide, not an exact script. Check the result against [doc 02](docs/02-automation-steps.md) and the **Test your setup** checklist.

1. Create the **AWS AI Digest** Quick Space ([doc 01](docs/01-prerequisites-and-connectors.md)).
2. Create the **AWS Knowledge MCP** connector ([doc 01](docs/01-prerequisites-and-connectors.md)).
3. **Add the connector to the AWS AI Digest Space**, so people chatting with the Space can use it ([doc 01](docs/01-prerequisites-and-connectors.md#3-add-the-connector-to-the-aws-ai-digest-space)).
4. Create the **ai-aws-digest** Automate group and add the Space and the connector to it. Automate projects can only use assets that are in their group.
5. In that group, create the automation project by pasting the **single prompt** from [doc 04](docs/04-recreate-in-automate.md) into Automate plan mode. One paste creates the 3-step automation, including the inline research agent and its full instruction.
6. Run it once manually and go through the **Test your setup** checklist in [doc 04](docs/04-recreate-in-automate.md#test-your-setup).
7. Schedule it weekly, for example Tuesdays at 11:00 Europe/Warsaw.

## AWS Quick Automate documentation

Official AWS docs for the features this project uses:

| Topic | Link |
|---|---|
| Overview: what Quick Automate is and who can use it | [Orchestrate end-to-end business processes using AWS Quick Automate](https://docs.aws.amazon.com/quick/latest/userguide/using-amazon-quick-automate.html) |
| Getting started | [Getting started with Quick Automate](https://docs.aws.amazon.com/quick/latest/userguide/getting-started-quick-automate.html) |
| Building automations, including plan mode | [Building automations](https://docs.aws.amazon.com/quick/latest/userguide/building-automations.html) |
| Actions reference (inline agent, file, Quick Spaces actions) | [Automation actions](https://docs.aws.amazon.com/quick/latest/userguide/automation-actions.html) |
| Deploying and scheduling | [Deploying automations](https://docs.aws.amazon.com/quick/latest/userguide/deploying-automations.html) |
| Moving automations between groups, accounts and Regions | [Export and import automations](https://docs.aws.amazon.com/quick/latest/userguide/export-import-automations.html) |
| Quick Automate compared with Quick Flows | [Using AWS Quick automations](https://docs.aws.amazon.com/quick/latest/userguide/using-amazon-quick-automations.html) |

## AI transparency note

Parts of this repository, including the guides, the agent prompt and the example digest structure, were created with the help of AI tools:

- **AWS Quick**, which drafted and edited the documentation and pushed the changes to this repository through its GitHub connector.
- **AWS Quick Automate**, which built the automation and generated its original technical documentation, which these guides are based on.

The digests themselves are written by an AI agent with web search and MCP tools. Always check the linked source before acting on an item, especially deprecation dates and security advisories.

The content is based on a **real-life case**: a working Quick Automate project that has published a weekly AWS AI digest to a Quick Space since September 2026. All content was **reviewed and corrected by an AWS architect** before publishing.

AWS Quick and AWS AI services change over time, so screens, action names and field names may differ from what's described here. If you spot something out of date, please open an issue.

## License

This project is released under the [MIT License](LICENSE). You can use, copy, change and share it as you like, including for commercial work.
