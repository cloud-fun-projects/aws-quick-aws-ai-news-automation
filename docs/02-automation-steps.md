# 02 – Automation steps

## Step 1 – Calculate the previous week's date range (code)

- Starts from today's date and goes back to the previous Monday (`start_date`) and the Sunday after it (`end_date`).
- Uses the `YYYY-MM-DD` format and sets `period_type = "weekly"`.
- Logs the range for auditing.

Outputs: `start_date`, `end_date`, `period_type`.

## Step 2 – Research, format and publish

### 2.1 Inline agent – find the news
`agents.agents.use_inline_agent`, **Pro** mode, with External Search (`search`, `web_fetch`) and the **AWS Knowledge MCP** connector. The prompt is in [doc 03](03-agent-prompt.md). Returns JSON with a `news_items` array.

### 2.2 Format as Markdown (code)
- Header: digest title, period, intro paragraph.
- Groups the items by category in this order: New Models → Deprecated Models → New AI Service Features → Deprecated Features → Service Renaming Information → AI Security → Use Cases & Implementations.
- Each item: `### [title](source_url)`, `**Published:** date`, summary.
- Deprecated items also get **Deprecation Date**, **Potential Impact** and **Migration Guidance**.
- Footer: `*Generated on: <UTC timestamp>*`.

Output: `digest_content`.

### 2.3 Generate the filename (code)
`aws_ai_{period_type}_digest_{start_date}_to_{end_date}.md`

### 2.4 Create the file
`file.create_file`, `file_format="Text"`, `content=digest_content`.

### 2.5 Upload to the Quick Space
`quick_spaces.upload_file` with `file`, `filename`, the **AWS AI Digest** Space (chosen from the `ai-aws-digest` group's assets) and `to_replace=True`.

Each filename includes its week, so `to_replace` only overwrites a file when the same week is run again (for example a manual re-run). Earlier weeks are kept.

### 2.6 Log success
`Successfully created and uploaded digest: <filename> for period <start> to <end>`

## Step 3 – Log completion
`AWS AI News Digest automation completed successfully.`
