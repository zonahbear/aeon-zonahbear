🟡 **WATCH: iOS suite is not being monitored (8th day)**
- The run token can't see `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox`, so github-monitor reports nothing on them. Issues, crashes and feedback would go unseen.
- Fix: give the Actions `GH_TOKEN` (a PAT) read access to both repos (Contents, Issues, Pull requests, Metadata).
- Minor: github-monitor's release call uses an invalid `url` field. Drop `url` from `--json` at skills/github-monitor/SKILL.md line 99.
- All skills otherwise healthy, 0 open PRs.