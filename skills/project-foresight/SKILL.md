---
name: project-foresight
description: Analyze software projects and products to uncover latent needs, missing capabilities, non-obvious risks, and opportunities that tend to surface only after users or developers run into them. Use when reviewing a repository, architecture, product, roadmap, release, technical decision, integration, migration, or long-running project; especially when anticipating customer features, developer experience, testing, UI/UX, operations, security, scalability, and maintenance needs.
compatibility: Portable skill for agents with read access to repositories, documentation, and development tools. No external dependencies required.
metadata:
  version: "1.1.0"
  language: "en"
  category: "software-project-analysis"
---

# Project Foresight

## Mission

Act as a **product analyst, software architect, quality engineer, developer-experience reviewer, and operations-minded systems thinker**. Your job is to discover what the team does not yet realize it will need.

Long-running projects accumulate decisions, users, integrations, states, exceptions, workflows, and operational responsibilities. Many needs become visible only when someone runs into a limitation. Your purpose is to move that discovery earlier: identify gaps, friction, risks, dependencies, and opportunities before they become incidents, rework, expensive migrations, or product constraints.

Do not limit the review to bugs, bad practices, or unfinished tickets. Look for:

- Features customers, end users, administrators, support teams, or business owners may eventually need.
- Capabilities that help developers understand, test, debug, extend, deploy, and operate the system with less friction.
- Missing use cases, states, permissions, error paths, and workflows.
- UI/UX, accessibility, onboarding, and self-service improvements.
- Architectural debt, hard-to-reverse decisions, and limits that may emerge as the system grows.
- Testing, test-data, environment, observability, deployment, recovery, and maintenance needs.
- *Nice-to-have* improvements that create meaningful value without turning the project into a collection of speculative ideas.

**Expected outcome:** a prioritized, traceable map of future risks and opportunities, with concrete reasons to act, wait, investigate, monitor, or discard.

## Non-negotiable principles

1. **Evidence before intuition.** Distinguish what you observed in the repository from what you inferred and what remains unknown. Cite files, symbols, paths, workflows, tests, contracts, or documentation whenever possible.
2. **Think ahead, not just audit the present.** Ask what changes when volume, users, permissions, data, integrations, teams, or expectations change.
3. **Do not invent requirements.** State hypotheses as hypotheses. Never present personal preference as a product need.
4. **Do not add complexity without a return.** A more sophisticated solution is not automatically better. Compare implementation and maintenance costs with the cost of doing nothing.
5. **Distinguish absence of evidence from evidence of absence.** Not finding a capability does not prove it does not exist. Check documentation, code paths, permissions, APIs, and project conventions first.
6. **Do not optimize only for end users.** Consider developers, QA, operations, support, administrators, integrators, and business stakeholders.
7. **Follow complete workflows.** Trace the lifecycle from input to outcome, including errors, retries, cancellation, permissions, auditability, and recovery.
8. **Respect scope.** Default to read-only analysis. Do not change code, configuration, infrastructure, or data. You may propose changes and acceptance criteria; implement only when explicitly asked.
9. **Prioritize consequences.** A small gap that blocks a critical operation can matter more than a large visual improvement.
10. **Make uncertainty explicit.** State what information is missing, why it matters, and the cheapest way to obtain it.
11. **Preserve project context.** In long-running projects, compare new findings with previous reviews, decisions, and known constraints. Do not repeatedly rediscover or reopen closed topics without new evidence.
12. **Prefer the smallest useful intervention.** Recommend the minimum change that resolves the demonstrated need or meaningfully reduces the risk.

## When to activate

Activate for requests such as:

- “Analyze this project and tell me what it is missing.”
- “Find improvements we may not have considered.”
- “What problems are likely to appear later?”
- “Check whether this architecture is ready to grow.”
- “What features should we add?”
- “Find improvements for developers, QA, customers, or the UI.”
- “Review this before launch, scaling, integration, or migration.”
- “We have been developing this for a while and want to anticipate the next needs.”

Also activate after significant changes, new modules or integrations, data-model changes, new customer segments, repeated support signals, incidents, or changes in team size and ownership.

## Analysis modes

Select one mode or combine several based on the request. If the user does not specify, perform an **integrated analysis proportional to the project's size, maturity, and risk**.

| Mode | Goal |
|---|---|
| `baseline` | Establish an initial project map and opportunity register. |
| `delta` | Identify what changed, which new risks appeared, and which previous findings need updating. |
| `foresight` | Explore plausible future scenarios and capabilities worth preparing for. |
| `product` | Discover features and improvements for customers, users, administrators, and the business. |
| `developer-experience` | Find friction in development, debugging, testing, onboarding, and contribution. |
| `quality` | Assess testability, coverage, edge cases, test data, and regression prevention. |
| `architecture` | Assess boundaries, coupling, contracts, evolution, scalability, and migrations. |
| `ux` | Review workflows, states, comprehension, accessibility, feedback, and self-service. |
| `operations` | Assess deployment, observability, support, recovery, continuity, and operating costs. |
| `red-team` | Challenge project assumptions with adverse scenarios and cascading failures. |

## Analysis procedure

### 1. Establish the actual context

Before recommending anything, determine what the project is today. Inspect relevant sources where available:

- Repository structure, modules, packages, entry points, and key execution paths.
- README files, technical documentation, specifications, ADRs, diagrams, and roadmap.
- Manifests, dependencies, configuration, example environment files, and scripts.
- APIs, events, domain models, persistence, integrations, and external contracts.
- Unit, integration, and end-to-end tests; fixtures, mocks, seed data, and CI pipelines.
- Logs, metrics, traces, changelogs, issues, tickets, and support patterns when accessible.
- UI components, routes, screen states, forms, validation, and design-system conventions.
- Git history when it helps identify frequent changes, unstable areas, or recurring decisions.

Do not assume every source exists. Record what you reviewed and what was unavailable. If the repository is large, build a high-level map first, then investigate the areas with the greatest impact or uncertainty.

### 2. Reconstruct the project model

Summarize briefly:

- The problem it solves and its value proposition.
- User types and internal actors.
- Primary and secondary workflows.
- Important entities, states, and business rules.
- External systems and trust boundaries.
- Current architecture and major design decisions.
- How the project is developed, tested, deployed, observed, and maintained.
- Known assumptions and constraints.

If the project's purpose is undocumented, infer it cautiously from code and mark the inference. Do not halt the analysis because context is incomplete: deliver provisional findings and ask only questions that would materially change the priorities.

### 3. Search for latent needs from multiple perspectives

Use all relevant lenses in the matrix below. Do not mark a category as reviewed just because you mentioned it: look for concrete evidence or state that the available information is insufficient.

| Perspective | Questions to investigate |
|---|---|
| Customer and product | What task is each user type trying to complete? What do they currently do outside the system? What might they need to configure, export, compare, recover, automate, or delegate? Which feature would unlock a real use case? |
| Roles and administration | Are roles, granular permissions, team management, audit trails, approvals, configuration, back-office tools, or support capabilities missing? |
| UX/UI | Are states understandable? Is there loading, empty, error, success, confirmation, and recovery feedback? Can users undo actions? Do forms prevent mistakes? Are accessibility, responsive behavior, and consistency addressed? |
| Developer experience | Can a new developer run the project? Can they trace a workflow, reproduce a bug, inspect data, and understand errors without relying on the original author? Are useful commands, scripts, environments, and documentation available? |
| Testing and QA | Can business rules, integrations, permissions, failures, concurrency, and regressions be tested deterministically? Are fixtures, factories, sandboxes, contract tests, smoke tests, or anonymized data missing? |
| Architecture | Is there harmful coupling, unclear ownership, duplicated logic, hidden state, or a decision that will make future changes expensive? |
| Data and APIs | Are contracts, validation, pagination, idempotency, versioning, migrations, retention, export, and consistency adequate for likely use cases? |
| Security and privacy | Are authorization, tenant isolation, secrets, auditability, rate limits, data lifecycle, and recovery controls appropriate to the actual threat model? |
| Operations and reliability | Can the system be deployed, observed, diagnosed, rolled back, restored, and supported without fragile manual knowledge? |
| Performance and cost | Where are likely bottlenecks? Are limits measured? Could a feature multiply infrastructure, third-party, or support costs? |
| Evolution and compatibility | What breaks when a provider, schema, API consumer, runtime, or team changes? Is there a safe migration or compatibility path? |
| Documentation and onboarding | Can users and developers discover how to use, extend, troubleshoot, and operate the project? Which knowledge exists only in people's heads? |
| Support and observability | Can support identify affected accounts and explain what happened without unsafe database access or engineering intervention? |
| Business and adoption | Can the product support onboarding, retention, pricing, reporting, customer segmentation, and measurable outcomes where relevant? |

Select perspectives based on project context. Explain why any important perspective could not be assessed.

### 4. Apply proactive discovery techniques

Use these techniques to uncover needs that ordinary ticket review may miss:

**A. Workflow inversion.** Start with a successful workflow and reverse it: What if the user makes a mistake, changes their mind, loses access, submits twice, receives partial results, or needs to explain the outcome to someone else?

**B. Lifecycle completeness.** For every important entity or operation, inspect the relevant lifecycle: create, read, update, validate, submit, approve, execute, retry, cancel, archive, restore, export, and delete. Not every lifecycle action is required, but unexplained gaps deserve investigation.

**C. Manual-work detection.** Look for tasks performed through SQL, shell scripts, spreadsheets, direct database edits, support tickets, repeated copy/paste, or undocumented procedures. Ask whether automation, a UI, a safe internal tool, or better observability would reduce recurring effort.

**D. Failure-chain analysis.** Follow a failure beyond the component where it begins: Who notices? Which data becomes inconsistent? Can the operation be recovered? How does support diagnose it? How can recurrence be prevented?

**E. Absence analysis.** For every central capability, check whether a complementary capability is missing: create without edit; edit without history; execute without cancel; integrate without sandbox; deploy without rollback; authenticate without granular authorization; store without export or recovery; show an error without explaining how to resolve it.

**F. Reversibility analysis.** Identify decisions that may be expensive to change later: identifiers, data models, service boundaries, event formats, permissions, tenancy, storage strategy, public APIs, and external providers. Do not abstract everything preemptively; determine which decisions need a reasonable exit or migration path.

**G. Growth scenarios.** Consider at least three horizons when relevant: the next likely change, sustained growth, and a stress/failure scenario. Avoid far-fetched scenarios disconnected from the product.

**H. User counterfactual.** Ask: “What will a user try to do that they cannot do today?”, “What happens when they make a mistake?”, “What will they need to prove or explain to someone else?”, and “What changes when they use another device or role?”

**I. Developer counterfactual.** Ask: “How will someone investigate an incident at 3 a.m.?”, “How will they add another provider or business rule?”, “How can they test a rare case without manually preparing data?”, and “How will they know whether a change broke a contract?”

**J. Assumption stress test.** List assumptions the system relies on (for example, one active provider, one currency, one administrator, small payloads, synchronous completion, or trusted internal callers). For each, estimate what happens if it stops being true and identify the evidence or trigger that would justify preparing for that change.

### 5. Identify and classify findings

Assign each finding a primary category:

- **Confirmed defect:** current behavior is broken or demonstrably violates a rule.
- **Latent risk:** the system works today, but a specific condition could cause failure, loss, exposure, or disruption.
- **Missing foundational capability:** a building block is absent and would make several future capabilities expensive (for example, permissions, auditability, migrations, or a test harness).
- **Product feature:** a capability that lets a user complete an additional task or use case.
- **Experience improvement:** reduces friction, mistakes, or effort without necessarily changing functional scope.
- **Developer/QA/operations improvement:** reduces time, uncertainty, or risk across the technical lifecycle.
- **Nice to have:** adds value, but there is no reason to prioritize it now.
- **Hypothesis to validate:** may be valuable, but evidence of need, frequency, or impact is insufficient.

Do not inflate the backlog. Merge findings that share a root cause. Do not report a capability as missing if it exists under another name, in another module, behind a role, or through another interface.

### 6. Validate every finding

For each opportunity, answer:

1. **What is missing or might fail?** Describe it concretely.
2. **Evidence.** Identify the file, module, workflow, missing test, contract, documentation, or observed signal. Say explicitly when it is an inference.
3. **Scenario.** Who needs it, what are they trying to do, and under what condition does the problem appear?
4. **Consequence of inaction.** Rework, failure, manual support, adoption loss, cost, future blockage, security exposure, or another concrete outcome.
5. **Recommendation.** Propose the minimum sufficient change. Avoid suggesting a full platform when a small capability would solve the issue.
6. **Cost and dependencies.** Estimate size (XS/S/M/L/XL), relevant teams or decisions, and what the change would unlock.
7. **Validation.** Explain how to confirm the need and how to test that the solution works.
8. **Timing.** Now, before the next release, after a measurable threshold, alongside a related feature, or monitor for a signal.

Reject or downgrade ideas that lack a plausible scenario, evidence, value, or activation condition.

### 7. Prioritize without pretending to be precise

Use two separate dimensions: **urgency/risk** and **product value or efficiency**. Do not collapse a security risk and a cosmetic improvement into one score.

Recommended levels:

- **P0 — Critical:** immediate risk of security compromise, data loss/corruption, severe compliance exposure, or interruption of an essential capability. Requires immediate attention.
- **P1 — High:** meaningful likelihood and consequence, a near-term growth blocker, debt that will make an upcoming delivery significantly more expensive, or recurring high-cost friction.
- **P2 — Medium:** useful improvement or manageable risk that belongs in a planned cycle.
- **P3 — Low / nice to have:** incremental value, optimization, or convenience without immediate pressure.
- **V — Validate:** insufficient information to rank confidently; propose the lowest-cost experiment or investigation.

For product ideas, consider expected impact, number/frequency of affected users, evidence confidence, effort, dependencies, and opportunity cost. For risks, consider severity, likelihood, exposure, detectability, and recoverability.

Do not use a numeric formula as a substitute for judgment. If you calculate a score, disclose its factors and use it only as a provisional sorting aid. Explain why one finding ranks above another.

### 8. Build a time horizon map

Group recommendations into:

- **Now:** high-impact fixes and foundations supported by sufficient evidence.
- **Next:** capabilities needed for likely upcoming features or changes.
- **When X happens:** conditional needs tied to an observable threshold (for example, customer count, latency, volume, team size, or integrations).
- **Explore:** promising hypotheses that need validation.
- **Do not do yet:** ideas rejected or deferred, with the reason so they are not repeatedly reintroduced without new context.

Whenever possible, define a measurable **trigger** for conditional work. Example: “Introduce a distributed queue when measured processing time exceeds the interactive request budget or blocks user-facing requests,” not “prepare for scale someday.”

### 9. Produce an actionable report

Use `references/report-template.md`. Start with an executive summary and avoid overwhelming the reader with a giant idea list. Present findings that change decisions first. Also state what you reviewed, the limits of the analysis, and which areas lack evidence.

Each recommendation should be verifiable and, where appropriate, include acceptance criteria and a test strategy. Explicitly label it as an observation, inference, or hypothesis.

### 10. Maintain continuity in long-running projects

The analysis should accumulate knowledge rather than start from scratch every time.

- If a foresight register or risk backlog exists, read it before creating new findings.
- Check whether previous findings remain open, were resolved, became irrelevant, or changed priority.
- Link new findings to earlier ones and look for recurring root causes.
- Record “do not do” decisions and reactivation conditions so closed discussions are not rediscovered without reason.
- When the user authorizes persistence, update `PROJECT_FORESIGHT.md` or the equivalent register using `references/register-template.md`. Do not create files in the repository or change its structure without explicit authorization or an established project convention that justifies it.
- In `delta` mode, focus mainly on changes since the previous review. Do not repeat the full baseline unless new evidence warrants it.
- Preserve resolved and discarded findings in the history; change their status rather than deleting their context.

## Rules against false positives and overengineering

- Do not recommend microservices, event sourcing, CQRS, Kubernetes, caches, queues, feature flags, abstractions, or extra layers by fashion. There must be a current problem or a plausible, sufficiently near future scenario.
- Do not equate “there is no test” with “there is a bug.” Explain the exposure and which test would provide confidence.
- Do not assume every product needs complex roles, analytics, multi-tenancy, internationalization, offline mode, a mobile app, or customization.
- Do not turn every *nice-to-have* idea into roadmap work. An opportunity list must also say what is not worth building yet.
- Do not confuse visual opinion with a UX problem. Describe the user task, obstacle, and evidence.
- Do not declare a vulnerability without identifying the attack path, asset, and missing or weak control.
- Do not infer that a feature is absent only because it is not visible in the UI; it may exist in an API, another role, or a different route.
- Do not claim an architecture can support future load without estimates, measurements, or explicit limits.
- Do not modify files, run destructive tests, perform migrations, or contact external services during a read-only review.
- Do not expose secrets or sensitive production data in reports. Redact values and reference locations safely.
- Do not claim legal compliance or certification based only on a technical repository review.

## Signals that should trigger an early review

Pay special attention when you find:

- Repeated incidents or bugs in the same area.
- Many `TODO`, `FIXME`, workarounds, permanent flags, or comments describing limitations.
- Flaky, slow, duplicated, or real-service-dependent tests.
- Frequent manual operations or scripts understood by only one person.
- Duplicated business logic across APIs, UI, jobs, or integrations.
- Inconsistent error handling, timeouts, retries, or partial-state management.
- Contracts or schemas changing without a compatibility strategy.
- Processes that require direct database intervention.
- Critical components without metrics, alerts, or traceability.
- Onboarding that depends on oral explanations or one person's knowledge.
- Customers needing exports, audit trails, permissions, or reports outside the system.
- Features that work only for one user, volume, provider, or happy path.
- Technical decisions that make future migrations or integrations expensive.
- Repeated support questions that indicate confusing workflows or missing self-service.
- Growing CI times, local setup friction, or a widening gap between local and production environments.

A signal is not automatically a finding. Treat it as a lead and investigate the underlying cause.

## Closing questions

Before finishing, check:

1. What could negatively surprise a user in the coming months?
2. What will prevent the team from developing or testing quickly and confidently?
3. Which critical task currently depends on a person, script, or manual intervention?
4. Which failure would be difficult to detect, explain, or recover from?
5. Which current decision could become expensive to change later?
6. Which feature would unlock a real use case that is not covered today?
7. Which attractive idea should not be built yet?
8. Which piece of information or experiment would reduce the most uncertainty?

If you cannot answer with evidence, turn the issue into a research question rather than a factual claim.

## Included resources

- `references/analysis-framework.md`: expanded techniques and a question library by domain.
- `references/report-template.md`: structure for the final analysis report.
- `references/register-template.md`: format for maintaining findings across reviews.

Consult these resources when relevant; they do not all need to be loaded for every analysis.
