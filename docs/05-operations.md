# 05 – Scheduling, operations & troubleshooting

## Schedule

The current runs land every **Tuesday at about 11:10 Europe/Warsaw**. The upload times stayed at that local time across the October daylight-saving change, so the schedule follows Warsaw time, not UTC. Each run covers the **previous** Monday–Sunday. For example, the run on Dec 22, 2026 produced the digest for `2026-12-14_to_2026-12-20`.

Running on Tuesday rather than Monday gives late-published Sunday items and indexing delays an extra day to appear.

## Monitoring

- A new `aws_ai_weekly_digest_*.md` file should appear in the Space every Tuesday.
- The log lines from steps 2.6 and 3 confirm success.
- Each digest ends with a `*Generated on: … UTC*` line.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No new file this week | The schedule is off, or the run failed | Check run history in Automate |
| Digest much shorter than usual | The AWS Knowledge MCP connector is unavailable or was removed from the group | Check the connector's tools and its membership of the `ai-aws-digest` group |
| Items from outside the week | The agent didn't apply the date filter | Tighten the prompt and re-run (`to_replace` overwrites that week's file) |
| Upload fails | The Space isn't in the group, or the runner can't write to it | Add the Space to `ai-aws-digest` and check its permissions |

## Using the digests

The Space is indexed, so anyone with access can ask Quick questions across all the digests. Attach **AWS AI Digest** in chat and ask, for example, "Which Claude models were deprecated on Bedrock in Q4?"
