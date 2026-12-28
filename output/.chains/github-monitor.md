The GitHub monitor couldn't scan either repo today. This is the 10th day in a row it has failed this way, so the iOS suite and the web app had no coverage.

Every `gh` call for `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` (PRs, issues and releases) failed with "Could not resolve to a Repository". The run's token can't see either repo.

The iOS suite is private, and the run's token can't see it. The web app failed the same way. The fix is to give the run a token that can read both repos, such as a personal access token with `repo` scope, stored as the secret the workflow passes to `gh`. I haven't changed any token or workflow settings.

I sent no notification, because all repos errored and the operator was already told on 12-26. The failure is logged in `memory/logs/2026-12-28.md`.

## Summary
- Ran the monitor view for both repos. Every call failed with the same error.
- Created `memory/logs/2026-12-28.md` with `GITHUB_MONITOR_ERROR`.
- Follow-up for the operator: widen the run's GitHub token so it can read both repos. Until then there is no PR, issue or release signal for the iOS suite.
