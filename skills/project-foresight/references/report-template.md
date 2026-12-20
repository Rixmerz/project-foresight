# Project Foresight Report: [Project]

Two forms. Use the **short form** by default in chat and whenever the reader is an owner or customer rather than an engineer. Use the **full form** for a written review the team will keep. Both lead with the bottom line and both say which checks ran.

## Short form

```markdown
**[One sentence: the single most important thing the reader must know.]**

**Decisions I need from you** (answer by number):
1. [Decision] Recommended: [default and why, in one line].
2. [Decision] Recommended: [default].

**What matters most**
1. **[Finding title]** ([P0-P3/V], [ran/read/inferred]). [What breaks, for whom, when.] [Smallest fix.] [Trigger or timing.]
2. ...
(At most 5 here. Each one carries its warning, number, or scoped condition in full.)

**Also found, not urgent:** [one line each, or "N more in areas X, Y, Z; want them?"]

**Known and accepted:** [deliberate trade-offs, so they are not re-reported.]

**Checks run:** [what was actually executed or measured].
**Not run:** [what could not be checked, and why].
```

Rules for the short form:

- Write in the reader's language and words. Explain an unavoidable technical term in a few words.
- No finding is dropped silently: what does not fit is named and offered.
- A blocking question goes last, and nothing follows it.

## Full form

- **Date:** [YYYY-MM-DD]
- **Mode:** [baseline / delta / history / foresight / ...]
- **Version or commit reviewed:** [reference]
- **Scope:** [modules, workflows, stakeholders]
- **Sources reviewed:** [repository, documentation, tests, history, transcripts, issues, etc.]
- **Sources unavailable:** [what was missing]
- **Reader:** [who it is for, language, technical level]

### 1. Bottom line and decisions needed

[One sentence with the most important takeaway.]

| # | Decision | Recommended default | Why | What happens if postponed |
|---|---|---|---|---|
| 1 | | | | |

### 2. Executive summary

[In 3 to 6 points: overall state, main risks, high-value opportunities, and decisions that should not be postponed.]

### 3. Project model

- **Problem and value proposition:**
- **Stakeholders (including the customer's customer, where relevant):**
- **Primary workflows:**
- **Architecture and dependencies:**
- **External accounts and credentials (names and owners only, never values):**
- **How it is developed, tested, and operated:**
- **Owner constraints (budget, topology, compatibility, autonomy, brand):**
- **Relevant assumptions:**

### 4. Prioritized findings

#### [ID]: [Specific title]

- **Priority:** [P0 / P1 / P2 / P3 / V]
- **Category:** [defect / risk / foundational capability / feature / UX / DX / QA / operations / nice to have / hypothesis]
- **Evidence grade:** [ran / read / inferred / hypothesis]
- **Confidence:** [high / medium / low]
- **Affected stakeholders:** [who]
- **Evidence:** [path, symbol, workflow, test, contract, document, commit, or signal]
- **Seen before in this project?** [no / yes: where and how it surfaced]
- **Scenario:** [what the stakeholder is trying to do and under what condition]
- **Gap or potential failure:** [description]
- **Consequence of inaction:** [concrete impact]
- **Minimum sufficient recommendation:** [what to change]
- **Estimated size:** [XS / S / M / L / XL]
- **Dependencies:** [if any]
- **Prior validation:** [how to confirm it is worth building]
- **Acceptance criteria:**
  - [ ] [observable outcome]
  - [ ] [error or boundary case]
- **Recommended tests:** [unit / integration / contract / E2E / manual / load / security; for a guard, a test proven red by breaking the guard]
- **Timing or trigger:** [now / next release / when X occurs / explore]

[Repeat for each finding. Avoid duplicates and recommendations without a scenario.]

### 5. Opportunities by horizon

#### Now

[High-impact findings with sufficient evidence.]

#### Next

[Capabilities that prepare for likely changes.]

#### When X happens

[Opportunities tied to measurable triggers.]

#### Explore

[Hypotheses that need low-cost validation.]

#### Do not do yet

[Ideas rejected or deferred, with reasons.]

### 6. Known and accepted

[Deliberate trade-offs and accepted risks, with who accepted them and what would reopen them.]

### 7. Coverage by perspective

| Perspective | What was reviewed | Result | Confidence / limitation |
|---|---|---|---|
| Customer and product | | | |
| The customer's customer | | | |
| Roles and administration | | | |
| UX/UI and accessibility | | | |
| Developer experience | | | |
| Testing and QA | | | |
| Architecture | | | |
| Data and APIs | | | |
| External accounts and credentials | | | |
| Security and privacy | | | |
| Operations and reliability | | | |
| Performance and cost | | | |
| Evolution and compatibility | | | |
| Documentation and onboarding | | | |
| Support and observability | | | |
| Agent-assisted development and process | | | |
| Business and adoption | | | |

### 8. Patterns and root causes

[Recurring issues that point to a systemic weakness rather than isolated tasks. Note which ones already surfaced late in this project's history.]

### 9. High-value uncertainties and questions

| Question | Why it changes the decision | Cheapest way to answer it |
|---|---|---|
| | | |

### 10. Checks run and not run

| Check | Run? | Result or reason not run |
|---|---|---|
| | yes / no | |

### 11. Recommended next actions

1. [Action]: [expected outcome], [suggested owner, if known]
2. [Action]: [expected outcome]
3. [Action]: [expected outcome]

### 12. Analysis limitations

[What could not be verified, what was not measured, what depends on external context, and what must be validated with users or the team.]
