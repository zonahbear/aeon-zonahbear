The GitHub monitor couldn't scan either repo today. This is the 12th day in a row.

Every `gh` call for `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` failed with "Could not resolve to a Repository". The run's token can't see either repo, so I got no PR, issue or release data. That includes the iOS suite, which is your #1 priority.

The fix is on your side. Give the token the run uses (GH_TOKEN or a PAT) read access to both repos. The iOS suite is private, so it needs a PAT with `repo` scope.

I sent no notification. The skill says not to notify when every repo errors, and this problem was last reported on 12-28. I logged the error in `memory/logs/2026-12-30.md`.

## Summary
- Ran the monitor view for both repos. All calls failed with `gh_error(not-resolved)`.
- Modified `memory/logs/2026-12-30.md` only, adding the `GITHUB_MONITOR_ERROR` entry.
- Follow-up for you: grant the token read access to both repos. Until then, monitoring of the iOS suite and the web app stays blind.
