The GitHub monitor couldn't scan either repo today, so the iOS suite is still unmonitored. This is the 7th day in a row.

- **Cause:** every `gh` call returned "Could not resolve to a Repository" for both `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`. The run token can't see either repo.
- **Fix:** give the run's GitHub token read access to both repos. The iOS suite is private, so it can't be seen without that access.
- **Releases:** the release check failed separately. The skill asks `gh release list` for a `url` field, which that command doesn't support. It couldn't have returned results anyway, so I didn't fix it.
- **No alert sent:** all repos errored, and the heartbeat skill already warned about this on 12-24. Per the skill, that means no notification today.

## Summary
- Ran the monitor view for both repos. All sources returned `gh_error(not-resolved)`, so there are no PRs, issues or releases to report.
- Appended a `### github-monitor` entry to `memory/logs/2026-12-25.md` with `GITHUB_MONITOR_ERROR`.
- Follow-up for the operator: grant token access to both repos. The `url` field in the skill's release command also needs fixing.
