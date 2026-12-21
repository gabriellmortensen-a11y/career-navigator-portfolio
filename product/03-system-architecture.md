# Product 03 — System architecture

*Product 5.0 · describes Live `e900315` (2026-12-21) · diagrams in [architecture/](../architecture/00-README.md)*

## Shape of the system

Career Navigator is one Python web application (FastAPI with server-rendered pages) backed by one
PostgreSQL database per environment. A separate background runner process handles the slow work. It
runs on a single small Linux host that serves **Beta** and **Live** as two services, each with its
own database ([P-11](../evidence/03-claim-index.md#p-11)).

**Beta and Live share one line of code again.** From 2026-10-28 to 2026-12-14 they did not: I kept the
evidence timeline, career themes and major outcomes off Live ([DEC-50](07-decision-log.md#dec-50)), so Live was deployed
from its own branch, rebuilt from Beta's commits by cherry-pick, with its own copies of migrations
([P-37](../evidence/03-claim-index.md#p-37), superseded). On 2026-12-14 I said "I dont use beta labs at all" and agreed to put
Beta on Live's code ([DEC-121](07-decision-log.md#dec-121)). Since then each change is deployed to Beta and then, on my word,
the same commit to Live, from one branch line; the Beta-only labs are on neither. What still differs
is settings and data: sample personas and preview pages are switched on for Beta only, interview
reminder emails for Live only, and Beta's data is a clone of my Live account
([P-39](../evidence/03-claim-index.md#p-39), [P-11](../evidence/03-claim-index.md#p-11)).

```text
browser ──► web process (enqueue only) ──► background_operation rows ──► runner process (niced)
   │              │                                                         │
   │              └── PostgreSQL (row-level security, one DB per env) ◄─────┘
   │                                                                       │
Chrome extension (fills forms, never submits)          external services: Anthropic (Claude),
Navi rail (the chat beside every page)                 OpenAI (embeddings), Jev, Tavily, Apify,
ChatGPT over MCP (reads; queues evidence)              ATS public APIs, GitHub public API
```

The component diagram with every boundary is [Architecture 01](../architecture/01-components.md).

## Components and what each owns

| Component | Owns | Never does |
|---|---|---|
| **Career record** (`app/evidence`, `app/authority`) | Roles, sources, claims, stories; the Change Document writer | Accept a write that is not a Change Document; let two roles share a row |
| **Job intake and analysis** (`app/pipeline`) | Reading postings, requirement sifting and rewording, fingerprints, story retrieval and Jev reading, the assessment (pressed as Assess my fit); dividing a line that lists several asks; applying a gap's saved story to its job at Save ([A-81](../evidence/03-claim-index.md#a-81)); a refused press recorded as a failed run of its own ([A-128](../evidence/03-claim-index.md#a-128)) | Call a language model, except two stated steps: one call per line that looks like several asks, and one reading of the posting alone for what the job is about ([A-05](../evidence/03-claim-index.md#a-05), [A-124](../evidence/03-claim-index.md#a-124)) |
| **Gap conversations and Growth** (`app/evidence/chat`, `discovery`, `job_gaps`, `themes`, `growth_areas`, `growth_plans`, `growth_chat`) | Asking about gaps, deciding stops in code, proposing one consolidated addition; Growth action plans and Navi on Growth ([A-109](../evidence/03-claim-index.md#a-109), [A-110](../evidence/03-claim-index.md#a-110)) | Save without a person's press and a role the person confirmed |
| **Career Chat reads** (`app/reads`, since 2026-10-28) | 14 read-only operations Jev routes and code runs, with counts and whose each record is ([A-102](../evidence/03-claim-index.md#a-102)) | Write anything; read what is listed as never read ([P-33](../evidence/03-claim-index.md#p-33)) |
| **Résumé** (`app/resume`) | Selection and related evidence, the recruiter-selects bullet flow, professional and role summaries from a positioning brief (`main_summary`), subheadings for long roles, the editor, page fit, the readers on the person's press, Fix, writing a missing summary, person edits, citations re-read for changed lines (`line_citations`), one draft service for every caller (`drafts`, [A-161](../evidence/03-claim-index.md#a-161)), counts of bullets written and wasted (`bullet_use`) | Show the bullet writer the requirements, or the summary writers the posting; loop writer ↔ reviewer |
| **Discovery and apply** (`app/discovery`, `app/apply`, `extension/`) | Searching sources, `site:` searches through Apify and a shortlist read the quick way ([A-142](../evidence/03-claim-index.md#a-142)), Optimize my search ([A-146](../evidence/03-claim-index.md#a-146)), screening, queues, kits, questions the person adds by hand, the application chat (`app/apply/assist.py`, [A-73](../evidence/03-claim-index.md#a-73)), browser fill | Submit an application; use a credential or work around a refusal |
| **Journey** (`app/journey`) | Statuses, activity, company research, the interview coach (`coach`, `answer`, `heard`, `role_model`, `rounds`, `coach_work`), interview reminders (`reminders`, Live only, [A-151](../evidence/03-claim-index.md#a-151)), the Upcoming card (`upcoming`), the opportunities list grouped by priority (`priority`, [A-148](../evidence/03-claim-index.md#a-148)), the Job Fit and Apply tabs (`workspace`, [A-126](../evidence/03-claim-index.md#a-126)), Job Fit Performance (`fit`, [A-150](../evidence/03-claim-index.md#a-150)), Change Course, work fit | Treat an earlier conclusion as evidence |
| **Sharing and integrations** (`app/sharing`, `app/career_conversation.py`, `app/portfolio.py`, `app/mcp_beta`) | The living résumé (public links whose roles the owner chooses on the Sharing screen, [A-153](../evidence/03-claim-index.md#a-153)); the GitHub portfolio behind it ([A-120](../evidence/03-claim-index.md#a-120)); the ChatGPT connector: eight read tools and one that queues evidence statements for the person's approval ([A-56](../evidence/03-claim-index.md#a-56), [K-36](../evidence/03-claim-index.md#k-36)) | Write to the record without the person's approval; read outside the owner's chosen scope; treat a portfolio artifact as evidence ([K-34](../evidence/03-claim-index.md#k-34)) |
| **Governance** (`app/governance`, `app/documents`) | The only path to any model, Jev, embedding, search or scrape call; governed policy documents; model assignments; cost. Plain public reads (ATS boards, GitHub) go around it: ATS reads are recorded, GitHub reads are not ([P-36](../evidence/03-claim-index.md#p-36), [D-28](../evidence/05-discrepancies.md#d-28)) | Call an unpriced model, fall back silently, or run an undeclared stage ([P-01](../evidence/03-claim-index.md#p-01)) |
| **Operations** (`app/operations`, `scripts/deploy.sh`) | Durable background work in 39 kinds ([M-138](../evidence/04-metric-ledger.md#m-138)); the runner, which runs model work two at a time for everybody, with turns ([P-43](../evidence/03-claim-index.md#p-43)); deploy with backup, drain and rollback | Lose accepted work on restart ([P-09](../evidence/03-claim-index.md#p-09)) |
| **Navi rail** (`app/static/rail.js`, `_base.html`) | The chat beside or over every page, opened by a tab for that page's own chat ([A-105](../evidence/03-claim-index.md#a-105), [A-106](../evidence/03-claim-index.md#a-106)) | Send anything just by opening |
| **Observability** (`app/observability`, `app/capabilities`) | Spend, failures, flow charts, assessment-vs-review, bullets written and wasted | Show career text ([P-13](../evidence/03-claim-index.md#p-13)) |

## Four kinds of work, kept distinct

Every step is one of these four kinds. The diagrams mark which kind each step is.

1. **Deterministic code**: parsing, rules, thresholds, fingerprints, gates, page fit.
2. **Jev questions**: a probability model asked fixed, typed questions ("does this sentence
   establish this requirement?"). Used to rank, select, filter and decide states. About $0.042 per
   million input tokens.
3. **Language-model calls**: writing and reasoning. These are the selector and writer of the résumé
   flow, the summary planner and writers, the résumé subheadings, the career journey, the chat and
   the interview coach (with its work parse), the role reading and the job summary, the application
   question reader and writer, Growth plans and Navi on Growth, the living résumé, the research
   brief, the interview reminders' preparation, Optimize my search, the readers and the editor. Each
   runs under a governed, versioned policy document. Some of them decide rather than write: the
   reading of a line that lists several asks, an application question's kind, the subheadings'
   groupings and merges, and each reader's must-have list ([D-10](../evidence/05-discrepancies.md#d-10)).
4. **Human decisions**: approving evidence, picking a role, pressing Write, accepting a kit answer,
   submitting the application.

The capability registry declares 72 capabilities in 10 flows, against 67 in 9 at the last release's
commit ([M-138](../evidence/04-metric-ledger.md#m-138)). New since then: the job summary, the résumé subheadings and Optimize my
search (language model), the job-board site search and the discovery shortlist (outside service),
and the shortlist's own flow. Each capability declares its owner function, the stages it records and
its gate.
Tests check every declaration against the code ([P-06](../evidence/03-claim-index.md#p-06)). Some declarations still describe
the code before it changed ([D-25](../evidence/05-discrepancies.md#d-25), [D-32](../evidence/05-discrepancies.md#d-32)).

| Kind | Capabilities ([M-138](../evidence/04-metric-ledger.md#m-138)) |
|---|---:|
| Code rules | 23 |
| Language model | 21 |
| Jev | 20 |
| Embeddings | 4 |
| Outside service | 4 |

## Two authority boundaries, enforced by the database

1. **A job owns its demand universe.** The chain is job → requirements → fingerprint → index →
   candidates. An index is bound to the requirement set it was built from, and a mismatch fails
   closed. There is no ambient "current" index. This rule came from a defect in the earlier build:
   retrieval accepted a job id and ignored it, so six jobs returned one identical set of 1,775
   relationships ([P-30](../evidence/03-claim-index.md#p-30)).
2. **A role owns what may compose.** Composite foreign keys enforce it
   ([K-01](../evidence/03-claim-index.md#k-01)).

Every non-shared table is protected by forced **row-level security** keyed to the account. The
runtime database role owns nothing ([P-12](../evidence/03-claim-index.md#p-12)).

## External services

| Service | Used for | Boundary |
|---|---|---|
| Anthropic (Claude Sonnet 5.5, the default) | Every task without an assigned model, by a host setting since 2026-12-11: the résumé selector, writer, summaries, readers and editor, concept indexing, relationship review, the career journey, the coach's work parse, the reminders' preparation, Optimize my search ([P-40](../evidence/03-claim-index.md#p-40)) | Governed stage + priced model + recorded call; prompt caching on; limits Claude refuses in a schema are sent in words and held by code ([P-42](../evidence/03-claim-index.md#p-42)) |
| Anthropic (Claude Haiku 5.5, assigned) | 17 tasks: the evidence chat (and the coach and the living résumé through it), interview stages, expectation checks, company research, research answers, claim extraction, requirement division, the application question and chat, Growth plans and Navi on Growth, role reading, the job summary, résumé subheadings ([P-41](../evidence/03-claim-index.md#p-41)) | Same. Live's assignments document was set by hand for the newer tasks ([D-27](../evidence/05-discrepancies.md#d-27)); which stage ran on which model up to 2026-10-31: [M-68](../evidence/04-metric-ledger.md#m-68) |
| OpenAI | All embeddings. Until 2026-12-11 also gpt-5-mini, the default; the dormant evaluator's configured model, gpt-5, was retired the same day ([D-50](../evidence/05-discrepancies.md#d-50)) | Same |
| Jev (TypeSafe) | Rankings, selections and state probabilities, with the exceptions named in [D-10](../evidence/05-discrepancies.md#d-10) | Fixed questions in code, cached by context hash; prepaid credits, one credential for Beta and Live; a refused reading is read as no answer ([D-54](../evidence/05-discrepancies.md#d-54)) |
| Tavily | Company research sources; part of job discovery | ≤4 searches per research run; per-month cap for discovery |
| Apify | Job discovery from hosted career-site data (admin account only), and, where switched on (Live), job-board `site:` searches that send only job titles and places ([A-142](../evidence/03-claim-index.md#a-142)) | Own monthly caps; each search one recorded row, its cost an estimate from the pages returned ([D-56](../evidence/05-discrepancies.md#d-56)) |
| ATS public APIs, employer pages | Job discovery and application questions | No credentials; robots.txt honored for non-ATS pages |
| GitHub public API | The portfolio: public repositories the owner approves | No credentials; files that could hold secrets never fetched ([P-34](../evidence/03-claim-index.md#p-34)); repository text untrusted ([P-35](../evidence/03-claim-index.md#p-35)); reads not recorded ([P-36](../evidence/03-claim-index.md#p-36)) |

## Where the architecture came from

None of this was designed up front. The capability architecture of the earlier build was
reconstructed from its code about 100 commits in. The current application was **extracted** on
2026-10-03 under a governing rule: "Migrate only capabilities and data whose authority and purpose
are understood. Do not copy the application and then try to remove the slop."
- 5 capabilities were re-implemented.
- 6 data sets were imported as data only.
- 5 were kept as reference only.
- 7 were rejected.

A clean-room test boots the application with the old system's imports made to fail
([P-30](../evidence/03-claim-index.md#p-30); [Evolution](../EVOLUTION.md)).
