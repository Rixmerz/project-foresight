# Extended analysis framework: Project Foresight

This document expands the questions that help uncover needs not represented in current tickets. Treat it as a library of heuristics: select what is relevant rather than executing every item mechanically.

## 1. Stakeholder map

For each stakeholder, capture goals, recurring tasks, permissions, frustrations, risks, and success signals.

- **End user:** complete a task accurately with minimal effort.
- **Power user:** automate, customize, filter, export, combine, or perform bulk operations.
- **Administrator:** configure the system, assign permissions, resolve incidents, and retain control.
- **Support / Customer Success:** understand account state, reproduce issues, and help without depending on engineering.
- **Developer:** change one area without understanding the entire system or breaking unrelated contracts.
- **QA:** prepare conditions, reproduce scenarios, and identify regressions reliably.
- **Operations / SRE:** detect, diagnose, mitigate, and recover from failures.
- **Integrator / partner:** connect systems through stable contracts, a sandbox, examples, and understandable errors.
- **Product / business owner:** measure adoption, value, cost, retention, and progress toward goals.
- **The customer's customer:** in B2B2C or white-label products, the person who receives the customer's e-mails, receipts, documents, and pages. They see the customer's brand, not yours, and the customer must be able to change what they receive.
- **The AI agent that builds or operates the system:** starts every session without memory; it needs the project's rules, traps, and open requests written where it reads them, and safe seams to test with.

Ask which stakeholder is invisible in the current design. Systems often serve the primary user well but neglect the people who administer, support, integrate, audit, or recover the system.

## 2. Latent-needs catalog

### Product and capabilities

Potential capabilities to investigate:

- Search, filters, stable sorting, saved views, and bulk operations.
- History, versioning, comparison, restore, undo, and audit trails.
- Import, export, reporting, scheduling, and configurable notifications.
- Drafts, approvals, collaboration, comments, assignment, and follow-up.
- Organization/customer-level configuration, templates, defaults, and controlled customization.
- Self-service: account recovery, common-error resolution, integration management, and diagnostic downloads.
- Understandable limits and quotas that prevent surprises.
- Useful, non-duplicated notifications with preferences and traceability.
- Bulk actions with preview, validation, partial-result reporting, and recovery.
- Clear ownership, lifecycle status, and handoff between users or teams.

Do not assume these are needed. For each, identify the actor, task, frequency, and current workaround.

### UI/UX and accessibility

Inspect each screen or workflow for relevant states:

- Initial / no data.
- Loading / long-running operation.
- Success / confirmation.
- Recoverable error / unrecoverable error.
- No permission / expired session.
- Offline / intermittent connection.
- Partial data / empty results.
- Conflict / concurrent editing.
- Limit reached / quota exhausted.
- Destructive action / confirmation / undo.

Also check:

- Visual hierarchy, clear labels, consistency, and orientation.
- Field-level validation and useful error summaries.
- Prevention of duplicate submissions and feedback for slow operations.
- Keyboard navigation, visible focus, contrast, labels, and screen-reader support.
- Responsive behavior and handling of long content, languages, and zoom levels.
- Actionable messages: explain what happened, what the user can do, and which data the system preserved.
- Prevention of lost work through autosave, drafts, recovery, or unsaved-change warnings where appropriate.
- Empty states that explain how to get started rather than merely displaying nothing.
- Safe defaults and clear consequences for irreversible actions.

### Developer experience

Evaluate the time and steps required to:

- Clone and install the project from scratch.
- Configure secrets without exposing them.
- Start local dependencies and sample data.
- Run a subset of the system.
- Find an entry point and trace a feature's execution path.
- Reproduce a bug with controlled data.
- Inspect requests, events, jobs, and internal state.
- Add an endpoint, component, provider, rule, or migration.
- Run tests for one module and the full suite.
- Diagnose CI failures and run equivalent checks locally.
- Prepare a release, rollback, or hotfix.
- Understand ownership boundaries and where a change belongs.

Potential improvements include standard commands, a `make` target or task runner, reproducible environments, seeders, readable fixtures, test factories, reliable mocks, structured logs, correlation IDs, a “first 30 minutes” guide, executable examples, and early configuration validation.

### Testing and verifiability

For each critical workflow, identify:

- The business invariant that must remain true.
- Valid, invalid, boundary, and state-transition conditions.
- Roles and permission combinations.
- External-system errors, timeouts, retries, and malformed responses.
- Duplicate requests, idempotency, and concurrency.
- Missing, stale, large, or inconsistent data.
- Behavior after restart, deployment, or migration.
- Side effects and contracts with consumers.

Questions to uncover gaps:

- Is there an injectable clock, or do tests depend on real time?
- Can network failures and third-party responses be simulated?
- Do tests depend on execution order, global state, or shared data?
- Can representative data be created without copying production data?
- Are there contract tests between services and compatibility tests for consumers?
- Are migrations tested against old data, with rollback where applicable?
- Do end-to-end tests cover critical user journeys rather than every internal detail?
- Are unautomatable scenarios documented with a reliable manual test procedure?
- Can a failing test be run in isolation and produce a useful diagnostic?
- Is test execution sufficiently fast for developers to run it frequently?
- If the guarded code is removed on purpose, does a test go red? Is a skipped test reported as a failure rather than as a pass?
- Do tests that touch process-global state (environment, singletons, clocks, timers) use injectable seams, so parallel runs in one process do not interfere?
- Is there an end-to-end run through the real proxy and the deployed route for each flow that crosses systems, ending with the record seen at the destination?

### Architecture and evolution

Investigate:

- **Cohesion and boundaries:** do modules represent domain capabilities or only technical layers?
- **Coupling:** does a local change require edits across many unrelated areas?
- **Contracts:** are consumers protected from incompatible changes?
- **State:** is there a clear source of truth?
- **Concurrency:** can two actions overwrite one another or create duplicates?
- **Resilience:** can failures cascade across components?
- **Configuration:** are defaults safe and environment differences explicit?
- **Extensibility:** does adding another provider or rule require duplicated logic?
- **Replaceability:** can an important dependency be changed without rewriting the domain?
- **Migration:** can code and schema be deployed in compatible steps?
- **Observability:** can logs, metrics, traces, and a business operation be correlated?
- **Ownership:** is responsibility for modules, data, and operational decisions clear?

### Security, privacy, and compliance

Use the actual legal and business context; do not invent regulatory obligations. Investigate:

- Authentication versus authorization and deny-by-default behavior.
- Organization isolation and prevention of horizontal privilege escalation.
- Input validation, output encoding, and safe query construction.
- Secrets, tokens, rotation, storage, and log redaction.
- Rate limits, abuse, malicious automation, and cost limits.
- Logging of sensitive actions and traceability of changes.
- Personal data minimization, purpose, retention, export, and deletion.
- Backups, restoration, encryption, and access control.
- Vulnerable dependencies and software supply-chain exposure.
- Incident handling and disclosure of failures.

Do not claim legal compliance or certification based on a superficial review. Distinguish technical controls, organizational processes, and legal validation.

### Operations and reliability

Check whether each critical capability has:

- Appropriate health and readiness checks.
- Structured logs, metrics, and correlated traces.
- Actionable alerts with clear ownership.
- Timeouts, limits, retries with backoff, and poison-message handling.
- Idempotency or deduplication where retries are possible.
- Backups and restoration procedures that have actually been tested.
- Rollback, recovery, and mitigation procedures.
- Runbooks, ownership, and escalation paths.
- SLOs/SLIs proportional to criticality.
- Cost visibility by module, customer, or operation type where useful.
- Safe operational controls, such as pausing a job or disabling a failing integration.

## 3. Scenario matrix

For each important workflow, consider the dimensions below and select the combinations with the greatest impact.

| Dimension | Scenarios |
|---|---|
| Identity | New user, locked user, expired session, changed role, disabled account |
| Data | Empty, duplicated, corrupted, large, stale, partially persisted |
| Time | Late, expired, clock skew, long-running execution, time-zone change |
| Network | Disconnection, high latency, timeout, retry, partial response |
| Dependencies | Third party down, quota exceeded, contract changed, expired credentials |
| Concurrency | Double click, two users editing, duplicate job, reordered events |
| Scale | More users, data, customers, integrations, or batch volume |
| Lifecycle | Create, modify, cancel, archive, restore, delete, migrate |
| Operations | Deployment during activity, restart, rollback, restore, incident |
| Interface | Mobile, keyboard, screen reader, zoom, language, extreme content |
| Ownership | Team change, absent maintainer, unclear escalation, handoff |
| Accounts and credentials | Key owned by the customer, key rotated, key with missing scopes, test set absent, secret only one person holds |
| Billing and quotas | Free tier exhausted, idle traffic keeps a scale-to-zero service awake, plan cap reached, provider price change |
| Network path | Real browser headers (null origin, no referrer), reverse proxy rewriting scheme or host, CDN serving stale HTML after a deploy |
| Client environment | GPU acceleration disabled, reduced motion, JavaScript off, old or slow device, corporate filtering |
| Third-party sandbox | Shared test account, payment stuck in review, webhook never delivered, API version deprecated |

You do not need to test every combination. Choose the most informative scenarios based on criticality, likelihood, and the number of components involved.

## 4. Indicators of a high-value opportunity

A finding is more likely to matter when it:

- Repeats across modules or teams.
- Requires tribal knowledge or manual intervention.
- Affects a frequent workflow or critical operation.
- Creates failures that are difficult to reproduce or explain.
- Blocks several future features.
- Becomes significantly more expensive to change later.
- Increases the risk of data loss, exposure, or inconsistency.
- Prevents measurement of adoption, quality, or cost.
- Has an observable signal that can indicate when it becomes urgent.
- Creates repeated support requests or customer workarounds.

## 5. Low-cost hypothesis validation

Before proposing a large feature, recommend the cheapest way to validate the need:

- Review tickets, conversations, incidents, and repeated requests.
- Interview a representative of the affected stakeholder group.
- Measure frequency, manual effort, error rate, or abandonment.
- Prototype the workflow using synthetic data.
- Add temporary logging or metrics without collecting unnecessary sensitive data.
- Test a script or manual procedure before building a complete interface.
- Run a bounded technical spike to measure a constraint.
- Create a test that reproduces the suspected failure.
- Compare the proposed capability with an existing workflow or workaround.
- Sabotage a guard (remove the filter, the check, the escape) and see whether any test notices.
- Replay one real entry through the deployed path and look for the record at the destination.
- Read the provider's state before and after one call, in its sandbox.
- Compute a periodic job's monthly cost from its interval and the provider's billing unit.
- Count how often a process tool's output is actually used, from logs, before keeping or recommending it.

Validation must answer a specific question and define a decision condition: build, defer, or discard.

## 6. History mining recipe

For `history` mode and technique K. Read with commands; never open large logs or transcripts whole.

**Commits.**

```bash
# fix, revert and regret commits, newest first
git log --date=short --format='%h %ad %s' | grep -iE 'fix|revert|hotfix|rollback|again|actually|forgot|missing|broke'

# files that keep getting fixed: the top of this list is where needs surface late
git log --format= --name-only -i --grep='fix' | sort | uniq -c | sort -rn | head -20

# why a change was made, when the team writes it in the body
git log --format='%h %s%n%b' -i --grep='why'
```

**Agent transcripts and support threads.** Extract only the human's own messages, then look for corrections ("I told you", "again", "still not working", "check again"), late requests that reveal a missing capability, and rules stated more than once. For Claude Code JSONL transcripts:

```bash
# one line per typed message; skips tool results and <wrapper> messages
jq -r 'select(.type=="user" and (.message.content|type)=="string")
       | select(.message.content|startswith("<")|not)
       | .timestamp + " " + (.message.content|gsub("\n";" ")|.[0:300])' session.jsonl
```

**Instruction files and decision records.** Lines added after an incident ("a change must ...", "never ...") are past late discoveries; check that sibling code honours them.

For each late discovery, record it in the format of `field-lessons.md` (what surfaced, how it was found, the question that would have caught it, the check), then ask that question of the code that has not been fixed yet. Never copy secrets, personal data, or customer names from transcripts into a report.
