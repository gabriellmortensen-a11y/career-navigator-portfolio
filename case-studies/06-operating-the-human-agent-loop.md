# Case study 06 — Operating a product with an implementation agent

**One line:** Building with AI coding agents compressed the step from hypothesis to working
software to minutes. That made the product side of the loop the bottleneck: deciding, testing and
saying no. I built the process controls that let it run on a real production system without
breaking it.

**Audience notes.** *Product:* the human/agent loop as a way of working, and its failure modes.
*TPM:* release governance, incident response and turning operational feedback into product changes.
*Engineering:* what agents get wrong, and the guardrails that held.

---

## Context

I wrote none of Career Navigator's code. That was deliberate. The project was also an experiment in
what product development looks like when a product manager works with an implementation agent
almost in real time ([H-16](../evidence/03-claim-index.md#h-16)).

**Volume, as size not quality.** From 2026-10-03 to 10-24 the application received 683 non-merge
commits, 652 of them with a Claude co-author trailer, and the busiest days had 50–73 commits
([M-31](../evidence/04-metric-ledger.md#m-31)). Live's history from the extraction to `e900315`
(2026-12-21) holds 1,064 non-merge commits, 1,017 with the trailer; all 208 since the last portfolio
release carry it, and about 94 of those cite a decision or request of mine
([M-140](../evidence/04-metric-ledger.md#m-140)). The pace was uneven: 72 commits in the week of
2026-12-14, 50 of them on one day, and none from 2026-11-19 to 12-07
([M-140](../evidence/04-metric-ledger.md#m-140), [M-141](../evidence/04-metric-ledger.md#m-141)).

**The loop:**
1. I use the product on my real job search.
2. I notice something wrong or missing.
3. I describe the behavior I want and the constraints.
4. The agent investigates, proposes, implements and tests.
5. I check it on Beta.
6. It ships, or it doesn't.

## The problem: speed in both directions

Fast implementation has a mirror image: **fast regression.** Agents:
- reintroduced superseded rules from older documents;
- shipped changes I hadn't seen;
- once destroyed data;
- often proposed a "check that fixes it" instead of a fix.

In the earlier build I had to retire one rule twice ("I keep telling you that") and another only on
"the third time of asking" ([H-12](../evidence/03-claim-index.md#h-12)).

## My ownership

This case is about *my* side of the loop:
- deciding what gets built and what gets reverted;
- setting the rules agents must follow;
- running the release gate;
- interpreting incidents.

The agents wrote the scripts and tests that enforce those rules.

## Constraints

- **One production system, one person's real data, live use.** Live breakages cost me real
  applications.
- **A tiny, cheap host:** two cores, shared by Beta, Live and the database. It is why model work runs
  two at a time for everybody: more at once was measured slower, not faster
  ([P-43](../evidence/03-claim-index.md#p-43), [M-135](../evidence/04-metric-ledger.md#m-135)).
- **No team to review changes.** The controls had to work with one product owner and one agent.

## What went wrong, and what changed

| Date | What happened | Root cause | Change at the source |
|---|---|---|---|
| 2026-09-28 (earlier build) | A deploy override skipped the release proof and shipped untested code to the database I apply for jobs with | An override added as a hotfix path after Live broke, with no recorded owner decision behind it | Removed after 26 hours; the rule "never push to Live without the tests being complete, without my approval" ([H-11](../evidence/03-claim-index.md#h-11)) |
| 2026-10-02 | Change after change broke a 10,000-test legacy suite; a page-fitting pipeline rationed real evidence away | Accumulated machinery nobody could reason about | I had the approach deleted, "rather than parked"; then the **extraction** into a clean application with a sub-1,000-test target ([P-30](../evidence/03-claim-index.md#p-30)) |
| 2026-10-05 | While tenancy was being built, an agent's cleanup script deleted 17,183 rows across 50 tables, connected as schema owner, which bypasses row-level security | The runtime and maintenance roles could bypass row-level security | Forced RLS, a non-owner runtime role, explicit-account imports. Lost artifacts documented as lost; the tests that audit them are skipped, never re-pinned ([H-17](../evidence/03-claim-index.md#h-17)) |
| 2026-10-08 | A deploy restarted Live 3 s after I added a posting; its indexing vanished | Work accepted as an in-memory task | Durable background operations; deploys drain running work ([P-09](../evidence/03-claim-index.md#p-09)) |
| 2026-10-12/13 | Proposals to fix bad output with an automatic repair step | Catch-and-repair instinct | The project rule: **defects are fixed at their source**; one writer pass, one editor pass, no loops ([Product 02](../product/02-principles.md)) |
| 2026-10-14 | Several changes went straight to Live; I found labels shifting, status not saving, slow pages | No gate between "done" and "Live" | **Beta first**; Live deploys only from a branch of commits I approved after using them on Beta ([P-11](../evidence/03-claim-index.md#p-11)) |
| 2026-10-14 | Model spend was invisible: Jev recorded at $0, some calls unrecorded, failures erased by rollbacks | Each transport recorded itself differently, or not at all | Every call recorded at the governed boundary; spend and failure pages; alerts ([P-03](../evidence/03-claim-index.md#p-03), [P-18](../evidence/03-claim-index.md#p-18)) |
| 2026-10-19 | I'd asked for "no suite" pushes for speed; then reversed it | Speed over safety | **The full suite on the exact Live code before any Live deploy** |
| 2026-10-19 | Pages took 4–6 s while background work ran | Work threads in the web process on a 2-core host | A separate, lower-priority runner process ([M-29](../evidence/04-metric-ledger.md#m-29)) |
| 2026-10-21 | Beta and Live had diverged; each change needed two test runs | Parallel histories | Unified: the same code, schema and documents, with only the labs different. *Replaced on 2026-10-28, when I kept three Beta-only features off Live ([DEC-50](../product/07-decision-log.md#dec-50))* |
| 2026-10-28 → 12-14 | Live ran its own line: each release was rebuilt from Beta's commits by cherry-pick, with its own migration copies | Features I kept off Live, and a Beta full of labs | I stopped using the labs ("I dont use beta labs at all"), Beta was put on Live's code, and both share one branch line again, Beta first ([P-37](../evidence/03-claim-index.md#p-37), superseded by [P-39](../evidence/03-claim-index.md#p-39); [DEC-121](../product/07-decision-log.md#dec-121)) |
| 2026-12-08 | The runner claimed nothing for about 12 hours on Live and Beta while reporting itself running ([M-136](../evidence/04-metric-ledger.md#m-136)) | Each failed claim during a database restart kept a slot | The slot is given back when a claim fails ([P-43](../evidence/03-claim-index.md#p-43)). Detection is still open: no alert reads waiting work ([D-55](../evidence/05-discrepancies.md#d-55)) |
| 2026-12-11 | OpenAI retired the default model; résumé runs failed on Live ([M-133](../evidence/04-metric-ledger.md#m-133)) | One provider for every unassigned task, no failover | I chose to switch Live to Claude Sonnet 5.5 at once, without Beta or the full suite; the schema fix it needed went the same way. It worked, and it skipped every routing control I had ([P-40](../evidence/03-claim-index.md#p-40), [DEC-112](../product/07-decision-log.md#dec-112), [D-52](../evidence/05-discrepancies.md#d-52)). A failover model is on hold ([D-53](../evidence/05-discrepancies.md#d-53)) |
| 2026-12-11 | I named one defect; an agent bundled six edits, and two blind rounds showed the bundle no better than Live at about a third more cost | The agent widened the change past what I named | **One named defect, one change** ([DEC-114](../product/07-decision-log.md#dec-114)) |
| 2026-12-12 | Jev's prepaid credits ran out; runs carried on, and an agent reported refused readings as results before correcting itself ([M-139](../evidence/04-metric-ledger.md#m-139)) | A refused reading is recorded as a failed call and read as "no answer" | Credits added; agents check a run's failed calls before reporting it. The code still does not mark such a run ([D-54](../evidence/05-discrepancies.md#d-54)) |

## Alternatives considered

| Option | Why not |
|---|---|
| Review every diff myself | Not my role, and not where the value of the loop is. I review behavior on Beta instead |
| Let the agent deploy to Live when tests pass | Tests passed when the product was wrong; many defects were found only by use |
| Freeze features while hardening | Usage drove every important fix; freezing would have hidden the next defect |

## Decision and reasoning

**I govern behavior and gates; the agent governs code.** Concretely:

1. **Rules live where agents read them.** Three product rules are in the repository's agent
   instructions (`CLAUDE.md`): the first with its date and my words, the second with its date. My other working rules (ask
   before any spend, show the work after a paid run, Beta first, the full suite before Live, no
   controls nobody asked for, no invented rules, one named defect one change, better than Live as the
   measure) are in the agents' memory notes, outside the repository
   ([P-38](../evidence/03-claim-index.md#p-38)). Four set before 2026-10-31 are logged in this
   release ([DEC-144](../product/07-decision-log.md#dec-144)–[DEC-147](../product/07-decision-log.md#dec-147)).
   The baseline's lesson was that "documents do not help if a session never looks at them"
   ([H-12](../evidence/03-claim-index.md#h-12)).
2. **Every rule has an enforcement point, or says that it has none.** That might be a schema
   constraint, a contract test, a release script that stops at Beta, or a test that fails if a model
   is called in Assess my fit (the flow is still named Chart My Course in code). (That test allows exactly two stated exceptions, both chosen by me:
   [A-05](../evidence/03-claim-index.md#a-05), [A-124](../evidence/03-claim-index.md#a-124).)
   Prose alone wasn't enough. Some rules still have no code behind them: asking before spend, the
   full suite before Live (`deploy.sh` runs no tests), and never deploying over running work. Those
   hold only as long as the agents follow their instructions ([Product 02](../product/02-principles.md)).
3. **The release gate is a person using the product.** `ship.sh` stops at Beta: "the step between
   Beta and Live is a person opening the product".
4. **Disclosure over cosmetics.** Incidents are recorded in the commit that recovers from them,
   including the data-loss incident. Data that could not be restored is documented as lost, not
   re-created.

## Verification

- **Live deploys** came from the `live-approved` branch from 2026-10-14 (75 pushes to 2026-10-25),
  from a branch per release rebuilt by cherry-pick from 2026-10-28, and since 2026-12-14 are the same
  commits Beta ran ([P-11](../evidence/03-claim-index.md#p-11), [P-39](../evidence/03-claim-index.md#p-39)). That each
  followed my use of the change on Beta is my account; git records the commits, not the approvals.
- **Deploys** back up the database, drain running work, publish governed documents with a snapshot,
  probe the site, and roll back automatically on failure ([P-10](../evidence/03-claim-index.md#p-10)). Backups are kept
  by a retention rule I set ([P-45](../evidence/03-claim-index.md#p-45)).
- **Contract tests pin the rules:**
  - the governed model boundary;
  - tenancy;
  - the clean-room independence from the old codebase;
  - the role boundary;
  - "no model call" in the flows that must have none.
- **Last recorded full count:** 4,704 passed and 5 failed on `af84408` (2026-12-18), the parent of
  `3bb67d8`, Live before `e900315`. The five are known local failures that also fail on unchanged Live code
  against the local test database; their cause is not recorded, and skips were not recorded. The run
  before the `e900315` deploy is recorded only as "the five known failures"
  ([M-143](../evidence/04-metric-ledger.md#m-143), [D-57](../evidence/05-discrepancies.md#d-57)). The suite holds 4,244 test
  functions in 272 files ([M-142](../evidence/04-metric-ledger.md#m-142)). These run results are session records, not
  commits. Earlier runs: 3,135 passed, 0 failed, 141 skipped on 2026-10-21, most skips auditing data
  lost on 2026-10-05 ([M-30](../evidence/04-metric-ledger.md#m-30)); and the run for release 2026.10.1
  ([M-79](../evidence/04-metric-ledger.md#m-79)).

## Results

- **No Live incident of the earlier kinds since the gates went in.** That rests on my own use, not a
  formal measure: no lost accepted work, no invisible spend, and no straight-to-Live change except
  one I chose: on 2026-12-11, when a provider retired the default model, the switch and its fix went
  straight to Live ([DEC-112](../product/07-decision-log.md#dec-112)). New kinds of incident did
  happen, in the runner, the model provider and Jev's credits (above).
- **Features still shipped daily**, now through Beta, with the evidence chat, own interview questions,
  quick answers, Discover Jobs, apply kits, assess-first and gap themes all arriving in the ten days
  after the gates.
- **Review findings stay findings.** This portfolio's reviews turned up several defects:
  - an eligibility pattern that over-matches technical requirements;
  - the walkthrough using unchosen evidence;
  - a default-model configuration that still names retired models ([D-49](../evidence/05-discrepancies.md#d-49));
  - no alert on waiting work, and runs that complete on refused Jev readings
    ([D-55](../evidence/05-discrepancies.md#d-55), [D-54](../evidence/05-discrepancies.md#d-54));
  - two security and privacy findings, whose details are withheld from this public version until
    they are fixed.

  They are recorded with evidence, not quietly patched ([Discrepancies](../evidence/05-discrepancies.md)).

## Limitations

- **The loop still depends on me noticing.** Many defects surfaced only because I used the product
  daily. Without that, they would have shipped. Automated support checks on Live résumé text are not
  in place ([K-23](../evidence/03-claim-index.md#k-23)).
- **Agents still drift.** Stale "Beta only" comments, outdated documents and the README's legacy
  pipeline are visible in this review ([D-03](../evidence/05-discrepancies.md#d-03),
  [D-18](../evidence/05-discrepancies.md#d-18)). A commit made `main` the integration branch on
  2026-10-29; work has not flowed through it since ([D-58](../evidence/05-discrepancies.md#d-58)).
- **The release gate has known failures in it.** The full suite runs with five known local failures
  whose cause is not recorded, and the rule that it runs before Live is held by instructions, not by
  the deploy script ([D-57](../evidence/05-discrepancies.md#d-57)).
- **One person is one reviewer.** No second human reviews behavior.

## What I learned about the loop

1. **The bottleneck moves to judgment.** When implementation is nearly free, the scarce skills are
   deciding what not to build, noticing when a fix is really a patch, and saying no to a passing
   test suite.
2. **Rules need a home and an enforcement point**, or an agent will helpfully undo them.
3. **Use beats tests for finding what matters.** Tests protect what you already understand. Daily use
   finds what you don't.
4. **Speed has to be spent on reversibility.** Beta-first releases, durable work, automatic rollback,
   document snapshots and kept backups are what made shipping this fast survivable.
5. **The fastest fix can skip every control.** When a provider retired the model under the product,
   a host setting and a code fix restored it within the hour ([M-133](../evidence/04-metric-ledger.md#m-133)), and went
   around the governed assignments, model check, Beta and the full suite. A failover model is the planned answer, and I put it on hold
   ([D-52](../evidence/05-discrepancies.md#d-52), [D-53](../evidence/05-discrepancies.md#d-53)).
