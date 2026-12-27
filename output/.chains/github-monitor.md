GitHub Monitor couldn't scan either repo today, so the iOS suite is still unmonitored. This is the 9th day in a row.

**Result:** `GITHUB_MONITOR_ERROR`
- `zonahbear/cratebox-iOS-suite`: `gh_error(not-resolved)`. GitHub says it can't resolve the repo, so the run token can't see it.
- `zonahbear/cratebox`: the same error.
- The release call also fails on both repos, because `url` isn't a valid `gh release list --json` field. That's a one-line fix, but it wouldn't help while the token can't see the repos.

**Operator action:** Give the run's `GH_TOKEN` read access to both repos. It needs repo read for the private iOS suite, and likely a PAT or fine-grained token, because the default Actions token is scoped to this repo only. Until then, no iOS-suite PRs, issues or releases will be reported.

I sent no notification, because the monitor skill says not to notify when every repo errors. Heartbeat already re-notified on 12-26.

## Summary
- Ran the monitor view for both repos. All calls failed, so there are no tiers or items to report.
- Created `memory/logs/2026-12-27.md` with the `### github-monitor` entry.
- Follow-up for the operator: fix token access to both repos, then drop `url` from `--json` in `skills/github-monitor/SKILL.md` line 99.
