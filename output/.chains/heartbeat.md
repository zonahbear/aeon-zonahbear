Heartbeat ran the ambient check. The fleet status is 🟡 WATCH, and I sent no notification.

- **Skills:** none are failing. Every enabled skill has 0 consecutive failures, and none are stuck.
- **PRs and issues:** there are 0 open PRs and 0 urgent issues. `gh pr list` and `gh issue list` both returned empty, so I'm treating those as real zeros.
- **Main watch item:** `github-monitor` still can't resolve `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox`, for about the 14th day. The run token can't see either repo, so the iOS suite, your top priority, is currently not being monitored. The fix is to give the `GH_TOKEN` (or a PAT) read access to both repos.
- **Notification:** I skipped it because the same issue was reported on 12-31, inside the 48h window.

## Summary
- Regenerated `docs/status.md`, updated 2027-01-01 16:06 UTC. The next scheduled run is `self-improve` at 18:00 UTC.
- Appended a `### heartbeat` entry to `memory/logs/2027-01-01.md`.
- **Follow-up for you:** fix the token access for `github-monitor`.
