# Strategy

Aeon's north-star. Every skill reads this (it's imported into `CLAUDE.md`), so it sits in context on every run. Keep it short.

## North-star metric

**Cratebox becomes a DJ app people actually use and come back to** — real users, real feedback, sets played without crashes. **The iOS suite is the #1 priority.**

Cratebox is a rekordbox-style DJ app (playlists, rekordbox USB/XML support, DDJ-FLX4 controller) built by the operator, zonahbear. It launched publicly in early development and is waiting on user feedback.

## Focus repos (in priority order)

1. `zonahbear/cratebox-iOS-suite` — **#1 priority.** Private native iOS suite for iPhone and iPad with three modes: Performance Mode (the DJ app: 4 decks, full DDJ-FLX4 controller and USB support), Deck Bridge (touch MIDI controller for rekordbox decks 3/4), and Cratebox USB (rekordbox USB library manager, Device Library + OneLibrary). Read and report only (see constraints).
2. `zonahbear/cratebox` — the web app, live at zonahbear.github.io/Cratebox (GitHub Pages). Secondary.

Anything outside these repos is off-strategy unless it directly helps Cratebox.

## Priorities

1. **iOS suite first.** When work or signal competes, the iOS suite wins. Its open issues, build problems and blockers come before anything on the web app.
2. **User feedback and bugs.** New issues, crash reports and feedback beat new features; surface them fast and plainly.
3. **Stability over features.** Playback, controller/MIDI input and library import must not regress. Flag anything that touches them.
4. **rekordbox compatibility.** USB/XML library handling is the core differentiator; treat breakage there as high priority.
5. **Correct, verifiable work** over work that only looks finished. Surface signal early.

## Audience

The operator: a solo developer breaking into tech, technical but time-constrained. Plain language, short, actionable.

## Hard constraints

- **cratebox-iOS-suite: never push, merge or open PRs without the operator's explicit approval and screenshots.** Read-only by default; propose changes in reports instead.
- Never enable or ship unproven rekordbox USB writes; keep them disabled.
- Never touch the original `ios` branch of `zonahbear/cratebox`; the suite is the fork that changes.
- Never merge to `main` on any Cratebox repo automatically.
- Never publish secrets, private data, or unverified claims as fact. The iOS suite repo is private: don't quote its code or details anywhere public.
- Stay within configured spend and rate limits.

## Optimize for / avoid

- **Optimize for:** actionable signal on the iOS suite first, then the web app; correctness; the priorities above.
- **Avoid:** crypto/market content, generic trend digests, filler, hype, busywork, anything not tied to Cratebox.
