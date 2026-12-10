**GitHub Monitor: scan failed for both repos, so nothing could be checked (`GITHUB_MONITOR_ERROR`).**

- **What failed:** The PR and issue calls for `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` both returned "Could not resolve to a Repository". The release calls also failed, but because I requested a `url` field `gh release list` doesn't offer. That is a query mistake, not an access error.
- **Likely cause:** The workflow's token probably can't see either repo. The iOS suite is private, so a token without access to it would fail this way. A wrong repo name would give the same error.
- **How long:** This is the fifth day running with the same error.
- **Notification:** I sent none, because the skill says a total failure is logged, not announced.
- **Coverage gap:** The iOS suite is the #1 priority, and nothing on either repo has been monitored for five days.

**What you need to do:** Give the Actions token read access to both repos. That usually means a fine-grained PAT, or whatever your repo-access setup uses, with Contents, Issues and Pull requests read on `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox`. Also check that the spelling and capitalization of both repo names match the real ones.

## Summary
- Ran the monitor view over the two repos in `var`. All PR and issue calls failed with "Could not resolve to a Repository"; the release calls also failed on my `url` field.
- Appended a `### github-monitor` entry to `memory/logs/2026-12-10.md`.
- No notification was sent.
- Follow-up: fix the token's access to both repos (see above).
