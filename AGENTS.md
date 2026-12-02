# AGENTS.md

Guidance for AI agents working on **Annoying Anki**.

## What this is

An open-source iOS flash card app with Anki's full feature set, plus opt-in
accountability: if you turn it on and miss your study goals, the app escalates
with annoying alerts and notifications until you study. It should look and feel
much better than Anki — strong visual style, smooth animations.

## Decisions so far

- **Platform:** iOS (native).
- **Open source:** yes. This allows building on Anki's AGPL Rust core
  (`rslib`, as AnkiDroid does) for exact scheduling, note types, templates and
  `.apkg` import/export. The app is therefore AGPL-licensed.
- **Feature parity target:** decks, spaced repetition (FSRS/SM-2), note types,
  card templates, cloze, image occlusion, media, `.apkg`/`.colpkg`
  import/export. AnkiWeb sync is a known risk (protocol not officially open to
  third parties) — treat as a later phase.
- **Annoying mode** (opt-in): user-set goals; escalating local notifications
  when goals are missed.

## Model roles

- **Gemini 4 Neon** (Antigravity provider): copy, visual styling,
  icons and images. Note: on the MacBook Pro, Antigravity 1.4.5 was too old
  for T3 Code — update it before delegating.
- **Claude Fable 5.2:** supervisor — reviews each plan phase and the work as
  it's built.
- Primary agent: planning and code.

## Constraints to respect

- iOS allows at most 64 pending local notifications per app; no screen
  takeover; Critical Alerts need a special Apple entitlement. Design the
  escalation within these limits.
- App Store review may object to "Anki" in the name and to spammy
  notifications — keep annoyance strictly opt-in and user-controlled.

## Open questions

- Why the user wants this / where regular Anki falls short (sets default
  aggressiveness of annoying mode and whether polish or accountability leads).
- Distribution: App Store vs. personal/TestFlight.

## Conventions

- Never add `Co-Authored-By` lines to commits. Blaine is the sole author.
