# Where to inspect the work

*An index of this portfolio by kind of artifact. The linked documents describe Live `e900315`
(2026-12-21) unless they say otherwise.*

Each entry links to the exact file, section or anchor and says in one line what it shows. This page
adds nothing of its own: every number and status lives in [evidence/](evidence/00-README.md)
([one home per topic](COMPATIBILITY.md#one-home-per-topic)). The application's source is private;
the linked documents cite the file, test or commit each claim rests on
([how to read a citation](evidence/00-README.md)).

**Sections:** [Product overview](#product-overview) · [Architecture](#architecture) ·
[Decisions](#decisions) · [Security and authorization](#security-and-authorization) ·
[Testing and verification](#testing-and-verification) · [Observability](#observability) ·
[Integrations](#integrations) · [New since 2026.10.1](#new-since-2026101) · [Case studies](#case-studies) ·
[Claims, metrics and discrepancies](#claims-metrics-and-discrepancies) · [Releases](#releases) ·
[Examples](#examples) · [Authorship](#authorship)

## Product overview

| Where | What it shows |
|---|---|
| [README → What works today](README.md#what-works-today) | Each capability on Live, what it means for the person, and its status |
| [Product 01 — Problem, users and my role](product/01-problem-users-and-role.md) | The problem, who it serves, why existing tools didn't fit, and who did what |
| [Product 02 — Principles](product/02-principles.md) | Eleven rules the system follows, the failure each came from, how each is enforced (by code or only by the agents' instructions), and named exceptions |
| [Knowledge](knowledge/00-README.md) · [Product](product/00-README.md) · [Applications](applications/00-README.md) | The three versioned sections, each with a table of its documents and what changed since the earlier layer |
| [GLOSSARY](GLOSSARY.md) | Plain-language definitions of the terms used throughout |

## Architecture

| Where | What it shows |
|---|---|
| [Product 03 — System architecture](product/03-system-architecture.md) | The narrative: components, the four kinds of work, authority boundaries, external services, and where the architecture came from |
| [Architecture 00 — Index and legend](architecture/00-README.md) | The diagram list and the one legend: deterministic code, Jev, language-model call, human decision, persistence, external service |
| [Architecture 01 — Components and boundaries](architecture/01-components.md) | Processes (the web server and the background runner), modules, the governed model boundary, the database and external services, plus a table of the boundaries the diagram encodes |
| [Architecture 02 — Evidence admission and acceptance](architecture/02-evidence-admission.md) | Every path into the career record and who decides |
| [Architecture 03 — Requirement analysis and evidence matching](architecture/03-requirement-analysis-and-matching.md) | Posting → requirements → stories → assessment, with the two language-model steps I chose |
| [Architecture 04 — Résumé planning, writing and review](architecture/04-resume-flow.md) | What each stage sees; where the job's requirement text goes and where it never goes |
| [Architecture 05 — Discovery through application tracking](architecture/05-discovery-to-tracking.md) | Search → screen → assess → write → kit → fill → submit → status |
| [Architecture 06 — Measurement and feedback](architecture/06-measurement-and-feedback.md) | Call ledger, observability, model check, calibration, release loop |
| [Architecture 07 — Historical and planned](architecture/07-historical-and-planned.md) | Earlier generations (not current) and planned work (not built), kept apart |
| [Architecture 08 — Interview coach](architecture/08-interview-coach.md) | The role read from the posting alone, verified claims per need, the coaching turn, footnoted draft lines, and the side paths: what a message means, disputes, told work, interview rounds |
| [Rendered diagrams](assets/diagrams/README.md) | SVG copies for viewers that don't render Mermaid; the Mermaid source in `architecture/` is authoritative |

## Decisions

| Where | What it shows |
|---|---|
| [Product 07 — Decision log](product/07-decision-log.md) | 147 dated decisions, `DEC-01` to `DEC-147`, each with its trigger and what it replaced. Every row has its own anchor, for example [`#dec-01`](product/07-decision-log.md#dec-01) |
| [Decision log → Before the baseline](product/07-decision-log.md#before-the-baseline-earlier-build-summarized) | DEC-01 to DEC-07: decisions from the earlier build that the current design rests on |
| [Decision log → Since the baseline](product/07-decision-log.md#since-the-baseline) | DEC-08 to DEC-143: decisions from 2026-10-02 to 2026-12-21 (DEC-76 onward since release 2026.10.1) |
| [Decision log → Working rules set earlier](product/07-decision-log.md#working-rules-set-earlier-logged-in-this-release) | DEC-144 to DEC-147: four working rules I set between 2026-10-11 and 2026-10-30, logged in release 2026.12.0 |
| [Decision log → Decisions still open](product/07-decision-log.md#decisions-still-open) | Thirteen decisions recorded as open, not inferred |
| [EVOLUTION](EVOLUTION.md) | How the design got from the July 2026 layer documents to the current application |

**Owner decisions.** The log states that decisions not marked "owner" were proposed by the
implementing agent and accepted by me. Rows that open with **Owner:** are mine:
[DEC-04](product/07-decision-log.md#dec-04), [DEC-06](product/07-decision-log.md#dec-06),
[DEC-07](product/07-decision-log.md#dec-07), [DEC-08](product/07-decision-log.md#dec-08),
[DEC-16](product/07-decision-log.md#dec-16), [DEC-17](product/07-decision-log.md#dec-17),
[DEC-18](product/07-decision-log.md#dec-18), [DEC-20](product/07-decision-log.md#dec-20),
[DEC-21](product/07-decision-log.md#dec-21), [DEC-22](product/07-decision-log.md#dec-22),
[DEC-23](product/07-decision-log.md#dec-23), [DEC-26](product/07-decision-log.md#dec-26),
[DEC-28](product/07-decision-log.md#dec-28), [DEC-29](product/07-decision-log.md#dec-29),
[DEC-30](product/07-decision-log.md#dec-30), [DEC-31](product/07-decision-log.md#dec-31) and
[DEC-32](product/07-decision-log.md#dec-32). Two more rows quote my words inside the decision
([DEC-33](product/07-decision-log.md#dec-33), [DEC-35](product/07-decision-log.md#dec-35)), and
[DEC-36](product/07-decision-log.md#dec-36) was triggered in part by a near-duplicate bullet I spotted.
Every row from [DEC-37](product/07-decision-log.md#dec-37) to
[DEC-147](product/07-decision-log.md#dec-147) is mine except [DEC-48](product/07-decision-log.md#dec-48),
[DEC-55](product/07-decision-log.md#dec-55), [DEC-60](product/07-decision-log.md#dec-60),
[DEC-61](product/07-decision-log.md#dec-61), [DEC-65](product/07-decision-log.md#dec-65),
[DEC-72](product/07-decision-log.md#dec-72) and [DEC-73](product/07-decision-log.md#dec-73), which
the implementing agent proposed (DEC-55 in answer to my request for half the time and cost).

## Security and authorization

| Where | What it shows |
|---|---|
| [Product 03 → Two authority boundaries](product/03-system-architecture.md#two-authority-boundaries-enforced-by-the-database) | A job owns its demand universe and a role owns what may compose, both enforced by the database; forced row-level security on every non-shared table, with a runtime role that owns nothing |
| [Product 06 → Tenancy and privacy](product/06-operations-and-privacy.md#tenancy-and-privacy) | Separation between accounts enforced by the database, not by queries, and how prompts, model outputs, search queries, shared links, the ChatGPT connector, API keys and a person's own data are handled |
| [Architecture 01 → Boundaries the diagram encodes](architecture/01-components.md#boundaries-the-diagram-encodes) | Each boundary, what enforces it, and the claim behind it, including Career Chat's read-only access and the GitHub portfolio |
| [Knowledge 02 — Admission and acceptance](knowledge/02-admission-and-acceptance.md) | Who may change the career record: proposal vs record, the single writer and its four operations, every way in (an assistant's statements only on the person's approval), and where the implementation and the rule still disagree |
| [Product 06 → Incidents and what changed](product/06-operations-and-privacy.md#incidents-and-what-changed) | Incidents, including the 2026-10-05 data loss, and the change made at the source for each |
| [D-02](evidence/05-discrepancies.md#d-02), [D-17](evidence/05-discrepancies.md#d-17) | Two open security and privacy findings, listed with their details withheld until fixed |
| [Product 06 → Tenancy and privacy](product/06-operations-and-privacy.md#tenancy-and-privacy) rows for Career Chat reads, the living résumé and the GitHub portfolio | What Career Chat never reads ([P-33](evidence/03-claim-index.md#p-33)); files that could hold secrets never fetched from GitHub ([P-34](evidence/03-claim-index.md#p-34)); repository text treated as untrusted ([P-35](evidence/03-claim-index.md#p-35)); GitHub reads outside the recorded boundary ([P-36](evidence/03-claim-index.md#p-36), [D-28](evidence/05-discrepancies.md#d-28)) |
| [Knowledge 03 → Every record the chat reads says whose it is](knowledge/03-provenance-and-support.md#every-record-the-chat-reads-says-whose-it-is) | The ten authority labels on what the chat reads, and why a reviewer's finding is never said as an employer's reason |

## Testing and verification

| Where | What it shows |
|---|---|
| [Case study 06 → Verification](case-studies/06-operating-the-human-agent-loop.md#verification) | Live deploys only from approved commits (since 2026-12-14 the commits Beta ran), deploys that back up and roll back, contract tests that pin the rules, and the last recorded full test run |
| [Product 06 → Release process](product/06-operations-and-privacy.md#release-process) and [Deploy](product/06-operations-and-privacy.md#deploy) | The release gate (full suite, Beta, the owner's use on Beta, Live), which rule code enforces and which only the agents follow, Live's own line from 2026-10-28 to 2026-12-14, and each deploy step, with the deploy script's stated limits |
| [M-142 — Test functions](evidence/04-metric-ledger.md#m-142) and [M-143 — Last recorded full-suite runs](evidence/04-metric-ledger.md#m-143) | The test surface at `e900315` (static count), and the last recorded full run on Live code with its five known failures ([D-57](evidence/05-discrepancies.md#d-57)). Counts are size, not quality |
| [M-79 — Test suite at release 2026.10.1](evidence/04-metric-ledger.md#m-79) | The full suite on `00eac95` before its deploy (dated) |
| [M-30 — Test suite](evidence/04-metric-ledger.md#m-30) | The same at release 2026.10.0: 209 test files and 3,167 test functions (static count); last recorded full run 3,135 passed, 0 failed, 141 skipped |
| [M-49 — Test suite at extraction](evidence/04-metric-ledger.md#m-49) | 117 contracts on the extracted application's first day vs 10,541 in the earlier build |
| [M-48 — Legacy release suite](evidence/04-metric-ledger.md#m-48) | The earlier build's last release suite: 9,453 passed, 27 failed, each failure classified (historical) |
| [Evidence 03 — Claim index](evidence/03-claim-index.md) | Each claim's "Evidence" and "How verified" columns: the code, tests, commits or records it rests on, and how it was checked |
| [Product 05 — Quality and measurement](product/05-quality-and-measurement.md) | What is measured and against what, the controlled experiments that changed the design, and [what is not measured](product/05-quality-and-measurement.md#what-is-not-measured) |
| [Case study 03 → Verification](case-studies/03-evaluation-quality-latency-cost.md#verification-guarding-against-measuring-noise) | Guarding against measuring noise: an optimizer's acceptance reversed when evaluator variance exceeded the improvement |
| [Evidence 06 — Verification log](evidence/06-verification-log.md) | How this portfolio's evidence was gathered and checked, release by release: code and history, Live telemetry (none read for 2026.12.0), the career-evidence file, publication checks, independent reviews, publication decisions, and what was not done |
| [Evidence 06 → Independent review](evidence/06-verification-log.md#5-independent-review-before-release) | A separate agent's review before release, and the factual errors, overclaims and unsourced numbers it found, all corrected |
| [Evidence 06 → Publication checks](evidence/06-verification-log.md#2026120--publication-checks) and [`tools/check.sh`](tools/check.sh) | The checks a release runs: links and anchors, Mermaid rendering, sensitive content and private terms, the career-evidence import shape, empty files |

## Observability

| Where | What it shows |
|---|---|
| [Product 06 → Monitoring](product/06-operations-and-privacy.md#monitoring) | Spend and failures by day, stage, model and account; bullets written and wasted; alerts every 15 minutes, and what they do not read; request logs with request and account ids; `/healthz` |
| [Architecture 06 — Measurement and feedback](architecture/06-measurement-and-feedback.md) | Every call recorded in one ledger, the readers built on it, the model-check and calibration loops, the release loop, and the gaps the diagram makes visible |
| [Product 04 — Model routing, cost and latency](product/04-model-routing-cost-latency.md) | Which model does what and why, [measured costs from Live telemetry](product/04-model-routing-cost-latency.md#what-things-cost-live-telemetry), latency, cost controls and their limits, and known measurement gaps |
| [M-60](evidence/04-metric-ledger.md#m-60), [M-67](evidence/04-metric-ledger.md#m-67)–[M-71](evidence/04-metric-ledger.md#m-71) | Live telemetry read on 2026-10-31, when the default model was gpt-5-mini: résumé cost and time after the speed route, the models the stages then ran on, requirement division, the living résumé, Career Chat reads, the application chat |
| [M-115](evidence/04-metric-ledger.md#m-115), [M-133](evidence/04-metric-ledger.md#m-133) | The first Live résumé on Claude Sonnet 5.5 (one run), and the résumé runs that failed on Live from the provider's retirement of the default model until the schema fix; both from session records |
| [M-101](evidence/04-metric-ledger.md#m-101) | Bullets written and wasted, per résumé and added up ([P-13](evidence/03-claim-index.md#p-13)) |

## Integrations

| Where | What it shows |
|---|---|
| [Applications 06 → ChatGPT connector (MCP)](applications/06-sharing-and-integrations.md#chatgpt-connector-mcp) | OAuth 2.1 with PKCE; the person's choice on the consent page; eight read tools under row-level security and a ninth that only queues evidence for the person's approval ([A-56](evidence/03-claim-index.md#a-56), [K-36](evidence/03-claim-index.md#k-36)); a rate limit, and an audit that never keeps arguments or answers; its stale comments stated ([D-01](evidence/05-discrepancies.md#d-01)) |
| [Applications 06 → The living résumé](applications/06-sharing-and-integrations.md#the-living-résumé) ([A-55](evidence/03-claim-index.md#a-55)) | A public link, made on one Sharing screen ([A-153](evidence/03-claim-index.md#a-153)), draft until activated, that answers only from what the owner chose to share; a posting answered as a résumé laid out by code ([A-112](evidence/03-claim-index.md#a-112)); situational questions as labeled interpretations ([A-114](evidence/03-claim-index.md#a-114)) |
| [Applications 06 → The work behind an answer: a GitHub portfolio](applications/06-sharing-and-integrations.md#the-work-behind-an-answer-a-github-portfolio) ([A-120](evidence/03-claim-index.md#a-120)) | Public repositories the owner approves, read without credentials, artifacts served only once made public and cited apart from the evidence ([A-121](evidence/03-claim-index.md#a-121), [K-34](evidence/03-claim-index.md#k-34)) |
| [Applications 04 → Discover Jobs](applications/04-discovery-to-application.md#1-discover-jobs) | ATS public APIs, employer pages, and, where switched on, job-board `site:` searches through Apify that send only titles and places ([A-30](evidence/03-claim-index.md#a-30), [A-142](evidence/03-claim-index.md#a-142)) |
| [Applications 04 → Apply kit and browser extension](applications/04-discovery-to-application.md#3-apply-kit-and-browser-extension) | Greenhouse questions read from the public endpoint, code deciding each question's source, and an extension that fills forms and never submits |
| [Product 03 → External services](product/03-system-architecture.md#external-services) | Each outside service, what it is used for, and its boundary |

<a id="new-since-2026100"></a>

## New since 2026.10.1

| Where | What it shows |
|---|---|
| [Knowledge 00 → What changed since Knowledge 3.1](knowledge/00-README.md#what-changed-since-knowledge-31) · [Product 00 → since Product 4.1](product/00-README.md#what-changed-since-product-41) · [Applications 00 → since Applications 5.0](applications/00-README.md#what-changed-since-applications-50) | Every change in this release, section by section, with its claims |
| [Knowledge 02 → Every way in](knowledge/02-admission-and-acceptance.md#every-way-in) and [One writer, four operations](knowledge/02-admission-and-acceptance.md#one-writer-four-operations) | Evidence from connected assistants, added only on the person's approval ([K-36](evidence/03-claim-index.md#k-36)); RESPELL, run once on my written approval ([K-37](evidence/03-claim-index.md#k-37)) |
| [Knowledge 01 → Stories](knowledge/01-evidence-model.md#stories-fragments-glued-within-one-role) and [What sits beside the record](knowledge/01-evidence-model.md#what-sits-beside-the-record-and-is-never-evidence) | One piece per piece of work and merge cards ([K-38](evidence/03-claim-index.md#k-38), [K-39](evidence/03-claim-index.md#k-39)); a piece's project, a record search's result and an assistant's queued statements, kept beside the record |
| [Knowledge 04 → Roles that ended more than ten years ago](knowledge/04-incomplete-information.md#roles-that-ended-more-than-ten-years-ago) | The ten-year rule and where it applies ([K-47](evidence/03-claim-index.md#k-47)) |
| [Applications 01 → What the person sees and controls](applications/01-job-analysis-and-assessment.md#4-what-the-person-sees-and-controls) | The Job Fit tab: what the role is looking for, the fit summary written by code, and Review with Navi ([A-124](evidence/03-claim-index.md#a-124)–[A-126](evidence/03-claim-index.md#a-126)) |
| [Applications 02 → What each reader needs](applications/02-gap-conversations.md#what-each-reader-needs) and [Navi's bullets](applications/02-gap-conversations.md#navis-bullets) | Each reader's own call and must-have checklist with its risk; one gap at a time; a bullet Navi drafts that *Use it* puts on the résumé ([A-127](evidence/03-claim-index.md#a-127)–[A-135](evidence/03-claim-index.md#a-135)) |
| [Applications 03 → Subheadings in long roles](applications/03-resume-planning-writing-review.md#subheadings-in-long-roles), [Readers on press](applications/03-resume-planning-writing-review.md#readers-on-press) and [The editor, the printed page and the checks](applications/03-resume-planning-writing-review.md#the-editor-the-printed-page-and-the-checks) | Subheadings in ten steps after the bullets are written and before the editor's one pass; the page fitted after the editor; three written checks; the readers on the person's press ([A-99](evidence/03-claim-index.md#a-99), [A-136](evidence/03-claim-index.md#a-136)–[A-139](evidence/03-claim-index.md#a-139)) |
| [Applications 04 → Discover Jobs](applications/04-discovery-to-application.md#1-discover-jobs) | One search page, the job-board site search, the quick-read shortlist, Seen before, Optimize my search, employer names read from the boards ([A-142](evidence/03-claim-index.md#a-142)–[A-147](evidence/03-claim-index.md#a-147)) |
| [Applications 04 → The opportunity](applications/04-discovery-to-application.md#2-the-opportunity-assess-close-gaps-write) and [Tracking](applications/04-discovery-to-application.md#4-tracking) | The priority list and the Apply tab ([A-140](evidence/03-claim-index.md#a-140), [A-148](evidence/03-claim-index.md#a-148)); Job Fit Performance ([A-150](evidence/03-claim-index.md#a-150)) |
| [Applications 05 → Interview reminders](applications/05-research-and-interview-prep.md#interview-reminders-with-what-to-prepare) and [Work the person tells](applications/05-research-and-interview-prep.md#4-work-the-person-tells-parsed-found-on-the-record-then-reuse-amend-or-add) | Reminder emails with what to prepare ([A-151](evidence/03-claim-index.md#a-151)); the coach's evidence tools: reuse, amend or add ([A-65](evidence/03-claim-index.md#a-65)) |
| [Applications 06 → A new person's first steps](applications/06-sharing-and-integrations.md#a-new-persons-first-steps) and [Making a link](applications/06-sharing-and-integrations.md#making-a-link) | Projects imported, the faster save, the looking-for questions, the first walk fixed ([A-154](evidence/03-claim-index.md#a-154)–[A-157](evidence/03-claim-index.md#a-157)); the Share your living résumé screen ([A-153](evidence/03-claim-index.md#a-153)) |
| [Applications 07 → What a reply carries](applications/07-navi-and-career-chat.md#what-a-reply-carries) | Citations, "What I need from you", cards, and *Search my record for this* ([A-160](evidence/03-claim-index.md#a-160), [K-42](evidence/03-claim-index.md#k-42)) |
| [Product 04 → The switch to Claude Sonnet 5.5](product/04-model-routing-cost-latency.md#the-switch-from-gpt-5-mini-to-claude-sonnet-55-2026-12-11) | The provider retirement, the host setting, the schema fix at the source, and what the switch skipped ([P-40](evidence/03-claim-index.md#p-40)–[P-42](evidence/03-claim-index.md#p-42)) |
| [Product 02 — Principles](product/02-principles.md) | Which of my rules code holds and which only the agents' instructions hold ([P-38](evidence/03-claim-index.md#p-38)) |
| [Product 06 → Background work](product/06-operations-and-privacy.md#background-work) and [Incidents](product/06-operations-and-privacy.md#incidents-and-what-changed) | One queue of model work for everybody ([P-43](evidence/03-claim-index.md#p-43)); the runner stall and the Jev credits running out, and what changed |
| [Product 05 → Measurements since Product 4.1](product/05-quality-and-measurement.md#measurements-since-product-41) | The experiments, replays and measured runs behind this release's new numbers |
| [Decision log → Working rules set earlier](product/07-decision-log.md#working-rules-set-earlier-logged-in-this-release) | Four working rules I set before 2026-10-31, logged in this release ([DEC-144](product/07-decision-log.md#dec-144)–[DEC-147](product/07-decision-log.md#dec-147)) |

## Case studies

Each case study covers the problem, my ownership, constraints, alternatives, the decision,
implementation, verification, results and limitations, and what changed after learning from use
([index](case-studies/00-README.md)).

| Case study | Best for |
|---|---|
| [01 — Building a governed career evidence system](case-studies/01-governed-career-evidence.md) | Product judgment on trust; data architecture |
| [02 — Preventing unsupported claims in tailored résumés](case-studies/02-preventing-unsupported-claims.md) | AI product design; technical depth |
| [03 — Making evaluation trustworthy, fast and cheap](case-studies/03-evaluation-quality-latency-cost.md) | Quality, cost and latency trade-offs |
| [04 — Connecting job discovery to application execution](case-studies/04-connecting-discovery-to-application.md) | End-to-end workflow; automation boundaries |
| [05 — Designing gap conversations that produce useful evidence](case-studies/05-gap-conversations-that-produce-evidence.md) | Conversational UX with integrity constraints |
| [06 — Operating a product with an implementation agent](case-studies/06-operating-the-human-agent-loop.md) | TPM / delivery; working with AI coding agents |

## Claims, metrics and discrepancies

| Where | What it shows |
|---|---|
| [Evidence 03 — Claim index](evidence/03-claim-index.md) | 247 claims (229 about the current system, 18 historical) with status, evidence and how each was verified; each has an anchor by ID, for example [`#k-01`](evidence/03-claim-index.md#k-01) |
| [Evidence 04 — Metric ledger](evidence/04-metric-ledger.md) | 144 entries: every published number with its definition, sample, period, source, kind, system state and limits; an [index](evidence/04-metric-ledger.md#index) and an anchor per entry, for example [`#m-01`](evidence/04-metric-ledger.md#m-01) |
| [Evidence 05 — Discrepancies](evidence/05-discrepancies.md) | 78 entries where documents, comments or rules disagree with the code, each with its status at Live `e900315`, for example [`#d-01`](evidence/05-discrepancies.md#d-01) |
| [Evidence 01 — Baseline](evidence/01-baseline.md) | The earlier retrospective, which commit it describes, how this portfolio uses it, and its limitations |
| [Evidence 02 — Source inventory](evidence/02-source-inventory.md) | Every source, how it was accessed, what rests on it, and what was deliberately not used |
| [Evidence 00 — How to read a citation](evidence/00-README.md) | ID prefixes (`K-`, `P-`, `A-`, `H-` claims; `M-` metrics; `D-` discrepancies) and what file paths and hashes refer to |

## Releases

| Where | What it shows |
|---|---|
| [CHANGELOG](CHANGELOG.md) | Each portfolio release: what it pins, what was added, and what was verified for it |
| [COMPATIBILITY → Versions](COMPATIBILITY.md#versions) | Calendar-versioned portfolio releases, the section versions and application commit each pins, and the version rules |
| [COMPATIBILITY → Status vocabulary](COMPATIBILITY.md#status-vocabulary) | What *Verified*, *Limited*, *Experimental*, *Planned* and *Superseded* mean, and the minimum evidence for each |
| [ROADMAP](ROADMAP.md) | Future work, kept apart from the description of the current system |

## Examples

| Where | What it shows |
|---|---|
| [Examples index](assets/examples/README.md) | Every example is verbatim system text with no personal data, aggregate telemetry, or synthetic; and why there are no screenshots |
| [resume-flow-prompts.md](assets/examples/resume-flow-prompts.md) | Verbatim governed policy text: the selector answers with numbers only, the writer's template has no slot for requirements, bullets carry their story number |
| [model-assignment-excerpt.md](assets/examples/model-assignment-excerpt.md) | Model routing as a versioned document, each choice with its evidence and sample size, and which recommendations went stale when the default model changed on 2026-12-11 |
| [resume-run-phases.json](assets/examples/resume-run-phases.json) | Per-phase cost, time and calls of a résumé run (aggregate Live telemetry, 32 runs, one account, 2026-10-21 → 10-24, when the default model was gpt-5-mini) |
| [synthetic-evidence-walkthrough.md](assets/examples/synthetic-evidence-walkthrough.md) | One requirement from evidence entry to an attributed bullet, with an invented person and posting, and what would or would not be caught |
| [career-evidence/](career-evidence/README.md) | The portfolio's learnings as an importable career-evidence file: 39 statements under one role, each derived from claims and metrics here |

## Authorship

I'm the product owner, and I wrote none of the code. I identified the problems, defined behavior
and constraints, challenged designs, tested the product on a real job search, chose experiments,
accepted or reverted changes, and ran the release gate. Claude Code agents proposed designs,
implemented changes, wrote the code and tests, and ran investigations and measurements. In the
decision log, decisions marked "owner" are mine and the rest were proposed by the implementing
agent and accepted by me ([see above](#decisions)). The commit history is consistent with this
split but can't prove who typed what
([Product 01 → My role](product/01-problem-users-and-role.md#my-role),
[M-140](evidence/04-metric-ledger.md#m-140); earlier, [M-31](evidence/04-metric-ledger.md#m-31)). The investigations behind this portfolio were run by
Claude Code agents at my direction ([Evidence 06](evidence/06-verification-log.md)).
