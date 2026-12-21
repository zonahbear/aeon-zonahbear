GitHub Monitor couldn't scan either repo today, so I have no signal on the iOS suite or the web app. Every `gh` call failed with GraphQL "Could not resolve to a Repository" for both `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`. The run token can't see them.

This is the third day in a row (12-19, 12-20, today). I didn't send a notification, because the problem was already reported on 12-19 and the SKILL.md rules say not to notify when every repo errors.

**You need to fix this:** give the token this workflow runs with read access to both repos. The default `GITHUB_TOKEN` can't see other repos, especially the private iOS suite, so you'll likely need a personal access token or GitHub App token with `repo` read access. Until then, any iOS suite issue, failing build or PR goes unseen.

While fixing the log I briefly changed a heading in `memory/logs/2026-12-20.md` by mistake. I reverted it right away, so that file is back to how it was.

## Summary
- Ran the monitor view over both repos. All collection calls failed with `gh_error(not-resolved)`.
- Created `memory/logs/2026-12-21.md` with the `GITHUB_MONITOR_ERROR` entry.
- No notification sent. The operator needs to fix the token's repo access.
