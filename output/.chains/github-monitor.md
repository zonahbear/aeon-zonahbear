The GitHub Monitor scanned nothing today: `gh` can't see either focus repo. I sent no notification, because the skill says not to notify when every repo errors.

- **What failed:** PR and issue calls for `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` both returned `Could not resolve to a Repository`. The release calls failed too, but only because I asked for a `url` field that `gh release list` doesn't offer. That's a mistake in the skill's command, separate from the access problem, and I didn't retry.
- **How long:** this is the seventh day running. Yesterday's run noted that `gh repo list zonahbear` shows only public repos (aeon-zonahbear, apple-ncm, Cratebox-Linux, honda-t7w-re).
- **Likely cause:** the token can't see the private iOS suite. For the web app, either the repo was renamed or `zonahbear/cratebox` is a wrong name. Cratebox-Linux may be the web app.

**What you need to do:**
1. Give the token Aeon uses (`GH_TOKEN`) read access to the private iOS suite.
2. Confirm the web app's real repo name, then update the `var` in the schedule.

Until then, the #1 priority repo isn't being monitored, so new issues and crash reports won't be flagged.

## Summary
- Ran the monitor view for both repos. All six `gh` calls failed, so ACT_NOW, REVIEW and INFO are all 0.
- Appended the `### github-monitor` entry to `memory/logs/2026-12-12.md`.
- Follow-up for you: fix the token scope and the web app repo name, as above.
