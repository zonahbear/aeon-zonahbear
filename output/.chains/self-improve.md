I made no fix this run and opened no PR. The one recurring problem is something I can't fix from here.

`github-monitor` has failed for four days in a row. Every pull request, issue and release call on `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` returns "Could not resolve to a Repository". Either the token can't see those repos (the iOS suite is private) or the repo names are wrong. A skill prompt change can't fix either one.

Because of this, the monitor is watching nothing on your top-priority repo.

**You need to do one of these:**
- Give the GitHub token read access to both repos.
- Check that the names in `aeon.yml` are correct.

I added a `self-improve` entry to `memory/logs/2026-12-09.md`.

## Summary
- Mode: improve. There were 0 open improvement PRs, so the limit wasn't a factor.
- Files modified: `memory/logs/2026-12-09.md` only.
- Follow-up for you: fix the token access or repo names above.
