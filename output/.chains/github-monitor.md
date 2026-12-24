The GitHub monitor couldn't scan either repo today. This is the 6th day in a row the run token has failed on both. Every call returned "Could not resolve to a Repository", for `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`. So the iOS suite, your top priority, isn't being watched.

The release call also fails because `gh release list` doesn't support the `url` field. That's secondary, and the access problem would block it anyway.

I sent no notification. Every repo errored, and the heartbeat already warned about this today.

**To fix it:** give the token the monitor runs with (`GH_TOKEN`) read access to both repos. The iOS suite is private, so the token needs read access to private repos. Until that's done, there is no PR, issue or release signal for either repo.

## Summary
- Ran the combined monitor on both repos. Each call failed at the repo lookup, so no PRs, issues or releases were collected.
- Appended a `GITHUB_MONITOR_ERROR` entry to `memory/logs/2026-12-24.md`.
- Follow-up for you: the token access fix above. Once that's done, the release call also needs `url` removed from its `--json` field list.
