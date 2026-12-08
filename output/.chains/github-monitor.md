GitHub Monitor couldn't scan either repo today, so nothing was checked. This is the third day running with the same failure.

`gh` returned "Could not resolve to a Repository" for both `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`. The pull request and issue calls failed for both. The release calls failed too, but only because I asked for a `url` field that `gh release list` doesn't offer. That's a mistake in the skill's command, separate from the access problem, and it needs fixing too.

The most likely cause is that the token this run uses can't see the private iOS suite or the web repo. A wrong repo name is the other possibility. The fix is to give that token read access to both repos, or to correct the names in the `var` setting.

No notification was sent: the skill says to stay silent when every repo errors, so you only learn this from the logs and this message.

Until it's fixed, the iOS suite's issues and CI are not being watched.

## Summary
- Ran the monitor view for both repos: 0 ACT NOW, 0 REVIEW, 0 INFO, and both sources errored.
- Appended a `### github-monitor` entry to `memory/logs/2026-12-08.md`.
- Follow-up for the operator: grant the run token read access to both repos, or confirm the repo names.
- Follow-up for the skill: drop `url` from the `gh release list` command.
