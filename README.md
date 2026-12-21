# KinoKnot (formerly Crosscut): case study

A real-time movie trivia duel on the web and iOS. Two clues cross on a 3×3 board; name a film that fits both within 12 seconds and make three in a row before your opponent does.

[Play](https://kinoknot.com) · [App Store](https://apps.apple.com/app/id6840294898) · Source code is private; I am happy to walk through it in an interview.

## Architecture

```mermaid
flowchart LR
  W[Web] --> CF[Cloudflare] --> V[Vercel: static app + 2 functions]
  I[iOS app, Capacitor] --> CF
  V --> P[(Neon Postgres: identity, progression, ratings)]
  V --> R[(Upstash Redis: queue, rooms, rate limits)]
```

- One game engine in plain TypeScript, shared by offline bots and online play, so the rules cannot drift apart.
- HTTP polling instead of WebSockets: the game is turn based, and short requests fit serverless functions.
- Static export for the web and a bundled build for iOS; offline bot matches need no network.

## Security decisions

| Decision | Why |
|---|---|
| Server validates moves and owns the clock | A client can be modified |
| Dependency errors return 503 with no side effects | A failed database call must not look like success |
| Per-page hashed CSP, no inline-script allowance | Limits what injected markup can execute |
| One-time codes with attempt limits and hourly budgets | Slows guessing and mail abuse |
| Secret and hygiene checks in CI, actions pinned to commit hashes | Reduces supply-chain risk |

## Privacy

Data minimisation, in-app account deletion, an opt-out for product analytics, per-target iOS privacy manifests, and a [published privacy policy](https://kinoknot.com/privacy).

## Quality

135 test files (rules, anti-cheat, failure injection, release checks) and Playwright end-to-end tests. Film data comes from Wikidata.

## What I would do next

Restore drills with a written recovery objective, device-level testing on iOS, and an Android release.
