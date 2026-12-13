The GitHub monitor couldn't scan either repo today. This is the eighth day in a row it has failed this way.

Every `gh` call on `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` returned "Could not resolve to a Repository". The token in this run can't see either repo. I never got a real list of PRs, issues or releases, so there is no signal on the iOS suite or the web app, and "nothing new" would be the wrong reading. The skill says not to notify on an all-repo error, so I sent nothing.

The operator needs to give the Actions token access to both repos. The iOS suite is private, so the default `GITHUB_TOKEN` can't see it. That means a PAT or GitHub App token with read access to both repos.

## Summary
- **Done:** attempted the monitor scan on both repos, got `gh_error(not-resolvable)` on all calls, and sent no notification.
- **Files modified:** created `memory/logs/2026-12-13.md` with the `GITHUB_MONITOR_ERROR` entry.
- **Follow-up (operator):** fix the token access above. Until then the iOS-suite priority has no monitoring.
