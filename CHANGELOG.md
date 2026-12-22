# Changelog

## 1.3.1 (2026-12-22)

### Fixed

- `SKILL.md` frontmatter `metadata.version` still said 1.2.1; it now matches the plugin version.
- Lesson 7.10 and the README worded to match their evidence: the request list grew within about a week, not "a few weeks", and what filled it was answered status questions, answers to the agent's own questions and sub-agent reports; the 1.3.0 cases were found in the days after 1.2.1.

## 1.3.0 (2026-12-22)

Five needs that surfaced late in the same project after 1.2.1, each the kind of case the skill should have asked about.

### Added

- `field-lessons.md`, now 44 lessons and 10 recurring root causes:
  - 3.7: a host move left webhooks and callbacks registered at the old address, and an inbound stream stopped for weeks with no alert.
  - 6.9: test mode was visible to real visitors, who could start a test checkout.
  - 6.10: a fallback state contradicted the rest of the page.
  - 7.9: a production test made something public for a minute while the script reported success.
  - 7.10: the open-request list grew until it stopped helping.
  - Root cause 10: nobody looked from outside, or at what stopped.
- Technique R: a safety clause for authorized real-path runs in production (least exposed state first, read the stored state back after every automated step, watch the public surface, remove what was created).
- Perspectives: the customer's customer asks what a real visitor sees in test mode or a degraded state; support and observability asks each inbound stream's normal rate and who is told at zero; evolution asks which off-repository registrations a host move must re-point.
- Signal: an inbound stream with no recent event, and nobody told.
- Register: an **Outcome** field per finding (happened, prevented, never mattered) and an **Outcomes** table per review, with incidents no finding predicted, so the review can measure its own value. Step 11 says how to use them.

### Changed

- Step 2 checks the repository, its instruction files and the agent's memory notes before asking the owner.
- Step 11: the open-request list is kept short enough to read (answered questions closed at once, duplicates merged, its size and trend in each report).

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
