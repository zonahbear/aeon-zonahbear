GitHub Monitor couldn't scan either repo today. It's the sixth day in a row with the same failure, so I sent no notification, as the skill says.

- **Error:** every `gh` call on `zonahbear/cratebox-iOS-suite` and `zonahbear/cratebox` returned "Could not resolve to a Repository". The PR and issue calls failed that way. The release calls failed on an unknown `url` field, which my command caused, but they would hit the same error anyway.
- **What the token can see:** `gh repo list zonahbear` shows only four public repos: `aeon-zonahbear`, `apple-ncm`, `Cratebox-Linux` and `honda-t7w-re`.
- **iOS suite:** it is private, and the token has no access to it. That means the #1 priority repo has had no monitoring for six days.
- **Web app:** `zonahbear/cratebox` isn't in the list at all. It may have been renamed, or `Cratebox-Linux` may be the repo you meant.

**What you need to do:**
1. Give the token read access to `zonahbear/cratebox-iOS-suite`. The simplest fix is a fine-grained PAT with read access to PRs, issues, contents and metadata, or `repo` scope on a classic one, passed as `GH_TOKEN`.
2. Check the web app's actual repo name and fix `var` (or `memory/watched-repos.md`) if it isn't `zonahbear/cratebox`.

## Summary
- Ran the monitor view on both repos. ACT_NOW=0, REVIEW=0, INFO=0, with both sources marked `gh_error(not-resolvable)`.
- Appended the log entry to `memory/logs/2026-12-11.md`.
- Follow-up for you: the token access and repo name fixes above.
