---
name: project-foresight
description: Analyze software projects and products to uncover latent needs, missing capabilities, non-obvious risks, and opportunities that tend to surface only after users or developers run into them. Use when reviewing a repository, architecture, product, roadmap, release, technical decision, integration, migration, or long-running project; before onboarding the next customer, launching, or wiring a third-party provider (payments, e-mail, auth, storage); when the same correction or incident keeps coming back; and when mining a project's own history (commits, reverts, incidents, agent transcripts) for what it learned late. Covers customer features, the customer's customer, developer experience, testing, UI/UX, operations, cost and quotas, credentials and external accounts, security, scalability, and maintenance.
compatibility: Portable skill for agents with read access to repositories, documentation, and development tools. No external dependencies required.
metadata:
  version: "1.2.1"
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
- External accounts, credentials, quotas, and provider behaviour the project depends on, and who owns each.
- *Nice-to-have* improvements that create meaningful value without turning the project into a collection of speculative ideas.

**Expected outcome:** a prioritized, traceable map of future risks and opportunities, with concrete reasons to act, wait, investigate, monitor, or discard.

## Non-negotiable principles

1. **Evidence before intuition.** Distinguish what you observed in the repository from what you inferred and what remains unknown. Cite files, symbols, paths, workflows, tests, contracts, or documentation whenever possible.
2. **Think ahead, not just audit the present.** Ask what changes when volume, users, permissions, data, integrations, teams, or expectations change.
3. **Do not invent requirements.** State hypotheses as hypotheses. Never present personal preference as a product need.
4. **Do not add complexity without a return.** A more sophisticated solution is not automatically better. Compare implementation and maintenance costs with the cost of doing nothing.
5. **Distinguish absence of evidence from evidence of absence.** Not finding a capability does not prove it does not exist. Check documentation, code paths, permissions, APIs, and project conventions first.
6. **Do not optimize only for end users.** Consider developers, QA, operations, support, administrators, integrators, business stakeholders, and, in B2B2C or white-label products, the customer's own customers.
7. **Follow complete workflows.** Trace the lifecycle from input to outcome, including errors, retries, cancellation, permissions, auditability, and recovery.
8. **Respect scope.** Default to read-only analysis. Do not change code, configuration, infrastructure, or data. You may propose changes and acceptance criteria; implement only when explicitly asked.
9. **Prioritize consequences.** A small gap that blocks a critical operation can matter more than a large visual improvement.
10. **Make uncertainty explicit.** State what information is missing, why it matters, and the cheapest way to obtain it.
11. **Preserve project context.** In long-running projects, compare new findings with previous reviews, decisions, and known constraints. Do not repeatedly rediscover or reopen closed topics without new evidence.
12. **Prefer the smallest useful intervention.** Recommend the minimum change that resolves the demonstrated need or meaningfully reduces the risk.
13. **Ran, read, or inferred.** A claim about behaviour ("it works", "it fails", "the provider does X") needs a run: a test, a request, a real transaction. Reading the code or the provider's documentation is a weaker grade; say which one you have. Report what was not tried as *not tried*, never as *not possible*.
14. **The project's own history outranks generic lists.** A need that already surfaced late once in this project, or a mistake already fixed in sibling code, is the most likely to surface again. Mine the history before reaching for a checklist.

## When to activate

Activate for requests such as:

- "Analyze this project and tell me what it is missing."
- "Find improvements we may not have considered."
- "What problems are likely to appear later?"
- "Check whether this architecture is ready to grow."
- "What features should we add?"
- "Find improvements for developers, QA, customers, or the UI."
- "Review this before launch, scaling, integration, or migration."
- "We have been developing this for a while and want to anticipate the next needs."
- "Why do we keep hitting the same problem?"

Also activate after significant changes, new modules or integrations, data-model changes, new customer segments, repeated support signals, incidents, or changes in team size and ownership; before onboarding the next customer or client; and when the same correction keeps being repeated to the team or to an AI agent.

## Analysis modes

Select one mode or combine several based on the request. If the user does not specify, perform an **integrated analysis proportional to the project's size, maturity, and risk**.

| Mode | Goal |
|---|---|
| `baseline` | Establish an initial project map and opportunity register. |
| `delta` | Identify what changed, which new risks appeared, and which previous findings need updating. |
| `history` | Mine the project's own past (fix chains, reverts, incidents, support threads, agent transcripts, repeated corrections) for needs that surfaced late, the rules they produced, and the ones likely to recur. |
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
- Git history: fix chains on the same files, reverts and what they undid, commit bodies that explain why, and "again"/"actually"/"forgot" commits.
- When an AI agent develops the project: its instruction files (`CLAUDE.md`, `AGENTS.md` and similar), its memory notes, and the user's own messages in its transcripts. Repeated corrections there are needs that surfaced late.
- Sales copy, pricing pages, proposals, and onboarding material: they state promises the system must keep.

Do not assume every source exists. Record what you reviewed and what was unavailable. If the repository is large, build a high-level map first, then investigate the areas with the greatest impact or uncertainty.

### 2. Ask the owner the cheap questions first

Some constraints cost one question to learn and weeks of rework to discover. Before deep analysis, check whether the repository, its instruction files, or the agent's memory notes already answer these; ask the owner only the ones it does not, in one short round, and continue with provisional findings while you wait:

1. **Budget and hosting ceiling.** Which free tiers, quotas, or plan limits does the project rely on, and what must stay at zero cost when idle?
2. **Topology.** How many instances may run? Is horizontal scaling expected, or is one instance a deliberate choice?
3. **External accounts.** Who owns each provider account, credential, domain, and payment account: the team, the owner, or each customer? Where does the money or data flow?
4. **Promises made.** What do sales copy, pricing, and proposals promise customers ("you can edit it yourself", "sent from your own domain", a list of plans)?
5. **Whose brand.** In B2B2C or white-label work, whose name, sender, and signature does the end recipient see?
6. **Compatibility.** Must old clients, versions, routes, or data shapes keep working, or may old code be deleted?
7. **Autonomy.** What may the team or the agent do without asking (merge, deploy, delete, spend, send messages)?
8. **Audience of the report.** Who reads it, in which language, and how technical are they?

Record the answers where the next review will read them (the register, or the project's instruction files when the owner agrees).

### 3. Reconstruct the project model

Summarize briefly:

- The problem it solves and its value proposition.
- User types and internal actors, including the customer's customers where relevant.
- Primary and secondary workflows.
- Important entities, states, and business rules.
- External systems, the accounts and credentials behind them, and trust boundaries.
- Current architecture and major design decisions.
- How the project is developed, tested, deployed, observed, and maintained.
- Known assumptions and constraints.

If the project's purpose is undocumented, infer it cautiously from code and mark the inference. Do not halt the analysis because context is incomplete: deliver provisional findings and ask only questions that would materially change the priorities.

### 4. Search for latent needs from multiple perspectives

Use all relevant lenses in the matrix below. Do not mark a category as reviewed just because you mentioned it: look for concrete evidence or state that the available information is insufficient.

| Perspective | Questions to investigate |
|---|---|
| Customer and product | What task is each user type trying to complete? What do they currently do outside the system? What might they need to configure, export, compare, recover, automate, or delegate? Which feature would unlock a real use case? Which promise made in sales copy has no built capability behind it? |
| The customer's customer | In B2B2C or white-label products: what does the end recipient receive (e-mails, receipts, documents, pages)? Whose brand, sender, and signature do they see? Can the customer edit every text the end recipient gets without a developer? While the customer is in test mode, or a feature is degraded or switched off, what does a real visitor see, and does the rest of the page still tell the truth? |
| Roles and administration | Are roles, granular permissions, team management, audit trails, approvals, configuration, back-office tools, or support capabilities missing? Can the team onboard the next customer without manual steps only the maintainer knows? |
| UX/UI | Are states understandable? Is there loading, empty, error, success, confirmation, and recovery feedback? Can users undo actions? Do forms prevent mistakes? Are accessibility, responsive behavior, and consistency addressed? Does content stay visible with animation, GPU acceleration, or JavaScript unavailable? Does the UI hide what the user's plan or role cannot use, instead of calling it and failing? |
| Developer experience | Can a new developer run the project? Can they trace a workflow, reproduce a bug, inspect data, and understand errors without relying on the original author? Are useful commands, scripts, environments, and documentation available? |
| Testing and QA | Can business rules, integrations, permissions, failures, concurrency, and regressions be tested deterministically? Are fixtures, factories, sandboxes, contract tests, smoke tests, or anonymized data missing? Can each important test actually fail when the code it guards breaks? |
| Architecture | Is there harmful coupling, unclear ownership, duplicated logic, hidden state, or a decision that will make future changes expensive? Is each invariant enforced in one place or repeated at every call site? |
| Data and APIs | Are contracts, validation, pagination, idempotency, versioning, migrations, retention, export, and consistency adequate for likely use cases? Do two concepts share one field? Are identity keys unique where the code assumes they are? |
| External accounts and credentials | Which provider accounts, keys, webhooks, domains, and payment accounts exist? Who creates, owns, rotates, and can test with each? Is there a test set and a live set per customer? How does a secret enter the system without passing through chat, e-mail, or tickets? Which setup steps only a human can do in a provider's interface? |
| Security and privacy | Are authorization, tenant isolation, secrets, auditability, rate limits, data lifecycle, and recovery controls appropriate to the actual threat model? Is there detection (alerts, audit review) as well as prevention? |
| Operations and reliability | Can the system be deployed, observed, diagnosed, rolled back, restored, and supported without fragile manual knowledge? Is any state held in one process's memory, one machine's disk, or a cache layer that a deploy invalidates? |
| Performance and cost | Where are likely bottlenecks? Are limits measured? What does each periodic job, poll, or health check cost per month in the provider's billing unit, and does idle cost zero? Which hard caps (plan quotas, rate limits, tool or slot limits) are close? |
| Evolution and compatibility | What breaks when a provider, schema, API consumer, runtime, or team changes? Is there a safe migration or compatibility path? Has a provider announced the deprecation of an API the project uses? Which URLs registered outside the repository (webhooks, OAuth redirects, provider callbacks, DNS records) must be re-pointed when the host moves, and who does it? |
| Documentation and onboarding | Can users and developers discover how to use, extend, troubleshoot, and operate the project? Which knowledge exists only in people's heads? Does every number the docs cite name the command that re-measures it? |
| Support and observability | Can support identify affected accounts and explain what happened without unsafe database access or engineering intervention? Is the outcome of every outbound side effect (e-mail, webhook, sync) recorded and visible? For each inbound stream (webhooks, callbacks, form posts), what is its normal rate, and who is told when it drops to zero? |
| Agent-assisted development and process | When an AI agent builds or operates the system: are traps and conventions written as requirements or tests where the next session will read them? Which rules has the owner repeated more than once? Is there a durable list of open requests that survives context loss? Is the autonomy boundary written down? |
| Business and adoption | Can the product support onboarding, retention, pricing, reporting, customer segmentation, and measurable outcomes where relevant? Does the plan or catalog that is sold match what is provisioned and enforced? |

Select perspectives based on project context. Explain why any important perspective could not be assessed.

### 5. Apply proactive discovery techniques

Use these techniques to uncover needs that ordinary ticket review may miss. Techniques K to R come from needs that surfaced late in real long-running projects; `references/field-lessons.md` lists the cases behind each.

**A. Workflow inversion.** Start with a successful workflow and reverse it: What if the user makes a mistake, changes their mind, loses access, submits twice, receives partial results, or needs to explain the outcome to someone else?

**B. Lifecycle completeness.** For every important entity or operation, inspect the relevant lifecycle: create, read, update, validate, submit, approve, execute, retry, cancel, archive, restore, export, and delete. Not every lifecycle action is required, but unexplained gaps deserve investigation. Check that each actor can act in the state the entity is actually in (for example, editing allowed only after publishing).

**C. Manual-work detection.** Look for tasks performed through SQL, shell scripts, spreadsheets, direct database edits, support tickets, repeated copy/paste, or undocumented procedures. Ask whether automation, a UI, a safe internal tool, or better observability would reduce recurring effort.

**D. Failure-chain analysis.** Follow a failure beyond the component where it begins: Who notices? Which data becomes inconsistent? Can the operation be recovered? How does support diagnose it? How can recurrence be prevented?

**E. Absence analysis.** For every central capability, check whether a complementary capability is missing: create without edit; edit without history; execute without cancel; integrate without sandbox; deploy without rollback; authenticate without granular authorization; store without export or recovery; send without a record of the outcome; show an error without explaining how to resolve it.

**F. Reversibility analysis.** Identify decisions that may be expensive to change later: identifiers, data models, service boundaries, event formats, permissions, tenancy, storage strategy, public APIs, platform primitives, and external providers. Do not abstract everything preemptively; determine which decisions need a reasonable exit or migration path.

**G. Growth scenarios.** Consider at least three horizons when relevant: the next likely change, sustained growth, and a stress/failure scenario. Avoid far-fetched scenarios disconnected from the product.

**H. User counterfactual.** Ask: "What will a user try to do that they cannot do today?", "What happens when they make a mistake?", "What will they need to prove or explain to someone else?", and "What changes when they use another device or role?"

**I. Developer counterfactual.** Ask: "How will someone investigate an incident at 3 a.m.?", "How will they add another provider or business rule?", "How can they test a rare case without manually preparing data?", and "How will they know whether a change broke a contract?"

**J. Assumption stress test.** List assumptions the system relies on (for example, one active provider, one currency, one administrator, one instance, small payloads, synchronous completion, unique e-mail addresses, or trusted internal callers). For each, estimate what happens if it stops being true and identify the evidence or trigger that would justify preparing for that change.

**K. History mining.** Read the project's own past before generic lists: fix chains on the same files, reverts and what they undid, commit bodies that say why, incidents, support threads, and the owner's repeated corrections in agent transcripts. For each late discovery, ask which question would have caught it earlier, then ask that question of the code that does not have the fix yet. A fix whose correct version already existed a few lines away means the same mistake is waiting at the next call site.

**L. Enforcement inventory.** For each invariant that matters (tenant isolation, entitlements, permissions, consent), find every place that enforces or decides it. More than one source of truth will drift: a plan sold but not provisioned, a limit shown in the UI but enforced elsewhere, a filter one sibling function forgot. Prefer one resolver, or a test that covers the whole registry, and prove the test fails when the guard is removed.

**M. Next-customer walkthrough.** Simulate onboarding customer number two, then number N, step by step: accounts, domains, mailboxes, credentials, templates, test data, first send. Mark every step done by hand or only by the maintainer. Each one is a missing admin tool, self-service path, or gated onboarding step.

**N. Ownership map.** For every external account, credential, webhook secret, domain, and payment account: who creates it, who owns it, who can rotate it, who can test with it, and where the money or data flows. Money goes to whoever owns the keys, so per-customer payments need per-customer credentials; testing needs a separate test set the team can load without the customer's secret. Note every step that only a human can perform in a provider's interface, and how a secret reaches the system without passing through chat.

**O. Provider reality check.** Treat a provider's documentation as a hypothesis. Write down the sandbox's account model (test users, test sellers, which credentials belong to which), run one complete transaction to its final state, and look at the record on both sides. Check whether the provider's own endpoints change its state when called, whether webhooks arrive, which statuses can stall (manual review, pending), and whether the API version you use is announced for deprecation. When an alternative path was not attempted, say *not tried*.

**P. Meter every tick.** For every periodic job, poll, watcher, and health check, compute the cost of one tick in the provider's billing unit times the ticks in a month, and compare it with the plan's limit. Check whether idle traffic keeps a scale-to-zero service awake. List the hard caps the project lives under (plan quotas, rate limits, slot or tool-count limits) and their headroom; a capped surface turns every new feature into a trade.

**Q. Where state lives.** List state held outside the shared store: module-level maps and sets, in-process locks and rate limits, files written to one machine's temporary disk, caches holding pages that reference build assets a deploy deletes, preview environments holding production credentials. Each is a hidden "one instance only", "same process only", or "until the next deploy" constraint. Record it as a constraint or move it.

**R. Real-path proof.** A handler test does not prove the flow. Exercise the path users take: the real browser (origin and referrer headers), the reverse proxy (scheme and host rewriting), the deployed route, and the destination system (the record created, the e-mail received). A feature that crosses systems is done when one real entry crosses it and the destination record is seen. Also run the UI as each plan and role, and with animation, GPU acceleration, and JavaScript unavailable. When a real-path run in production is authorized, start from the least exposed state (hidden, inactive, test mode), read the stored state back after every automated step before taking one that can expose anything, watch the public surface while it runs, and remove what it created: a script that finished is not a step that worked.

### 6. Identify and classify findings

Assign each finding a primary category:

- **Confirmed defect:** current behavior is broken or demonstrably violates a rule.
- **Latent risk:** the system works today, but a specific condition could cause failure, loss, exposure, or disruption.
- **Missing foundational capability:** a building block is absent and would make several future capabilities expensive (for example, permissions, auditability, migrations, test mode, or a test harness).
- **Product feature:** a capability that lets a user complete an additional task or use case.
- **Experience improvement:** reduces friction, mistakes, or effort without necessarily changing functional scope.
- **Developer/QA/operations improvement:** reduces time, uncertainty, or risk across the technical lifecycle.
- **Nice to have:** adds value, but there is no reason to prioritize it now.
- **Hypothesis to validate:** may be valuable, but evidence of need, frequency, or impact is insufficient.

Do not inflate the backlog. Merge findings that share a root cause. Do not report a capability as missing if it exists under another name, in another module, behind a role, or through another interface. Do not report a capability as present because it was discussed or deferred: check that it was built.

### 7. Validate every finding

For each opportunity, answer:

1. **What is missing or might fail?** Describe it concretely.
2. **Evidence.** Identify the file, module, workflow, missing test, contract, documentation, or observed signal, and its grade: ran, read, or inferred.
3. **Scenario.** Who needs it, what are they trying to do, and under what condition does the problem appear?
4. **Consequence of inaction.** Rework, failure, manual support, adoption loss, cost, future blockage, security exposure, or another concrete outcome.
5. **Recommendation.** Propose the minimum sufficient change. Avoid suggesting a full platform when a small capability would solve the issue.
6. **Cost and dependencies.** Estimate size (XS/S/M/L/XL), relevant teams or decisions, and what the change would unlock.
7. **Validation.** Explain how to confirm the need and how to test that the solution works.
8. **Timing.** Now, before the next release, after a measurable threshold, alongside a related feature, or monitor for a signal.

Reject or downgrade ideas that lack a plausible scenario, evidence, value, or activation condition.

### 8. Prioritize without pretending to be precise

Use two separate dimensions: **urgency/risk** and **product value or efficiency**. Do not collapse a security risk and a cosmetic improvement into one score.

Recommended levels:

- **P0, critical:** immediate risk of security compromise, data loss/corruption, severe compliance exposure, or interruption of an essential capability. Requires immediate attention.
- **P1, high:** meaningful likelihood and consequence, a near-term growth blocker, debt that will make an upcoming delivery significantly more expensive, or recurring high-cost friction.
- **P2, medium:** useful improvement or manageable risk that belongs in a planned cycle.
- **P3, low / nice to have:** incremental value, optimization, or convenience without immediate pressure.
- **V, validate:** insufficient information to rank confidently; propose the lowest-cost experiment or investigation.

For product ideas, consider expected impact, number/frequency of affected users, evidence confidence, effort, dependencies, and opportunity cost. For risks, consider severity, likelihood, exposure, detectability, and recoverability. A need that already surfaced late once in this project ranks above an equal one that never has.

Do not use a numeric formula as a substitute for judgment. If you calculate a score, disclose its factors and use it only as a provisional sorting aid. Explain why one finding ranks above another.

### 9. Build a time horizon map

Group recommendations into:

- **Now:** high-impact fixes and foundations supported by sufficient evidence.
- **Next:** capabilities needed for likely upcoming features or changes.
- **When X happens:** conditional needs tied to an observable threshold (for example, customer count, latency, volume, team size, quota use, or integrations).
- **Explore:** promising hypotheses that need validation.
- **Do not do yet:** ideas rejected or deferred, with the reason so they are not repeatedly reintroduced without new context.

Whenever possible, define a measurable **trigger** for conditional work. Example: "Introduce a distributed queue when measured processing time exceeds the interactive request budget or blocks user-facing requests," not "prepare for scale someday."

### 10. Produce an actionable report

Use `references/report-template.md`. It has a **short form** (the default for chat and for owners who are not engineers) and a **full form** (for a written review). Either way:

- Lead with the bottom line in one sentence, then the decisions that need the reader, numbered, each with a recommended default so they can answer by number.
- Give the few findings that change decisions in full; name the rest in one line each and offer them. Do not drop a finding silently, and do not bury the important ones under a long list.
- Write in the reader's language and vocabulary. Explain any unavoidable technical term in a few words.
- Say which checks you ran and which you could not run, and why.
- Keep a "known and accepted" section, so deliberate trade-offs are not reported again as discoveries.

Each recommendation should be verifiable and, where appropriate, include acceptance criteria and a test strategy. Explicitly label it as an observation, inference, or hypothesis.

### 11. Maintain continuity in long-running projects

The analysis should accumulate knowledge rather than start from scratch every time.

- If a foresight register or risk backlog exists, read it before creating new findings.
- Check whether previous findings remain open, were resolved, became irrelevant, or changed priority.
- Link new findings to earlier ones and look for recurring root causes.
- For each resolved finding, record how it was discovered (incident, customer, review) and which technique would have caught it earlier. Recurring ones are the project's own checklist.
- Record each closed finding's outcome: it happened, it was prevented, or it never mattered; and count the incidents no finding predicted. Findings that never mattered show which questions to ask less; those incidents show which to add. This is how the review measures its own value.
- Promote a lesson that keeps recurring into the project itself: a test that fails when the rule breaks, or a requirement in the instruction files the team or its agent reads. A rule that lives only in a register or a conversation gets repeated.
- Check that the project keeps one durable list of open requests and decisions that survives context loss and handovers. Requests that stack up in conversation get lost. Keep it short enough to read: a question answered in its own turn is closed at once, duplicates are merged, and each report says whether the list grew or shrank.
- Record "do not do" decisions and reactivation conditions so closed discussions are not rediscovered without reason.
- When the user authorizes persistence, update `PROJECT_FORESIGHT.md` or the equivalent register using `references/register-template.md`. Do not create files in the repository or change its structure without explicit authorization or an established project convention that justifies it.
- In `delta` mode, focus mainly on changes since the previous review. Do not repeat the full baseline unless new evidence warrants it.
- Preserve resolved and discarded findings in the history; change their status rather than deleting their context.

## Rules against false positives and overengineering

- Do not recommend microservices, event sourcing, CQRS, Kubernetes, caches, queues, feature flags, abstractions, or extra layers by fashion. There must be a current problem or a plausible, sufficiently near future scenario.
- Do not equate "there is no test" with "there is a bug." Explain the exposure and which test would provide confidence.
- Do not equate "the tests pass" with "it works." A test that cannot fail, a skipped test, or a test of a copy of the code proves nothing.
- Do not assume every product needs complex roles, analytics, multi-tenancy, internationalization, offline mode, a mobile app, or customization.
- Do not turn every *nice-to-have* idea into roadmap work. An opportunity list must also say what is not worth building yet.
- Do not confuse visual opinion with a UX problem. Describe the user task, obstacle, and evidence.
- Do not declare a vulnerability without identifying the attack path, asset, and missing or weak control.
- Do not infer that a feature is absent only because it is not visible in the UI; it may exist in an API, another role, or a different route.
- Do not claim an architecture can support future load without estimates, measurements, or explicit limits.
- Do not report a provider limitation as fact from one failed attempt or from its documentation alone. Say what was tried, what was not, and the cheapest next attempt.
- Do not recommend process tooling (specs, orchestrators, review bots) without saying how its value will be measured; tools that add ceremony without measured value get dropped and leave upkeep behind.
- Do not modify files, run destructive tests, perform migrations, or contact external services during a read-only review.
- Do not expose secrets or sensitive production data in reports. Redact values and reference locations safely. Never ask for a secret in chat.
- Do not claim legal compliance or certification based only on a technical repository review.

## Signals that should trigger an early review

Pay special attention when you find:

- Repeated incidents or bugs in the same area, or fix commits that follow each other on the same files.
- A fix whose correct version already existed in sibling code.
- Many `TODO`, `FIXME`, workarounds, permanent flags, or comments describing limitations.
- Flaky, slow, duplicated, skipped, or real-service-dependent tests; tests that pass when the guarded code is removed.
- Frequent manual operations or scripts understood by only one person.
- Duplicated business logic or duplicated sources of truth across APIs, UI, jobs, or integrations.
- Inconsistent error handling, timeouts, retries, or partial-state management; empty catch blocks; every error mapped to one status.
- Contracts or schemas changing without a compatibility strategy.
- Processes that require direct database intervention.
- Critical components without metrics, alerts, or traceability.
- Module-level maps, sets, or singletons holding security or consistency state in a server.
- Periodic jobs, polls, or health checks against metered or scale-to-zero services.
- Onboarding that depends on oral explanations or one person's knowledge.
- Customers needing exports, audit trails, permissions, or reports outside the system.
- Features that work only for one user, volume, provider, or happy path.
- Sales copy or pricing that promises something the system does not provide yet.
- Secrets handed over through chat, e-mail, or tickets; credentials only one person can produce.
- An inbound stream that should arrive regularly (webhooks, callbacks, form posts) with no recent event, and nobody told.
- Technical decisions that make future migrations or integrations expensive.
- Repeated support questions that indicate confusing workflows or missing self-service.
- The same rule stated to the team or to an agent more than once.
- Documentation that cites numbers without the command that measures them, or describes a previous platform.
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
7. Which promise made to a customer has no built capability behind it?
8. Which external account, credential, or approval is held by only one person, or only by the customer?
9. Which provider behaviour is assumed from documentation and has never been run end to end?
10. Which attractive idea should not be built yet?
11. Which piece of information or experiment would reduce the most uncertainty?

If you cannot answer with evidence, turn the issue into a research question rather than a factual claim.

## Included resources

- `references/analysis-framework.md`: expanded techniques and a question library by domain.
- `references/field-lessons.md`: needs that surfaced late in real long-running projects, each with how it was found and the question that would have caught it earlier.
- `references/report-template.md`: short and full structures for the final analysis report.
- `references/register-template.md`: format for maintaining findings, owner constraints, and external accounts across reviews.

Consult these resources when relevant; they do not all need to be loaded for every analysis.
