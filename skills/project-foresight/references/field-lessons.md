# Field lessons: needs that surfaced late

These cases come from real long-running projects: a multi-tenant SaaS (CRM, campaigns, a CMS, an AI tool server) and the client sites built on it, developed for about a year with an AI coding agent. Each need below was discovered only after someone ran into it: an incident, a customer request, a failed deploy, a quota running out, or the owner repeating a correction. Names and vendors are left out; the lessons are about the shape of the problem.

Use this file in two ways:

- As **questions to ask early** in a review, under the technique that would have caught each case (K to R in `SKILL.md`).
- As a **model for `history` mode**: when you mine a project's own past, record its late discoveries in this same format, then ask each question of the code that has not been fixed yet.

Each entry has four parts: what surfaced late, how it was found, the question that would have caught it earlier, and a check that proves the answer.

## 1. Third-party providers and external accounts

**1.1 The sandbox did not behave like the documentation.**
- *Surfaced late:* test payments in a payment provider's sandbox were still in manual review when checked hours later, no webhook arrived, and the test credentials of two separate apps belonged to the same auto-generated test seller. The integration had been reported as working before any transaction completed.
- *Found by:* the owner, after several rounds of reported fixes.
- *Ask early:* what is the sandbox's account model (test buyers, test sellers, which keys belong to which, what needs a human in the provider's dashboard)? Which statuses can stall? (Technique O.)
- *Check:* one transaction driven to its final approved state, with the record seen on both sides and the signed webhook received. Until then the status is "built, not verified". A path not attempted (for example, a separately created test account) is reported as *not tried*.

**1.2 Whose keys, whose money.**
- *Surfaced late:* the team could not test a customer's checkout because only the customer could reach the panel where the key is saved, and payments go to whoever owns the key. This forced a redesign: a live credential set loaded by the customer and a test set loaded by the team, with the existing per-customer test mode choosing between them.
- *Found by:* the first attempt to test a customer's payment.
- *Ask early:* for each provider, who creates, owns, rotates, and can test with each credential, and where does the money or data go? (Technique N.)
- *Check:* an ownership table with no "unknown" cells; a test path that never needs the customer's live secret.

**1.3 Calling the provider changed the provider's state.**
- *Surfaced late:* an e-mail provider's "verify domain" call reset the domain's status to pending, so code that verified and then read the status never saw "verified".
- *Found by:* live use.
- *Ask early:* for each external call, what does it do to the provider's own state? Read before write. (Technique O.)
- *Check:* a contract test, or one recorded run, of the read-then-act sequence against the sandbox.

**1.4 The API version chosen was already being retired.**
- *Surfaced late:* the payment provider's documentation marked the API the code used as deprecated. The replacement API signs its webhooks differently, and one detail of that signature was not stated in its docs and still had to be confirmed with a real notification.
- *Found by:* a deeper reading of the provider's docs after the sandbox failed.
- *Ask early:* does the provider mark the chosen API or SDK as deprecated or legacy?
- *Check:* the deprecation status recorded in the integration notes, with the date read.

**1.5 A saved key was never really replaced, and permission errors appeared only at use.**
- *Surfaced late:* saving a new provider key kept the old one; a key created "with full permissions" still failed with "missing permissions" at the first send.
- *Found by:* a customer's report.
- *Ask early:* is a credential validated when it is saved (an identity or scope call to the provider), and is the first-run flow gated on that? (Technique M.)
- *Check:* saving a bad key is refused with a specific message; saving a good one replaces the stored one.

**1.6 Secrets had no safe way in.**
- *Surfaced late:* tokens were pasted into chat or copied between machines by hand; the agent lost track of which credentials existed.
- *Found by:* recurring friction, then a standing rule that secrets enter only through the product's settings panel, never through chat.
- *Ask early:* how does each secret reach the system without passing through chat, e-mail, tickets, or the agent's context? (Technique N.)
- *Check:* a credentials register (names and locations only, never values) and an entry path for each: a settings panel, a secret store, or an OS keychain.

## 2. Cost, quotas, and caps

**2.1 A poll kept a scale-to-zero database awake.**
- *Surfaced late:* a job runner polling every 2 seconds and a health check querying every 15 seconds meant the serverless database never suspended; the month's compute quota was gone by day 17. Earlier, a 5-minute watcher wrote about 1,700 key-value entries a day against a free limit of 1,000.
- *Found by:* the quota running out.
- *Ask early:* what does one tick of each periodic job cost in the provider's billing unit, times a month? Does idle cost zero? (Technique P.)
- *Check:* the arithmetic written next to the job, and the provider's usage graph flat when nobody uses the product.

**2.2 A capped surface turned every feature into a trade.**
- *Surfaced late:* an AI tool server had a hard cap on the number of tools it exposes. When the cap was reached, a consolidated "proxy" tool design was deferred, but the owner later remembered it as built.
- *Found by:* a new request that needed a tool slot.
- *Ask early:* which hard caps does the project live under, and how much headroom is left? Is each deferred design recorded as deferred where the owner will see it? (Technique P.)
- *Check:* the cap and current count in the docs, each with the command that counts it.

## 3. State, topology, and deploys

**3.1 Security state in process memory meant "one instance only".**
- *Surfaced late:* login lockouts, replay-protection sets, confirmation tokens, and some rate limits lived in one process's memory. The system was only correct while exactly one machine ran.
- *Found by:* a self-audit during a platform move, months after the code was written.
- *Ask early:* if two instances or a worker ran, which counters, sets, locks, or caches live only in memory? (Technique Q.)
- *Check:* a search for module-level maps, sets, and singletons in server code; each one either moved to the shared store or listed as a scaling constraint.

**3.2 The worker wrote a file the web process could not read.**
- *Surfaced late:* a data-export job wrote its file to the worker's temporary disk; the download endpoint ran in another process.
- *Found by:* a failure-path review.
- *Ask early:* which process writes each file, and which one reads it? (Technique Q.)
- *Check:* the export downloaded through the public route after a run on separate processes.

**3.3 Cached pages pointed at deleted build assets.**
- *Surfaced late:* after a deploy the dashboard looked down, unstyled and empty: a CDN had cached HTML that referenced hashed assets the new build had removed. The API was healthy.
- *Found by:* the owner, minutes after a deploy.
- *Ask early:* after a deploy, can any layer (CDN, edge worker, browser) still serve HTML that references files that no longer exist? (Technique Q.)
- *Check:* deploy twice with a warm cache and load the page.

**3.4 Preview builds held production credentials.**
- *Surfaced late:* the hosting platform built every branch preview with the production database URL, so a preview's schema push would have changed the live database.
- *Found by:* review before a destructive migration.
- *Ask early:* which credentials do preview and staging environments receive?
- *Check:* the preview environment's variables listed; none points at production data.

**3.5 A migration failed only on production's data.**
- *Surfaced late:* a migration that passed locally failed in the production deploy because of a typed NULL in real rows; rollback scripts were written after the fact.
- *Found by:* a failed deploy.
- *Ask early:* has each migration run against a copy of production data and alongside the previous app version, with its down-script written in the same change?
- *Check:* the migration run on a production-shaped branch or snapshot before release.

**3.6 A platform move re-architected state and left the docs behind.**
- *Surfaced late:* moving hosts meant rewriting the platform's key-value limiters, OAuth codes, and replay sets into the database. For weeks after, docs, troubleshooting guides, and the privacy page's list of sub-processors still named the old platform.
- *Found by:* cost and platform pressure, then a documentation audit.
- *Ask early:* which platform-specific primitives does the project use, and what is the exit path for each? Which public pages name vendors? (Technique F.)
- *Check:* a search for the old platform's name across docs, legal pages, and code returns zero hits after the move.

**3.7 A host move left registrations outside the repository at the old address, and nobody noticed the silence.**
- *Surfaced late:* after the API moved to a new host, the e-mail provider's delivery webhooks still pointed at the old one. The provider disabled them after repeated failures, and for 25 days the system received no delivery, bounce, or complaint events. Nothing failed loudly: the inbound stream simply stopped. The search from 3.6 could not catch it, because the stale address lived in the provider's dashboard, not in the repository.
- *Found by:* an unrelated sweep of stored credentials, not by any alert.
- *Ask early:* before a move, which URLs are registered outside the repository (webhooks, OAuth redirect URIs, provider callbacks, DNS records, allow-lists), and who re-points each? For every inbound stream, what is its normal rate, and who is told when it drops to zero? (Techniques F and D.)
- *Check:* an inventory of off-repository registrations, each re-pointed, with one real event received at the new host; a recurring check or alert on each inbound stream's last-received time.

## 4. Invariants and sources of truth

**4.1 A sibling function forgot the tenant filter.**
- *Surfaced late:* one create function checked that a referenced record belonged to the tenant and its sibling did not; another function received the tenant id and ignored it. Three of four critical findings in one audit were the same mistake repeated, with the correct code already a few lines away.
- *Found by:* a security audit, about six months in.
- *Ask early:* where is each security invariant enforced: once, or at every call site? (Technique L.)
- *Check:* remove the filter on purpose and confirm a test goes red; a registry-wide test is better than one test per function.

**4.2 Sold, provisioned, and enforced disagreed.**
- *Surfaced late:* the pricing page sold four plans and the seed created feature rows for three; a subscription edit wrote one flag while the resolver read another; the usage page showed an old cap while enforcement used the new one.
- *Found by:* an audit and customer use.
- *Ask early:* how many places decide "can this customer do X"? Does every plan named in sales copy have matching rows and enforcement? (Techniques L and the "promises made" intake question.)
- *Check:* a test that walks the sold catalog and asserts each plan resolves to the expected capabilities.

**4.3 Two concepts shared one field.**
- *Surfaced late:* an unsubscribe link wrote the contact's sales-pipeline status instead of a mail preference, so re-opening the contact as a lead made them mailable again. The link also changed state on GET, so mail clients that prefetch links unsubscribed people who never clicked.
- *Found by:* self-review of a bulk send.
- *Ask early:* what are all the writers of this field, and does it mix a business status with a consent or preference? What happens when a bot opens this URL?
- *Check:* consent stored in its own field; GET shows a confirmation and only POST changes state.

**4.4 An identity key was not unique where the code assumed it was.**
- *Surfaced late:* the same e-mail address owned accounts in several tenants; login picked an arbitrary row and failed intermittently for the correct password. E-mails were also matched case-sensitively.
- *Found by:* users locked out after the first tenants existed.
- *Ask early:* what are the identity keys, and what does a duplicate or a case variant of each do? Every "find first" without an order is a question.
- *Check:* an end-to-end journey (invite, login, reset) with the same address in two tenants and in mixed case.

**4.5 Whole-schema operations missed new tables.**
- *Surfaced late:* a new child table was not in the list a "move a tenant" operation walks, so a form's attached file would not follow its form. A contract test caught it the day the table was added.
- *Found by:* the contract test (the guard worked).
- *Ask early:* which operations must know every table (export, move, erase, backup), and is there a test that diffs the schema against their lists?
- *Check:* adding a table without registering it fails a test.

## 5. Failure paths

**5.1 A row created before the work was queued stranded the user.**
- *Surfaced late:* an export request inserted its "pending" row and then enqueued the job; a failed enqueue left a row that every later request reported as "in progress", forever.
- *Found by:* a failure-path review, months later.
- *Ask early:* if step 2 of 3 fails, what state is left, and can the user retry? (Technique D.)
- *Check:* a test that fails the enqueue and then retries successfully.

**5.2 A read-only guard called a mutating endpoint.**
- *Surfaced late:* a server-side admin guard called the token-refresh endpoint to read the user; refresh rotates the token, so the browser kept a dead one and was bounced to login intermittently.
- *Found by:* intermittent behaviour in use.
- *Ask early:* do any read paths call write or rotate endpoints, including server-to-server calls whose cookies are discarded?
- *Check:* a search for refresh or mutating calls inside guards and loaders.

**5.3 Side effects failed silently.**
- *Surfaced late:* an expected e-mail never arrived, and nobody could tell why: outbound e-mails, webhooks, and syncs had no recorded outcome, so nobody knew which ones failed.
- *Found by:* the owner waiting for a message.
- *Ask early:* for each outbound side effect, what is recorded when it fails, who finds out, and can it be resent? (Technique E: send without a record of the outcome.)
- *Check:* a failed send appears in an operator view with a retry.

**5.4 Errors were flattened.**
- *Surfaced late:* catch blocks returned null or an empty list with no log, and routes turned every error, including a database outage, into "not found".
- *Found by:* a read-only quality audit, about nine months in.
- *Ask early:* what does the user and the operator see when this fails? Are expected refusals kept apart from faults in the logs?
- *Check:* a search for empty catches and blanket status mapping; an outage test that returns a server error, not "not found".

## 6. Customers and the customer's customer

**6.1 The customer needed to edit a message only a developer could change.**
- *Surfaced late:* the e-mail a buyer receives after paying (thanks plus the download link) was hard-coded. The customer had been told they could change their texts themselves; this one had no edit path.
- *Found by:* the owner asking, after checkout was built, whether a template existed for that e-mail.
- *Ask early:* list every artifact the end recipient receives (e-mails, receipts, PDFs, default texts). Who owns its wording, and how do they edit it? (The customer's customer perspective.)
- *Check:* each artifact maps to an edit surface the customer can reach, with safe typed fields rather than raw HTML, and a fallback when the custom text is missing or invalid.

**6.2 Messages went out under the platform's brand.**
- *Surfaced late:* receipts, deliveries, and auto-replies were sent from the platform's address and signed with its name instead of the customer's domain and name.
- *Found by:* the owner reviewing the buyer's experience, months after e-mail shipped.
- *Ask early:* whose brand does the end recipient see on each message: sender, reply-to, signature, domain? (Intake question 5.)
- *Check:* a walkthrough as the customer's customer, receiving every outbound message.

**6.3 Onboarding the next customer was the maintainer's manual work.**
- *Surfaced late:* the owner asked whether admin tools existed to set up a customer's mailboxes and sending domain, or whether everything had to be configured by hand each time.
- *Found by:* the owner, after several customers had been onboarded by hand.
- *Ask early:* walk customer N's onboarding step by step; which steps need the maintainer? (Technique M.)
- *Check:* a gated onboarding checklist where each step validates its prerequisite (for example, no invite is sent until the sending domain verifies).

**6.4 There was no safe way to test a live customer.**
- *Surfaced late:* exercising a real customer's site sent real e-mails and wrote real CRM records. A per-customer test mode was added: test e-mails go to the team, no CRM writes, test credentials used. Test contacts and tenants had also mixed with real data, with no archive or delete tool.
- *Found by:* the first end-to-end test on a live customer.
- *Ask early:* how does the team exercise a production customer without side effects, and how is test data isolated and removed?
- *Check:* a full flow in test mode leaves no trace in the customer's real data.

**6.5 A public form turned bad input into a lead.**
- *Surfaced late:* a public form accepted a blank required name and select values outside the options, then created a CRM contact and e-mailed the customer.
- *Found by:* manual testing of one customer's form, months after the endpoint existed.
- *Ask early:* what does each public endpoint accept (empty, whitespace, forged, oversized, replayed), and what downstream effects does one submission trigger?
- *Check:* server-side validation as strict as the form, checked against existing production submissions before tightening.

**6.6 Curl worked; the real browser behind the proxy did not.**
- *Surfaced late:* a page with a no-referrer policy posts `Origin: null`, and behind the reverse proxy the request URL said http while the browser said https; together they refused every buyer's form post. A typo in the e-mail field left the buyer on an empty form with no way out.
- *Found by:* a pre-launch walkthrough with simulated users.
- *Ask early:* has the flow run through the real browser, the real proxy, and the deployed route, including the recovery state after an error? (Technique R.)
- *Check:* one real submission through the public URL, and one deliberate error recovered from.

**6.7 Content stayed invisible on machines without GPU acceleration.**
- *Surfaced late:* a customer whose company disabled hardware acceleration saw sections stuck at zero opacity: scripts hid content to animate it in, and the animation never fired.
- *Found by:* the customer's complaint after launch.
- *Ask early:* is content visible by default, with motion only as an enhancement? Has the page run with reduced motion, no GPU, and no JavaScript? (Technique R.)
- *Check:* the page loaded under each condition; a fallback timer restores visibility if an animation did not apply.

**6.8 The UI called what the plan did not include.**
- *Surfaced late:* the home screen of the cheapest plan called campaigns, pipelines, and admin endpoints, each answering 403.
- *Found by:* a visual check after the plan matrix existed.
- *Ask early:* does the UI read the entitlement before calling an endpoint? (Technique R: run as each plan and role.)
- *Check:* the browser's network panel shows no 4xx responses on each plan's main screens.

**6.9 Test mode was visible to real visitors.**
- *Surfaced late:* a customer's account was in test mode with only test payment keys, yet the customer's public site kept showing a buy button, and a real visitor's click opened the provider's test checkout. The check from 6.4 (no trace in real data) passed; nobody had asked what an outsider sees meanwhile.
- *Found by:* the owner asking to hide the products until live keys existed.
- *Ask early:* while a customer is in test mode, what can a real visitor see and do? Can they start a purchase that will never be honoured? (The customer's customer perspective.)
- *Check:* with test mode on, load the public site as an anonymous visitor: no step leads to a test checkout, or the page says plainly that buying is not open yet.

**6.10 A fallback state contradicted the rest of the page.**
- *Surfaced late:* with the products hidden, the site fell back to "order by message" buttons, while its FAQ still promised that access arrives by e-mail automatically. Each part was correct on its own; together they told the visitor two different stories.
- *Found by:* a review of the hidden state, after the change.
- *Ask early:* when a feature degrades or is switched off (empty catalog, provider down, test mode), does every other text on the page still tell the truth?
- *Check:* view each degraded state and read the whole page, FAQ and footer included, not only the section that changed.

## 7. Process in agent-assisted projects

**7.1 Green tests proved nothing.**
- *Surfaced late:* tests that asserted `true == true`, tests that exercised a copy of a route, end-to-end tests that were written but never run, and empty test shells, all counted as green.
- *Found by:* a dedicated audit that sabotaged the code: 42 deliberate breaks had to turn 42 tests red.
- *Ask early:* if the guarded code is removed, does a test fail?
- *Check:* break the guard on purpose, see red, restore, see green. A skipped test counts as a failure.

**7.2 Rules were repeated until they were written down.**
- *Surfaced late:* the owner stated the same rules many times (update the docs before merging; check every UI state before pushing; never delete without asking; do routine git operations without asking) before each became a line in the repository's instruction file.
- *Found by:* the owner's frustration.
- *Ask early:* which corrections has the owner made more than once? Each is a missing requirement in the instruction files or a missing test. (Technique K.)
- *Check:* the instruction files contain each repeated rule as a requirement ("a change must ..."), not as a note.

**7.3 Numbers in the docs drifted every week.**
- *Surfaced late:* counts of services, routes, tools, and tests in the docs went stale after nearly every change; many commits were only "docs: re-measure counts".
- *Found by:* repeated mismatches.
- *Ask early:* does every number in the docs name the command that re-measures it?
- *Check:* run each command and compare; a number with no command is removed or marked "not re-measured".

**7.4 Removing a concept left references behind.**
- *Surfaced late:* after an integration was dropped, a contact field still offered it; docs, specs, and agent configuration still mentioned it.
- *Found by:* the owner noticing a leftover in the UI.
- *Ask early:* what is every spelling of the removed concept, and where can it live (code, UI strings, stored data, docs, the deployed build)?
- *Check:* a search for each spelling returns zero hits everywhere, repeated after the change; the served build is checked, not only the branch.

**7.5 Leftover agent workspaces broke the checks.**
- *Surfaced late:* a nested worktree an agent had left inside the repository carried its own linter config, and the repository-wide check failed on it.
- *Found by:* a failing check unrelated to the change.
- *Ask early:* do agents leave worktrees, scratch folders, or caches inside the repository, and are they ignored by tooling?
- *Check:* `git status` and the linter's file list show no agent workspaces.

**7.6 Process tools were adopted, then dropped.**
- *Surfaced late:* a spec layer with traceability annotations cost many commits of upkeep and was removed when the owner said they do not read specs; business rules moved into tests and plain-language decision records. Several orchestration tools came and went the same way.
- *Found by:* the owner's review of what they actually used.
- *Ask early:* how will the value of a process tool be measured (usage counts, defects caught), and who reads its output?
- *Check:* usage numbers from logs before recommending or keeping a tool.

**7.7 Requests stacked up and were forgotten.**
- *Surfaced late:* the owner kept adding ideas during long sessions, and neither the owner nor the agent remembered all of them later; requests were lost between context compactions.
- *Found by:* the owner.
- *Ask early:* is there one durable list of open requests, each with its state, that survives context loss and handovers?
- *Check:* every report ends with the numbered open list; nothing leaves the list without evidence that it was done or an explicit drop.

**7.8 The owner's constraints arrived as corrections after code existed.**
- *Surfaced late:* no legacy code to support; one machine only; the database must sleep when nobody uses it; mail comes from the customer's domain; reuse a named design system. Each reached the code as a correction.
- *Found by:* rework.
- *Ask early:* the owner intake in `SKILL.md` step 2. These cost one question each.
- *Check:* the answers written where every later session reads them.

**7.9 A production test made something public, and the script reported success.**
- *Surfaced late:* an automated end-to-end test in production created a temporary product to exercise the owner's panel. A scripted click on a framework-controlled checkbox did not register, so the product was saved active and could be bought for about a minute. The script finished as if every step had worked.
- *Found by:* reading the stored record back after the run.
- *Ask early:* when a real-path test runs in production, what is its least exposed starting state, and does each automated step read the stored state back before the next step can expose anything? (Technique R.)
- *Check:* the test creates in the hidden or inactive state, asserts the stored state after every UI action, watches the public surface during the run, and removes what it created.

**7.10 The open-request list grew until it stopped helping.**
- *Surfaced late:* a tool recorded every message in the session as an open request, as 7.7 asks. Within about a week it held about 80 items, including status questions answered in the same turn, answers to the agent's own questions, and reports handed back by sub-agents, so the real open work was hard to see.
- *Found by:* the agent reading the list at the start of a session.
- *Ask early:* does a question answered in its own turn leave the list at once? Are duplicates merged? Is the list's size, and whether it grows or shrinks, part of each report?
- *Check:* every item on the list is open work with a next step or is blocked on a named person; items answered, duplicated, or dropped are closed with a reason.

## Recurring root causes

1. **Duplicated enforcement drifts.** Tenant filters, entitlements, and plan flags decided in more than one place.
2. **Verified in isolation, not through the real path.** The handler but not the proxy, the unit but not the browser, the SQL but not real data, the docs but not the provider.
3. **State is not where the process is.** Memory, one machine's disk, a cache that a deploy invalidates.
4. **The vendor, not the code, was the constraint.** Quotas, sandbox behaviour, deprecations, platform caps.
5. **Failure and recovery states were designed last.**
6. **Concepts collided in one field or key.**
7. **The second actor was never asked.** Who owns the credential, whose brand the end recipient sees, who can test.
8. **Promises ran ahead of the platform.** Sales copy said "you can edit it yourself" before the edit path existed.
9. **Rules lived in conversation, not in the repository.** Until written as a requirement or a test, they were repeated.
10. **Nobody looked from outside, or at what stopped.** Test mode and fallbacks were judged by internal state, not by what a visitor sees; an inbound stream that stopped sent no error; a scripted step that did nothing reported success.
