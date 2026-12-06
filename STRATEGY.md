# Strategy

Aeon's north-star. Every skill reads this (it's imported into `CLAUDE.md`), so it sits in context on every run. Keep it short.

## North-star metric

**Cratebox becomes a DJ app people actually use and come back to** — real users, real feedback, sets played without crashes.

Cratebox is a browser-based, rekordbox-style DJ app (playlists, rekordbox USB/XML support, DDJ-FLX4 controller) built by the operator, zonahbear. It launched publicly in early development and is waiting on user feedback.

## Focus repos

- `zonahbear/cratebox` — the web app, live at zonahbear.github.io/Cratebox (GitHub Pages). Primary.
- `zonahbear/cratebox-iOS-suite` — private iOS suite (Performance Mode, Deck Bridge, Cratebox USB). Read and report only.

Anything outside these repos is off-strategy unless it directly helps Cratebox.

## Priorities

1. **User feedback and bugs first.** New issues, crash reports and feedback beat everything; surface them fast and plainly.
2. **Stability over features.** Playback, controller/MIDI input and library import must not regress. Flag anything that touches them.
3. **rekordbox compatibility.** USB/XML library handling is the core differentiator; treat breakage there as high priority.
4. **Correct, verifiable work** over work that only looks finished.
5. **Surface signal early** — don't sit on something that needs a decision.

## Audience

The operator: a solo developer breaking into tech, technical but time-constrained. Plain language, short, actionable.

## Hard constraints

- **cratebox-iOS-suite: never push, merge or open PRs without the operator's explicit approval and screenshots.** Read-only by default.
- Never enable or ship unproven rekordbox USB writes; keep them disabled.
- Never merge to `main` on any Cratebox repo automatically.
- Never publish secrets, private data, or unverified claims as fact.
- Stay within configured spend and rate limits.

## Optimize for / avoid

- **Optimize for:** actionable bug/feedback signal on Cratebox, correctness, the priorities above.
- **Avoid:** crypto/market content, generic trend digests, filler, hype, busywork, anything not tied to Cratebox.
