# Changelog

## 1.2.1 (2026-12-20)

### Changed

- `field-lessons.md`: quotes from the source project's conversations, commits and provider docs replaced by plain descriptions; two cases worded to match their evidence (a sandbox payment "still in review when checked", not "forever"; a webhook-signature detail "still to be confirmed", not stated as fact).

## 1.2.0 (2026-12-20)

First release as a Claude Code plugin. The additions come from needs that surfaced late while building a multi-tenant SaaS and its client sites with an AI coding agent for about a year.

### Added

- `references/field-lessons.md`: 39 needs that surfaced late, grouped by area (providers and accounts, cost and caps, state and deploys, invariants, failure paths, the customer's customer, agent-assisted process), each with how it was found, the question that would have caught it earlier and a check.
- Step 2 of the procedure, "Ask the owner the cheap questions first": budget and free tiers, topology, external-account ownership, promises made, whose brand, compatibility, autonomy and the report's reader.
- Techniques K to R: history mining, enforcement inventory, next-customer walkthrough, ownership map, provider reality check, meter every tick, where state lives, real-path proof.
- Perspectives: the customer's customer, external accounts and credentials, agent-assisted development and process.
- `history` mode, and a history-mining recipe (git and transcript commands) in `references/analysis-framework.md`.
- Principles 13 (ran, read or inferred; *not tried* is not *not possible*) and 14 (the project's own history outranks generic lists).
- Report: a short form, the default for chat and non-engineer readers, with the bottom line first, numbered decisions with a recommended default, "known and accepted", and checks run and not run.
- Register: owner constraints, external accounts and credentials (names only), quotas and caps, how each finding was discovered, which technique would have caught it, and lessons promoted into the project as tests or instruction-file requirements.
- Signals, closing questions and anti-false-positive rules drawn from the same cases.

### Changed

- The description names the new triggers: before onboarding the next customer, before wiring a third-party provider, when a correction keeps coming back, and history mining.
- Steps renumbered (11 steps instead of 10). Em-dashes replaced.

## 1.1.0

The skill as first received: 10 analysis modes, 14 perspectives, techniques A to J, report and register templates.
