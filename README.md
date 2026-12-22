# project-foresight

A Claude Code skill that finds what a software project will need before someone runs into it. It looks for latent needs, missing capabilities, non-obvious risks and worthwhile opportunities, and returns a short, prioritized, traceable map of what to act on now, what to prepare for when a measurable trigger fires, and what not to build yet.

It is read-only by default: it analyzes and recommends, and changes code only when you ask.

## Install

From the Rixmerz marketplace:

```sh
claude plugin marketplace add Rixmerz/claude-plugins
claude plugin install project-foresight@rixmerz
```

Or from this repository alone:

```sh
claude plugin marketplace add Rixmerz/project-foresight
claude plugin install project-foresight@project-foresight
```

Restart Claude Code afterwards. The skill is portable: copying `skills/project-foresight/` into any agent's skills folder also works.

## Use

Ask in plain words; the skill activates on requests like these:

- "Analyze this project and tell me what it is missing."
- "What problems are likely to appear later?"
- "Review this before we launch / onboard the next customer / wire the payment provider."
- "Why do we keep hitting the same problem?"

You can also name a mode: `baseline`, `delta`, `history`, `foresight`, `product`, `developer-experience`, `quality`, `architecture`, `ux`, `operations` or `red-team`.

## What it does

1. Maps the project as it is: code, docs, tests, history and, when an AI agent builds it, the agent's instruction files and transcripts.
2. Asks the owner the few questions that are cheap to ask and expensive to discover: budget and free tiers, number of instances, who owns each external account and credential, what was promised to customers, whose brand the end recipient sees, what may be deleted, and what may be done without asking.
3. Looks from 17 perspectives, from the customer and the customer's customer to cost, credentials, operations and agent-assisted development.
4. Applies 18 discovery techniques: workflow inversion, lifecycle completeness, failure chains, absence analysis, history mining, an enforcement inventory, a next-customer walkthrough, an ownership map, a provider reality check, metering every periodic job, finding where state lives, real-path proof, and more.
5. Grades every claim as ran, read or inferred, and reports what was not tried as *not tried*, never as impossible.
6. Delivers a short report by default: the bottom line first, numbered decisions with a recommended default, the few findings that change decisions, the checks that ran and the ones that could not.

## Where the new material comes from

Version 1.2.0 adds what a year of building a multi-tenant SaaS and its client sites with an AI coding agent taught the hard way. Each need in `skills/project-foresight/references/field-lessons.md` surfaced late, after an incident, a customer request, a failed deploy, an exhausted quota or a repeated correction, and each comes with the question that would have caught it earlier. Examples:

- A payment sandbox that never approved a test payment, while the integration was declared done from the documentation.
- A poll every two seconds that kept a scale-to-zero database awake until the month's quota ran out.
- Security state held in one process's memory, which quietly made the system "one instance only".
- A tenant filter enforced at every call site, forgotten by one sibling function.
- The e-mail a buyer receives, hard-coded, after the customer had been told they could edit their texts themselves.
- Rules the owner repeated in chat until they were written into the repository.

Version 1.3.0 adds five more, found in the days after 1.2.1: webhooks left at the old host after a move, so an inbound stream went silent for weeks; a test mode that real visitors could see and buy through; a fallback that contradicted the rest of the page; a production test that made something public while its script reported success; and an open-request list that grew until nobody could read it.

Names and vendors are left out; the lessons are about the shape of the problem.

## Layout

```text
.claude-plugin/
  plugin.json
  marketplace.json          standalone marketplace for this plugin
skills/project-foresight/
  SKILL.md                  the skill
  references/
    analysis-framework.md   question library, scenario matrix, history-mining recipe
    field-lessons.md        needs that surfaced late, with the question that catches each
    report-template.md      short and full report forms
    register-template.md    living register: findings, owner constraints, accounts, quotas
```

## License

MIT. See [LICENSE](LICENSE).
