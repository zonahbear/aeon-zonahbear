The GitHub monitor couldn't scan either repo today, so the iOS suite is still unmonitored. This is the 4th day in a row.

**Result:** `GITHUB_MONITOR_ERROR`. I sent no notification, because every repo errored and the heartbeat raised this on 12-21.

- `zonahbear/cratebox-iOS-suite`: `gh_error(not-resolved)`. The PR and issue calls returned "Could not resolve to a Repository".
- `zonahbear/cratebox`: the same error.
- **Cause:** the run's GitHub token can't see either repo. The iOS suite is private, so the token very likely lacks access to it.
- **Fix, for you:** give the token used by the Actions runs (`GH_TOKEN`) read access to both repos. It needs at least contents, issues, pull requests and metadata read.
- **Skill bug (for whoever edits the skill):** the release call in `skills/github-monitor/SKILL.md` asks `gh release list` for a `url` field, which it doesn't support. It would fail even with access, so drop `url` and build the link from the tag.

## Summary
- Ran the monitor view over both repos and hit the access error on every call.
- Added a `### github-monitor` entry to `memory/logs/2026-12-22.md`.
- No other files changed.
