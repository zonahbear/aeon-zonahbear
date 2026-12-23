I found one small fix but didn't ship it, because the required dry-run check was blocked.

- **The fix:** the release lookup in `skills/github-monitor/SKILL.md` asks `gh release list` for a `url` field, which that command doesn't support. The change was to drop `url` and build the link from the repo and tag.
- **Why it stopped:** `./scripts/dry-run.sh run github-monitor` needed approval and was denied. The skill says not to open a PR without that check passing, so I reverted my edit. No branch or PR was created, and nothing was sent via `./notify`.
- **The bigger problem:** `github-monitor` can't see `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox`. It has failed this way since 12-19, so the iOS suite isn't being monitored. Only you can fix it: give the run's `GH_TOKEN` read access to both repos. The `url` fix wouldn't help until then.
- **State:** there are 0 open improvement PRs.

## Summary
- Checked open PRs (0) and the last 2 days of logs.
- Drafted the `url` fix, then reverted it when the dry-run gate was denied.
- Logged the run in `memory/logs/2026-12-23.md` under `### self-improve`.
- Follow-up: re-run self-improve with dry-run approved to ship the `url` fix, and grant the token access to both Cratebox repos.
