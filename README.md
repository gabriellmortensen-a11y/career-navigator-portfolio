# Career Navigator — product portfolio

**Gabriel Mortensen · product owner** · Portfolio release **2026.12.0** (2026-12-21) · describes the live application as of 2026-12-21 (commit `e900315`)

Career Navigator helps a job seeker do three things:
1. turn a long, messy career into **evidence they approve**;
2. see what a specific job asks for that their evidence does or doesn't show;
3. close the gaps that matter, then **write, apply and prepare from that evidence alone**.

It runs in production beside a Beta environment where changes are tried first (one named exception,
below), and since 2026-12-14 the two share one line of code again: a change runs on Beta first, and
Live takes the same commits on my word. I built it for my own job search first, and it's still
mostly my own record it's tested on.

> The bottleneck isn't generating a career artifact. It's building a durable understanding of the
> person that the artifact can be grounded in.

## The problem

Writing a résumé isn't the hard part. Remembering everything you've done, knowing what you can
actually show, and choosing what matters for *this* opening is. AI résumé tools mostly solve the easy
part. They make thin profiles sound better, which makes unsupported claims cheap: "supported the
migration" becomes "led the migration", and the posting's own phrases come back as experience. I
wanted the opposite: **discovery before representation, and nothing on the page the person can't
defend in an interview.**

## My role

**I'm the product owner, and I wrote none of the code. That was intentional.** The project was also
an experiment in building a real product with an AI implementation agent (Claude Code), almost in
real time.

| I did | The agents did |
|---|---|
| Identified problems from daily use | Implemented changes |
| Defined behavior and constraints | Wrote code and tests |
| Challenged designs | Ran investigations and measurements |
| Tested on a real job search | Reported their findings and their own mistakes |
| Read failures and measurements | Deployed to Beta and, on my word, to Live |
| Chose experiments and approved spend | |
| Accepted or reverted changes | |
| Ran the release gate | |

Live's history from the extraction (2026-10-03) to `e900315` holds 1,064 non-merge commits, and
1,017 of them carry a Claude co-author trailer, as do all 208 since the last portfolio release. That
is size, not quality ([details and evidence](product/01-problem-users-and-role.md#my-role),
[M-140](evidence/04-metric-ledger.md#m-140)).

## What works today

Everything in this table runs on Live at `e900315`. Each row links to the document that describes
it; statuses are defined in [COMPATIBILITY](COMPATIBILITY.md#status-vocabulary) and held in the
[claim index](evidence/03-claim-index.md). Since 2026-12-11 every model task without an assigned
model runs on Claude Sonnet 5.5, a host setting ([P-40](evidence/03-claim-index.md#p-40)).

| Capability | What it means for the person | Status |
|---|---|---|
| **Governed career record** | Nothing becomes "true" without the person's press, with three named exceptions: automatic story composition, a brought résumé accepted as is, and one US-spelling change I approved in writing. Evidence from two jobs can never merge into one claim, and the database refuses it. Before Navi drafts, Jev looks for the same work on the record so the draft is written onto that piece, and Navi asks which project a piece was part of when it names none | Verified; story composition ([K-06](evidence/03-claim-index.md#k-06)), same-work drafting ([K-38](evidence/03-claim-index.md#k-38)) and merge cards ([K-39](evidence/03-claim-index.md#k-39)) limited ([Knowledge](knowledge/00-README.md)) |
| **Evidence from connected assistants** | ChatGPT, connected over MCP, reads the record through eight read tools. Only if the person allows it on the consent page, a ninth tool queues statements. Nothing queued is evidence: each is added only when the person approves it on their own page, and a record it would replace is retired only on their press | Verified ([K-36](evidence/03-claim-index.md#k-36), [A-56](evidence/03-claim-index.md#a-56)); code comments still call the connector Beta-only ([D-01](evidence/05-discrepancies.md#d-01)) ([Applications 06](applications/06-sharing-and-integrations.md#chatgpt-connector-mcp)) |
| **Résumé import and first steps** | A résumé is read by rules, with no model, its projects included, and the person can correct every job's employer and title before Approve. Every piece is written, then indexed together. While it saves, Navi asks four questions about what they are looking for, mostly by tap, and a posting saved meanwhile is read early so its fit starts when the save finishes | Verified ([K-12](evidence/03-claim-index.md#k-12), [A-154](evidence/03-claim-index.md#a-154)–[A-156](evidence/03-claim-index.md#a-156)); the phone header fix limited ([A-157](evidence/03-claim-index.md#a-157)) ([Applications 06](applications/06-sharing-and-integrations.md#a-new-persons-first-steps)) |
| **Job Fit (Assess my fit)** | Each requirement is marked strong, light or missing, kept in the posting's own Required and Nice-to-have groups and ordered by a reading of the posting. A *gap* is only what a recruiter or hiring-manager persona would likely pass on. Code, embeddings and Jev decide, with two model steps I chose: one call divides a line that lists several asks, and one reads the posting alone for what the job is about and, in the same call, orders its requirements. The Job Fit tab leads with that reading, then a summary written by code and each requirement with its evidence | Verified ([A-05](evidence/03-claim-index.md#a-05), [A-124](evidence/03-claim-index.md#a-124)–[A-126](evidence/03-claim-index.md#a-126)); calibration limited ([A-06](evidence/03-claim-index.md#a-06)) ([Applications 01](applications/01-job-analysis-and-assessment.md)) |
| **Reviewing gaps with Navi, and Growth** | *Review with Navi* opens the job's chat on one requirement, one gap at a time, and every reply ends with what Navi needs from the person. Once the two personas have read the résumé, each gives a likelihood and a checklist of its must-haves, with the risk in words. Navi can draft one bullet from a piece of the record, which *Use it* puts on the résumé. A gap accepted as it stands stops being one to review, so the job can read Ready to apply while its fit stays as it was; one the person can't close yet can become a Growth item with an action plan | Verified ([A-127](evidence/03-claim-index.md#a-127)–[A-134](evidence/03-claim-index.md#a-134)); the chat's shape ([A-135](evidence/03-claim-index.md#a-135)), themes ([A-09](evidence/03-claim-index.md#a-09)), requirement parts ([A-10](evidence/03-claim-index.md#a-10)) and the wording of Navi's bullets ([A-133](evidence/03-claim-index.md#a-133)) limited ([Applications 02](applications/02-gap-conversations.md)) |
| **Résumés from evidence only** | Every story selection chose for a requirement is written; a recruiter persona picks by number among the rest, and each bullet is written as its finished line, one per story, from the role's chosen stories only. The summaries are written from a positioning brief, and their writers never see the posting. Once the bullets are written, long roles are grouped under subheadings named for what the posting asks; then comes one editor pass, and then the page is fitted against the printed PDF. The résumé opens as soon as it is written, and the two personas read it only when the person presses. Each bullet names its source story, and a line's citations follow its words | Verified ([A-11](evidence/03-claim-index.md#a-11), [A-99](evidence/03-claim-index.md#a-99), [A-136](evidence/03-claim-index.md#a-136)); summary isolation and carrying must-haves into a new résumé limited ([A-83](evidence/03-claim-index.md#a-83), [A-138](evidence/03-claim-index.md#a-138)); named residual risks ([Applications 03](applications/03-resume-planning-writing-review.md)) |
| **Discover Jobs** | One search page, built only from the person's own roles: ATS public APIs, employer pages and, where switched on, the `site:` searches a person would type, with the employer's name read from its own board. Openings are screened on the employer's own posting, closed and unreadable ones are kept apart, the strongest are shortlisted with a quick read, and *Optimize my search* has Navi suggest changes that are made only on the person's press | Verified ([A-30](evidence/03-claim-index.md#a-30), [A-142](evidence/03-claim-index.md#a-142)–[A-147](evidence/03-claim-index.md#a-147)); a remote role placed abroad can pass on one source ([D-74](evidence/05-discrepancies.md#d-74)) ([Applications 04](applications/04-discovery-to-application.md#1-discover-jobs)) |
| **Opportunities, applications and tracking** | Opportunities are grouped by priority (Apply now, Work on evidence, Low fit, Not assessed), each with its fit beside the title. The Apply tab holds a preview of the printed résumé, Greenhouse apply kits, an application chat that drafts each answer from checked evidence, and *Mark as applied*; a browser extension (developer-mode install) fills forms and **never submits**. Interviews with a time are reminded by email (Live only), and Job Fit Performance sets each application's fit beside what happened | Verified ([A-140](evidence/03-claim-index.md#a-140), [A-148](evidence/03-claim-index.md#a-148), [A-150](evidence/03-claim-index.md#a-150), [A-151](evidence/03-claim-index.md#a-151)); extension and rejection-stage tracking limited ([A-39](evidence/03-claim-index.md#a-39), [A-42](evidence/03-claim-index.md#a-42)) ([Applications 04](applications/04-discovery-to-application.md)) |
| **Interview coach** | Reads the role from the posting alone, then coaches each interview from verified claims only. Every line of a draft has a footnote showing the words it rests on. Work the person tells is parsed, looked for on their record and offered as reuse, amend or add, saved only by their press; bounded company research sits beside it | Verified ([A-63](evidence/03-claim-index.md#a-63), [A-65](evidence/03-claim-index.md#a-65)); footnotes and reading what a message means limited ([A-64](evidence/03-claim-index.md#a-64), [A-66](evidence/03-claim-index.md#a-66)) ([Applications 05](applications/05-research-and-interview-prep.md)) |
| **Navi, the chat on every page** | Opens beside any page, for that page, and reads the person's own account (opportunities, reviews, résumés sent) through read-only operations. A quote of the record in a reply is a citation that opens it, and any save card can search the record for what it would add | Verified ([A-102](evidence/03-claim-index.md#a-102), [A-160](evidence/03-claim-index.md#a-160), [K-42](evidence/03-claim-index.md#k-42)); rail behavior and read thresholds limited ([A-106](evidence/03-claim-index.md#a-106), [A-104](evidence/03-claim-index.md#a-104)) ([Applications 07](applications/07-navi-and-career-chat.md)) |
| **Living résumé** | A public link, made on one Sharing screen that previews exactly what each role shares, answers about the person's career only from what that link shares, turns a pasted posting into a résumé-shaped answer, labels interpretations as interpretations, and can show approved GitHub portfolio documents apart from the evidence | Verified ([A-55](evidence/03-claim-index.md#a-55), [A-153](evidence/03-claim-index.md#a-153)); strengths-only and pronoun rules limited ([A-113](evidence/03-claim-index.md#a-113), [A-115](evidence/03-claim-index.md#a-115)) ([Applications 06](applications/06-sharing-and-integrations.md#the-living-résumé)) |

## The decisions that shaped it

1. **Put rules where they can't be argued with.** The role boundary, tenancy and the single evidence
   writer live in the database schema and contract tests. Every time a rule lived only in prompts or
   prose, an agent eventually undid it. Product 02 now says which of my rules code holds and which
   only the agents' instructions hold ([Case study 01](case-studies/01-governed-career-evidence.md),
   [P-38](evidence/03-claim-index.md#p-38)).
2. **Fix defects at the source, never paper over them.** I rejected an automatic "repair" step the
   day it shipped. Overlong summaries were fixed by changing the writer's output shape, and
   mis-attributed bullets by a schema ([Product 02](product/02-principles.md)).
3. **Separate selection from writing.** The job's requirements go to the selector, never to the
   bullet writer. The summaries are planned by a model that reads the posting, but written by one
   that only ever sees the plan ([Case study 02](case-studies/02-preventing-unsupported-claims.md)).
4. **A probability model selects; language models only reason and write.** Ranks and states moved to
   fixed yes/no questions to Jev, a hosted probability model, with thresholds in code. Nine named
   places still use a language model, the résumé selector and the ordering of a posting's
   requirements among them, and since 2026-11-10 Claude Haiku also decides how long roles are grouped
   under subheadings, which I chose knowingly
   ([D-10](evidence/05-discrepancies.md#d-10)). Against embedding similarity, Jev kept more of the
   directly relevant evidence on logged readings
   ([Case study 03](case-studies/03-evaluation-quality-latency-cost.md)).
5. **Automate up to a decision, then stop.** Assess before writing; the readers read only when
   pressed; never auto-submit
   ([Case study 04](case-studies/04-connecting-discovery-to-application.md)).
6. **A gap is what a reader would act on.** Everything else is optional. Once a reader persona has
   read the résumé, its own call replaces the estimate, and its must-haves become a checklist
   ([Case study 05](case-studies/05-gap-conversations-that-produce-evidence.md)).
7. **Beta before Live; Live only after I've used it.** A single small host, one production system,
   and an agent that ships fast in both directions. One named exception: the model switch of
   2026-12-11, below. Since 2026-12-14 Beta and Live share one branch line; Beta runs a change first
   and Live takes the same commits on my word (on 2026-12-21 Beta carried one change not yet on Live)
   ([P-39](evidence/03-claim-index.md#p-39))
   ([Case study 06](case-studies/06-operating-the-human-agent-loop.md),
   [Product 02 §10](product/02-principles.md#10-everything-goes-to-beta-first-live-only-after-ive-looked)).
8. **When a provider retires a model, switch by setting and fix what breaks at the source.** On
   2026-12-11 OpenAI retired the default model. I moved every unassigned task to Claude Sonnet 5.5
   that day as a host setting, without a Beta check or the full suite. Claude's structured output
   rejects some schema limits (such as item counts), so those limits now go into the schema's
   description, and code checks each answer against the full schema and refuses a non-conforming
   answer whole. The readers were not re-calibrated on the new model, and there is still no failover
   model
   ([Product 04](product/04-model-routing-cost-latency.md#the-switch-from-gpt-5-mini-to-claude-sonnet-55-2026-12-11),
   [DEC-112](product/07-decision-log.md#dec-112), [P-42](evidence/03-claim-index.md#p-42),
   [D-51](evidence/05-discrepancies.md#d-51), [D-53](evidence/05-discrepancies.md#d-53)).

## Verified results, with their limits

Each row is one measurement with its own system state. The three résumé rows come from three
different states (flow and model), so they sit side by side and are not a trend.

| Result | Measure | Limit |
|---|---|---|
| The step that turns raw evidence into standard career statements was mostly citing text the system had put into its own prompt. After the fix, prompt-sourced citations fell **49.47% → 3.62%** of proposals and the share accepted rose **19.65% → 45.65%** | Before/after on 8 real evidence records, reproduced by a second instrument | Earlier build (2026-08-13); one run per arm ([M-01](evidence/04-metric-ledger.md#m-01), [M-02](evidence/04-metric-ledger.md#m-02)) |
| Reading evidence for one posting: **1,164 → 68 judgments, 267 → 46 s, $0.45 → $0.04** | Same posting, before and after | One posting (2026-10-05) ([M-22](evidence/04-metric-ledger.md#m-22)) |
| On 309 logged readings, Jev kept **461 of 531** directly relevant pieces vs embedding similarity's **413** | Offline comparison | The reference is a model's verdicts ([M-23](evidence/04-metric-ledger.md#m-23)) |
| One Claude Haiku reading of a posting put **86.6%** of the employer's Required items in its top places on 9 tuning postings, and **80%** on 6 held back | Controlled experiment, 15 real postings with their own Required split hidden (2026-11-11) | Small; the order inside a group was not measured; it applies to postings without a split of their own, where the order is marked an estimate. The commit gives 80% on the held-back postings for one reading; the session record gives 80% for six Haiku readings averaged ([M-92](evidence/04-metric-ledger.md#m-92)) |
| Discover's quick read gave the same strong-or-not answer as a full assessment on **94.5%** of requirements, with about a tenth of the Jev questions | Replay of stored Jev answers, 16 assessments, 830 requirements (2026-12-10) | One account's record; stored answers, not fresh calls ([M-120](evidence/04-metric-ledger.md#m-120)) |
| Saving a 34-piece imported résumé: **203 s → 17.4 s** after the import fixes (concept vectors read once per process, a faster shortlist, every piece written first and indexed together). A new person's wait from Save to first fit: **245 s → 51 s** | Measured run on copies of Live (2026-12-10 → 12-14), and a timed walk of the same invented résumé (2026-12-14, session record) | One import; one run per arm; an invented person; not Live telemetry ([M-87](evidence/04-metric-ledger.md#m-87), [M-88](evidence/04-metric-ledger.md#m-88)) |
| Résumé, earliest state: **≈ $0.11** in writing and review model calls; median **207 s**; **17.6** bullets on average | Live telemetry, 32 résumés (2026-10-21 → 10-24): gpt-5-mini default, readers in every build, before the summaries were rebuilt | One account. Assessing a job cost ≈ $0.02 per run (an upper bound) on top ([M-03](evidence/04-metric-ledger.md#m-03), [M-05](evidence/04-metric-ledger.md#m-05), [M-07](evidence/04-metric-ledger.md#m-07), [M-51](evidence/04-metric-ledger.md#m-51)) |
| Résumé, after the speed route: median **$0.128** (mean $0.160), median **210 s** | Live telemetry, 17 résumés (2026-10-30 → 10-31): gpt-5-mini default, readers still in every build | One account; a run's recorded cost is an upper bound ([M-60](evidence/04-metric-ledger.md#m-60)) |
| Résumé on Claude Sonnet 5.5: the first Live run took **149 s** and cost **$0.331** | One run (2026-12-11, session record): Claude Sonnet 5.5 default, readers on the person's press, subheadings on every run | One run, not a cost per résumé. Its five summary calls ran in parallel and each paid to write the prompt cache, $0.18 of the total ([M-115](evidence/04-metric-ledger.md#m-115), [D-59](evidence/05-discrepancies.md#d-59)) |
| Summaries over the readability limit: **73% / 96% → 0 of 20** after the writer's output shape changed | Replay | That summary path was replaced on 2026-10-28 ([M-17](evidence/04-metric-ledger.md#m-17), [A-101](evidence/03-claim-index.md#a-101)) |
| A living-résumé answer cost about **$0.0007** in model calls | Live telemetry, 14 answers through links (2026-10-30 → 10-31) | One account's links; visitors are counted, never identified ([M-69](evidence/04-metric-ledger.md#m-69)) |
| Job discovery: 18 runs, 297 openings, 92 assessed, 54 recommended, **$1.86** in total | Live telemetry (2026-10-20 → 10-25), before the one search page and the site search | My account; recommendation isn't a hiring outcome ([M-10](evidence/04-metric-ledger.md#m-10)) |
| Up to **13 applications in 40 minutes** recorded | Status telemetry (2026-10-09 → 10-24) | Throughput, not success; "21 in 40 minutes" is not corroborated ([M-08](evidence/04-metric-ledger.md#m-08), [M-09](evidence/04-metric-ledger.md#m-09)) |

No Live telemetry was queried for this release; the newer rows come from experiments, replays,
measured runs and session records ([evidence/06](evidence/06-verification-log.md#release-2026120-2026-12-21)).

**What I don't claim:**
- **Interview or offer outcomes caused by the product.** There's no control group and one user. Job
  Fit Performance sets each application's fit beside what happened; it predicts and calibrates
  nothing ([A-150](evidence/03-claim-index.md#a-150), [D-19](evidence/05-discrepancies.md#d-19)).
- **That résumés are hallucination-proof.** No code checks Live résumé bullets against the evidence,
  and Jev's reading of each summary sentence is reported, never enforced; the controls are on the
  inputs. Besides the writer and the editor, four paths write résumé text: the subheadings step can
  rewrite similar bullets as one line before the editor reads them
  ([D-09](evidence/05-discrepancies.md#d-09)); a bullet the person takes from Navi skips the writer
  and the editor ([D-64](evidence/05-discrepancies.md#d-64)); Fix, on the person's press, can
  rewrite a line up to twice ([A-17](evidence/03-claim-index.md#a-17)); and a person-pressed button
  writes a missing summary ([A-90](evidence/03-claim-index.md#a-90))
  ([details](applications/03-resume-planning-writing-review.md#residual-risks)).
- **That the "recruiter" calibration predicts people.** It's agreement with model personas,
  calibrated while they ran on gpt-5-mini. They have run on Claude Sonnet 5.5 since 2026-12-11, with
  no re-calibration ([Product 05](product/05-quality-and-measurement.md#what-is-not-measured),
  [D-51](evidence/05-discrepancies.md#d-51)).
- **Today's cost of a résumé.** Every cost and time figure above from before 2026-12-11 belongs to
  the gpt-5-mini system; on Claude Sonnet 5.5 there is one measured Live run
  ([M-115](evidence/04-metric-ledger.md#m-115)) and one on a copy of Live's code
  ([M-117](evidence/04-metric-ledger.md#m-117), $0.290): single runs, not a cost per résumé.
- **That every rule is enforced by code.** Several of my working rules for the agents live only in
  their instructions, and the full suite before a Live deploy is the agents' rule, not the deploy
  script's ([P-38](evidence/03-claim-index.md#p-38), [D-57](evidence/05-discrepancies.md#d-57)).

## Reading paths

**Hiring manager, about 50 minutes:**
1. This page.
2. [Problem, users and my role](product/01-problem-users-and-role.md).
3. [Case study 02: Preventing unsupported claims](case-studies/02-preventing-unsupported-claims.md).
4. [Case study 06: Operating the human/agent loop](case-studies/06-operating-the-human-agent-loop.md).
5. [Principles](product/02-principles.md).

**Technical reviewer, about an hour:**
1. [System architecture](product/03-system-architecture.md) and the [diagrams](architecture/00-README.md).
2. [Résumé flow: what each stage sees](applications/03-resume-planning-writing-review.md).
3. [Evidence admission](knowledge/02-admission-and-acceptance.md), including evidence from connected assistants.
4. [Model routing, cost and latency](product/04-model-routing-cost-latency.md), including the 2026-12-11 model switch.
5. [Quality and measurement](product/05-quality-and-measurement.md).
6. [Interview coach](architecture/08-interview-coach.md) and [Navi's read layer](applications/07-navi-and-career-chat.md): where a model is shown only what was verified or read for it.
7. [Discrepancies](evidence/05-discrepancies.md): where the code and its own documents disagree.

**TPM / delivery:** [Case study 06](case-studies/06-operating-the-human-agent-loop.md) →
[Operations and privacy](product/06-operations-and-privacy.md) →
[Decision log](product/07-decision-log.md) → [Evolution](EVOLUTION.md).

**Looking for a specific artifact:** [INSPECT](INSPECT.md) lists where each kind of work can be inspected, linked to the exact section.

## How this portfolio is organized

| Folder | What's in it |
|---|---|
| [knowledge/](knowledge/00-README.md) | **Knowledge 4.0**: what is true about the person and how the system knows |
| [product/](product/00-README.md) | **Product 5.0**: why, principles, architecture, routing, measurement, operations, decisions |
| [applications/](applications/00-README.md) | **Applications 6.0**: what the person experiences, end to end |
| [case-studies/](case-studies/00-README.md) | Six case studies: problem, decision, alternatives, verification, limits, learning |
| [architecture/](architecture/00-README.md) | Eleven diagrams that separate code, Jev, model calls, human decisions, storage and external services |
| [evidence/](evidence/00-README.md) | Baseline, sources, **claim index**, **metric ledger**, discrepancies, verification log |
| [EVOLUTION.md](EVOLUTION.md) · [ROADMAP.md](ROADMAP.md) · [CHANGELOG.md](CHANGELOG.md) · [COMPATIBILITY.md](COMPATIBILITY.md) · [GLOSSARY.md](GLOSSARY.md) · [INSPECT.md](INSPECT.md) | History, future work (kept apart), releases, how the sections relate, terms, where to inspect each kind of work |
| [career-evidence/](career-evidence/README.md) | These learnings as an importable career-evidence file |

Unfamiliar terms (Jev, ATS, row-level security, `UNGROUNDED`…) are defined in the
[glossary](GLOSSARY.md). **Status vocabulary** used throughout: *Verified*, *Limited*, *Experimental*, *Planned*,
*Superseded* ([definitions](COMPATIBILITY.md#status-vocabulary)). The application's source is private. Every claim here cites the file, test or commit it rests on, so it
can be walked through on request.

© 2026 Gabriel Mortensen. All rights reserved; see [LICENSE](LICENSE).
