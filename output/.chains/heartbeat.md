The fleet is healthy, but the status page reads 🟡 WATCH because `github-monitor` can't see either focus repo. I sent no notification, since that error was already reported within the last 48 hours.

- **Skills:** none are failed or stuck, and none have consecutive failures. `self-improve`, `github-monitor`, `heartbeat` and `install-skill` all show 100% success. `autoresearch` and `auto-workflow` haven't run yet.
- **GitHub:** there are 0 open PRs and 0 open issues.
- **The one flag:** `github-monitor` has hit "Could not resolve to a Repository" on `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` for several days running. It still records the run as a success, so the fleet check doesn't catch it. This is the biggest gap against the strategy, because nobody is watching the iOS suite for issues or build problems.
- **What I need from you:** give `GH_TOKEN` access to the private iOS suite. Also confirm the web app's repo name, because `zonahbear/cratebox` isn't in the public repo list (I only saw `Cratebox-Linux`, `aeon-zonahbear`, `apple-ncm` and `honda-t7w-re`).

## Summary
- Rewrote `docs/status.md` (updated 2026-12-12 22:16 UTC, overall 🟡 WATCH).
- Appended a `### heartbeat` entry to `memory/logs/2026-12-12.md`.
- Follow-up for you: fix the token scope and repo name above.
