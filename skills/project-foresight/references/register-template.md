# Project Foresight Register

> A living record of risks, latent needs, opportunities, and hypotheses. Preserve decision history: do not erase findings merely because they are closed. Never write a secret, token, or password here: record names and locations only.

- **Project:** [name]
- **Last reviewed:** [YYYY-MM-DD]
- **Version / commit:** [reference]
- **Register owner:** [if applicable]

## Owner constraints

The answers to the intake questions (`SKILL.md`, step 2). Update them when the owner changes one; each later review reads them first.

| Constraint | Answer | Source and date |
|---|---|---|
| Budget, free tiers relied on, idle cost | | |
| Instances allowed / scaling expectation | | |
| Old clients, versions, or data that must keep working | | |
| What may be done without asking (merge, deploy, delete, spend, send) | | |
| Whose brand the end recipient sees | | |
| Promises made in sales copy, pricing, or proposals | | |
| Report reader, language, technical level | | |

## External accounts and credentials

Names and owners only. Never values.

| Account or credential | Provider | Owner (team / owner / each customer) | Who can rotate | Test set exists? | Where it is stored | How it enters the system | Steps only a human can do |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Quotas and caps

| Resource | Plan limit | Current use and how it was measured | Monthly cost of periodic work (formula) | Headroom | What happens at the limit |
|---|---|---|---|---|---|
| | | | | | |

## Status summary

| Status | Count |
|---|---:|
| Open | |
| Under validation | |
| Planned | |
| Resolved | |
| Accepted / monitored | |
| Discarded | |

## Findings register

| ID | Finding | Type | Priority | Evidence grade / confidence | Stakeholder | Status | Trigger / next review |
|---|---|---|---|---|---|---|---|
| PF-001 | [brief description] | [risk/feature/DX/QA/UX/etc.] | [P0-P3/V] | [ran/read/inferred + path + high/medium/low] | [stakeholder] | [open/validate/planned/resolved/monitored/discarded] | [date or event] |

## Finding records

### PF-001: [Title]

- **First detected:**
- **Last reviewed:**
- **Origin:** [file, commit, issue, interview, metric, incident, transcript]
- **Type / priority:**
- **Status:**
- **Description:**
- **Scenario and stakeholders:**
- **Consequence:**
- **Recommendation:**
- **Pending validation:**
- **Closure criteria:**
- **Dependencies:**
- **Decision:** [build / validate / wait / accept / discard]
- **Decision rationale:**
- **Reactivation trigger:** [observable condition; avoid "revisit later"]
- **How it was discovered:** [review before impact / incident / customer request / failed deploy / quota / owner correction]
- **Would have been caught earlier by:** [the question or technique, e.g. "N. Ownership map"]
- **Promoted to the project as:** [test name, instruction-file requirement, or "not yet"]
- **Outcome:** [happened / prevented / never mattered / still open, with the date and evidence]
- **References:** [PR, commit, issue, ADR, documentation]

## Outcomes

How the reviews themselves performed. Fill one row per review once its findings have had time to play out.

| Review | Happened | Prevented | Never mattered | Incidents no finding predicted |
|---|---:|---:|---:|---|
| | | | | |

Each incident no finding predicted becomes a field lesson or a question in the project's own checklist. A question whose findings keep ending as "never mattered" is asked less.

## Lessons promoted to the project

Rules that came out of findings and now live in the repository, so they stop being repeated in conversation.

| Date | Rule | Where it lives (test or instruction file) | Finding it came from |
|---|---|---|---|
| | | | |

## Decisions not to build

| Date | Idea | Rationale | What would need to change to reconsider it |
|---|---|---|---|
| | | | |

## Systemic patterns

[Record root causes that recur across findings: duplicated enforcement, verification that skips the real path, state outside the shared store, vendor constraints, missing contracts, poor observability, non-reproducible environments, inconsistent permissions, and so on.]
