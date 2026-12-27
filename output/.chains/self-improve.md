I made one fix, but I haven't opened a PR for it. The required dry-run check (`./scripts/dry-run.sh run github-monitor`) was blocked pending approval, so it never ran.

**What was wrong:** the release lookup in `github-monitor` asks `gh release list` for a `url` field, which that command doesn't support. The call has failed on every run for nine days.

**What I changed:** I removed `url` from that call in `skills/github-monitor/SKILL.md`. The skill now builds the release link as `https://github.com/<REPO>/releases/tag/<tagName>`.

**State:** the edit is uncommitted in the working tree, with no branch, commit or PR. There are 0 open improvement PRs, so nothing is blocking one. To ship it, approve the dry-run and I'll open the PR.

**What this doesn't fix:** `github-monitor` still can't see `zonahbear/cratebox-iOS-suite` or `zonahbear/cratebox`. The run token has no access to those repos, so the monitor stays blind to the iOS suite until `GH_TOKEN` is given read access to both. That's a secrets change, so it's yours to make.

## Summary
- Modified `skills/github-monitor/SKILL.md` (release call).
- Logged the run in `memory/logs/2026-12-27.md`.
- No notification sent, because the heartbeat already reported the token problem on 12-26.
- Follow-ups: approve the dry-run so I can open the PR, and fix the token's access to the two repos.
