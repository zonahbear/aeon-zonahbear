self-improve found nothing to fix this run, so I changed no skills and opened no PR. I sent no notification.

- **Open PRs:** there are none, so the 3-PR limit isn't a factor.
- **Skill health:** no skill is failing in the 12-28 and 12-29 logs.
- **Recurring problem:** github-monitor has failed for 11 days. It can't resolve `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox` with the run token, and the error is "Could not resolve to a Repository". The fix is an operator one. Give `GH_TOKEN` read access to both repos, for example a PAT with `repo` scope for the private iOS suite. No skill edit can solve that. Heartbeat already re-notified you on 12-28.

## Summary
- Checked the open-PR count, the last two days of logs and heartbeat status.
- Changed only `memory/logs/2026-12-29.md`, where I appended the `### self-improve` entry.
- **Follow-up for you:** fix the token access above. Until you do, nothing is monitoring the iOS suite, your #1 priority.
