Self-improve (improve mode) made no change this run and opened no PR.

- **Open PRs:** 0, so the "3+ open PRs" limit wasn't the blocker.
- **Main problem:** `github-monitor` has been failing for about 10 days with "Could not resolve to a Repository" on both Cratebox repos. The run token can't see them (the iOS suite is private). A skill edit can't fix that.
- **Smaller bug:** `skills/github-monitor/SKILL.md` asks `gh release list` for a `url` field, which doesn't exist. I drafted a fix, swapping `url` for `isPrerelease` and building the link from the tag.
- **Why I reverted it:** the dry-run gate (`./scripts/dry-run.sh run github-monitor`) needed an approval I didn't get. The skill says to revert and stop when the gate can't pass, so I put the edit back. The file is unchanged.
- **Log:** I added a `### self-improve` entry to `memory/logs/2026-12-19.md`. I sent no notification, since nothing shipped.

## Summary
- **Action needed from you:** give the run token read access to `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`, through the repo secret or PAT. Heartbeat also reported that your org disabled Claude subscription access for Claude Code (critical). Check that too.
- **Retry:** once the dry-run gate is approved, I can re-apply the one-line `url` fix and open the PR.
- **Files modified:** `memory/logs/2026-12-19.md`.
