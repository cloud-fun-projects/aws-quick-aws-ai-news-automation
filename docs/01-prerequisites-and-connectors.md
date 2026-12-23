# 01 – Prerequisites & connectors

Set these up before you build the automation:

1. A Quick Space called **AWS AI Digest**, where the digests are stored
2. The **AWS Knowledge MCP** connector
3. The connector **added to the AWS AI Digest Space**
4. A Quick Automate group called **ai-aws-digest**, containing the Space and the connector

## 1. Create the AWS AI Digest Space

1. In AWS Quick, open **Spaces** and choose **Create space**.
2. Name it **AWS AI Digest**. For the description, use something like *"Weekly digest of AWS AI news, deprecations and security updates for architects."*
3. Share the Space with the architects who will read the digests (Viewer access is enough).
4. Make sure the user who runs the automation can write to the Space (Owner or Contributor).

You don't need to copy the Space ID. The automation finds the Space through the Automate group (step 4).

Tip: keep indexing on. The digests then become a searchable archive that people can question in Quick chat.

## 2. Create the AWS Knowledge MCP connector

The automation uses one MCP connector: the public **AWS Knowledge MCP server** from AWS. It searches and reads AWS documentation, the What's New feed, the AWS blogs and regional availability information. No AWS account or credentials are needed.

1. In AWS Quick, open your connector settings (**Connectors**, or **Integrations → Actions** in the console), then choose **Add** / **Create** → **Model Context Protocol (MCP)**.
2. Fill in the details:

   | Field | Value |
   |---|---|
   | Name | `AWS Knowledge MCP` |
   | Description | `Search and read AWS documentation, What's New, blogs and regional availability` |
   | MCP server endpoint | `https://knowledge-mcp.global.api.aws` |
   | Authentication | **None** (it's a public server) |

3. Choose **Create** and wait for the connector to list its tools, for example `search_documentation`, `read_documentation`, `recommend`, `list_regions` and `get_regional_availability`.
4. Test it in chat, for example: *"Using AWS Knowledge MCP, find Amazon Bedrock announcements from last week."*

Built-in tools need no setup:

| Tool | Purpose |
|---|---|
| External Search `search` | Web search for news outside AWS docs (press coverage, security reports) |
| External Search `web_fetch` | Reads the pages that search finds |

## 3. Add the connector to the AWS AI Digest Space

Add the **AWS Knowledge MCP** connector to the Space as a resource, next to the digest files:

1. Open the **AWS AI Digest** Space.
2. Choose **Add** → **Actions** (or **Connectors**), then select **AWS Knowledge MCP**.
3. Check that the connector now appears in the Space's resources list.

This does two things:

- **Readers get live AWS answers alongside the digests.** Anyone who attaches the Space in Quick chat can use the connector, so a question like *"Is the model from last week's digest available in eu-central-1?"* is answered from current AWS documentation, not just the archived digest.
- **The Space holds everything the project needs.** The digests and the connector live together, so the Space can be shared and reused as a whole.

Readers who use the connector through the Space must have access to the connector itself. Share it with them, or with a group they belong to.

## 4. Create the Automate group ai-aws-digest

Quick Automate projects use the Spaces and connectors added to their **group**. The automation can only reach the AWS AI Digest Space and the AWS Knowledge MCP connector if both are in the group.

1. Open **Automate** in AWS Quick and go to **Groups** (in the Automate settings or admin area).
2. Choose **Create group** and name it `ai-aws-digest`.
3. Add these assets to the group:

   | Asset | Type | Used by |
   |---|---|---|
   | **AWS AI Digest** | Quick Space | `quick_spaces.upload_file` (action 2.5) |
   | **AWS Knowledge MCP** | MCP connector | The inline agent (action 2.1) |

4. Add the people who build or run the automation as group members.
5. Create the automation project **inside** the `ai-aws-digest` group (see [doc 04](04-recreate-in-automate.md)).

## Platform actions

| Action | Purpose |
|---|---|
| `file.create_file` | Creates the Markdown file (format `Text`) |
| `quick_spaces.upload_file` | Uploads the file to the AWS AI Digest Space |

## Troubleshooting setup

| Symptom | Fix |
|---|---|
| The agent can't see the AWS Knowledge MCP tools | Add the connector to the `ai-aws-digest` group and refresh the project |
| The Space isn't offered in the upload step | Add the Space to the group, and check that the runner can write to it |
| The connector shows no tools | Check the endpoint URL and that authentication is set to None |
| Chat users with the Space attached can't use the connector | Add the connector to the Space (step 3) and share the connector with those users |
