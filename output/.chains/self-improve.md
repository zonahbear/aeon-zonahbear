I didn't open a PR, because the required dry-run gate couldn't run. `./scripts/dry-run.sh run github-monitor` needed approval and was denied. Per the skill, I reverted my edit, so nothing in the repo has changed apart from the log entry.

**What I found:**
- **The real blocker is on your side.** `github-monitor` has failed for 7 days in a row because the run token can't see `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox`. That means the iOS suite isn't being monitored. A skill edit can't fix this: `GH_TOKEN` needs read access to both repos.
- **There is also a small bug in the skill.** The release check in `skills/github-monitor/SKILL.md` (line 99) asks `gh release list` for a `url` field it doesn't support, which makes that call fail. I drafted the fix: drop `url` from `--json` and build the link as `https://github.com/<REPO>/releases/tag/<tagName>`.
- **No PR pile-up.** There are 0 open improvement PRs.

**Follow-ups:**
1. Give `GH_TOKEN` read access to both Cratebox repos. This is the high-priority one.
2. Approve the dry-run on the next run, or apply the one-line `url` fix by hand.

## Summary
- Mode: improve
- Files modified: `memory/logs/2026-12-25.md`, which has the `### self-improve` entry. `skills/github-monitor/SKILL.md` was edited and then reverted.
- No PR was opened and no notification was sent.
