I found nothing to fix in a skill, so I opened no PR and sent no notification.

The one recurring problem is that `github-monitor` can't see either Cratebox repo (`zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`). Its PR and issue calls fail with "Could not resolve to a Repository", and the last run on 12-13 was the eighth day in a row. The GitHub token it uses needs read access to both repos, including the private iOS suite. That is the operator's change to make; no edit to the skill or `aeon.yml` would fix it. Until the token is fixed, the monitor can't report on the #1 priority repo.

Everything else looks healthy. Heartbeat reports no failed or stuck skills and no urgent issues, and there are 0 open improvement PRs.

## Summary
- Mode: improve (default).
- Files changed: I added `memory/logs/2026-12-14.md` with the log entry.
- Follow-up for the operator: give the token behind `github-monitor` read access to `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`.
