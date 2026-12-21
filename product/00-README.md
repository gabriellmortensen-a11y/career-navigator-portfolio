# Product — how the system thinks and operates

**Section version: Product 5.0** (2026-12-21) · supersedes Product 4.1 (2026-10-31), Product 4.0
(2026-10-25) and the Product layer v3.0 (2026-07-08) · describes Live `e900315` (2026-12-21) · see
[COMPATIBILITY](../COMPATIBILITY.md)

The Product section answers: **why does Career Navigator exist, how should it decide, and how is it
run?** It owns the principles every other section must obey, the system architecture, model routing,
measurement and operations.

| # | Document | Answers |
|---|---|---|
| 01 | [Problem, users and my role](01-problem-users-and-role.md) | What problem, for whom, and who did what |
| 02 | [Principles](02-principles.md) | The rules the system follows, the failures they came from, and their named exceptions |
| 03 | [System architecture](03-system-architecture.md) | Components, boundaries, the four kinds of work, external services |
| 04 | [Model routing, cost and latency](04-model-routing-cost-latency.md) | Which model does what and why; what it costs; how long it takes |
| 05 | [Quality and measurement](05-quality-and-measurement.md) | What is measured, against what, and what is not measured |
| 06 | [Operations and privacy](06-operations-and-privacy.md) | Release process, deploy, background work, tenancy, privacy findings |
| 07 | [Decision log](07-decision-log.md) | Dated decisions, their triggers and what they replaced |

## What changed since Product 4.1

Product 5.0 is a major version. The default model moved from OpenAI to Claude, model work runs
through one queue for everybody, and Beta and Live are one line again. No principle was added or
removed; several have new named exceptions or known defects, and Product 02 now says which rules
code enforces and which only the agents' instructions hold ([Product 02](02-principles.md)).

| Area | 4.1 (2026-10-31) said | 5.0 (2026-12-21) records |
|---|---|---|
| Beta and Live | Live is its own line, rebuilt from Beta's commits by cherry-pick | Since 2026-12-14 Beta and Live run the same commits from one branch line, Beta first; the Beta-only labs are on neither. Only settings and data still differ ([P-39](../evidence/03-claim-index.md#p-39); [P-37](../evidence/03-claim-index.md#p-37) superseded; [DEC-121](07-decision-log.md#dec-121)) |
| Default model | gpt-5-mini, for every task without an assignment (the résumé stages included) | Claude Sonnet 5.5, a host setting changed on 2026-12-11, the day OpenAI retired gpt-5-mini. Claude Haiku 5.5 keeps 17 assigned tasks. The code's built-in default and the starred recommendations still name gpt-5-mini ([P-40](../evidence/03-claim-index.md#p-40), [P-41](../evidence/03-claim-index.md#p-41), [D-49](../evidence/05-discrepancies.md#d-49), [DEC-112](07-decision-log.md#dec-112)) |
| Structured answers | Sent the same way to every provider | Claude is sent the limits it refuses in words, and code holds each answer to the full schema ([P-42](../evidence/03-claim-index.md#p-42)) |
| Background work | At most two model jobs per person | Two model jobs at a time for everybody together, at most two for one person, with turns; work that calls no model never waits ([P-43](../evidence/03-claim-index.md#p-43), [DEC-107](07-decision-log.md#dec-107)). An "unlimited account" path is in the code, switched off ([P-44](../evidence/03-claim-index.md#p-44)) |
| Assessment | One stated model step (a line that lists several asks), at Chart My Course | Two, both chosen by me; the second reads what the job is about from the posting alone and, in the same call, orders its qualifications. The press is now Assess my fit on the Job Fit tab ([A-05](../evidence/03-claim-index.md#a-05), [A-124](../evidence/03-claim-index.md#a-124), [P-06](../evidence/03-claim-index.md#p-06)) |
| Cost records | Every call recorded; a failed call at $0 | A paid answer the app could not use is recorded with what it cost. Apify-backed searches record an estimate ([P-03](../evidence/03-claim-index.md#p-03), [D-56](../evidence/05-discrepancies.md#d-56)) |
| Measurement | Spend, failures, flow charts, Assessment vs review | Also the bullets each résumé's writer wrote and what became of them ([P-13](../evidence/03-claim-index.md#p-13), [DEC-115](07-decision-log.md#dec-115)) |
| Components | 66 capabilities in 9 flows | 72 capabilities in 10 flows ([P-06](../evidence/03-claim-index.md#p-06), [M-138](../evidence/04-metric-ledger.md#m-138)) |
| Operations | Deploy with backup, drain and rollback | Also a backup retention rule; the runner gives a slot back when a claim fails; a refused press is a failed run of its own and says why ([P-45](../evidence/03-claim-index.md#p-45), [A-128](../evidence/03-claim-index.md#a-128)). Open: no alert reads queued work, a refused Jev reading counts as no answer, and there is no failover model ([D-55](../evidence/05-discrepancies.md#d-55), [D-54](../evidence/05-discrepancies.md#d-54), [D-53](../evidence/05-discrepancies.md#d-53)) |
| Process rules | The project rules in `CLAUDE.md` | Where each working rule lives and what enforces it: three in `CLAUDE.md`, the rest in the agents' memory notes ([P-38](../evidence/03-claim-index.md#p-38)); four rules I set before 2026-10-31 are logged in this release ([DEC-144](07-decision-log.md#dec-144)–[DEC-147](07-decision-log.md#dec-147)) |
| Cost and time | Speed-route figures on Live | Every cost and time figure from before 2026-12-11 belongs to the gpt-5-mini system; the one measured Live résumé on Claude Sonnet 5.5 is a separate state, not a trend ([M-60](../evidence/04-metric-ledger.md#m-60), [M-115](../evidence/04-metric-ledger.md#m-115)) |

## What changed since Product 4.0

Product 4.1 added content and corrected statements that had become false. No principle was added
or removed; two had new named exceptions. Its Beta and Live row was replaced in Product 5.0.

| Area | 4.0 (2026-10-25) said | 4.1 (2026-10-31) records |
|---|---|---|
| Beta and Live | Both run the same code; only the labs differ | Since 2026-10-28 Live is its own line, rebuilt from Beta's commits by cherry-pick, with its own migration copies and without three Beta-only evidence features ([P-37](../evidence/03-claim-index.md#p-37), [DEC-50](07-decision-log.md#dec-50)) |
| Assessment | No language model in Chart My Course | One stated exception, chosen by me: one small call reads a requirement line that lists several asks ([A-05](../evidence/03-claim-index.md#a-05), [DEC-47](07-decision-log.md#dec-47)) |
| Jev | Ranks, selects and decides states in assessment, discovery, interview evidence and de-duplication | Also reads what a coaching message means, picks the claims an interview or application answer may use, checks each draft line, routes Career Chat's reads and suggests portfolio links ([Product 02 §4](02-principles.md#4-jev-selects-models-reason-and-write)) |
| Writing passes | A draft and a tighten call per section | Bullets are drafted as finished lines; only a bullet past two printed lines gets a second call. Summaries are written once from a positioning brief, and a missing one can be written on a person's press after review ([Product 02 §5](02-principles.md#5-one-writer-pass-one-editor-pass-no-loops)) |
| Components | 45 capabilities in 6 flows | 66 capabilities in 9 flows; new: the interview coach, the application chat, Career Chat's read layer, Growth plans, the GitHub portfolio ([Product 03](03-system-architecture.md)) |
| Outside services | OpenAI, Anthropic, Jev, Tavily, Apify, ATS public APIs | Also GitHub's public API, read without credentials and outside the recorded call boundary ([P-36](../evidence/03-claim-index.md#p-36)) |
| Cost and time | A résumé ≈ $0.11 in model calls; median 207 s | A new, separate state after the 2026-10-29 speed route, side by side with the old one, not a trend ([M-60](../evidence/04-metric-ledger.md#m-60)) |

## What changed since Product 3.0

Product layer 3.0 (2026-07-08) was a vision and operating model written **before** any of the
software existed. It had 18 documents covering vision, principles, philosophy, engines, CareerOS,
workflows, AI reasoning, a PRFAQ, roadmap, ADRs, an incubation library, a decision log, a research
backlog and a glossary.

| 3.0 said | 4.0 records |
|---|---|
| "Most AI career products optimize generation. Career Navigator optimizes discovery." | Still the thesis. Discovery is now concrete: assessing fit (Chart My Course, pressed as Assess my fit since 2026-12-08), gap conversations and the interview coach ([Applications](../applications/00-README.md)). (4.0 also named *Tune my evidence*, retired on 2026-10-30: [A-107](../evidence/03-claim-index.md#a-107).) |
| Five engines: Discovery, Knowledge, Learning, Reasoning, Navigation | Discovery, Knowledge and Reasoning exist as implemented capabilities. A **Learning engine** and the **Persona system** were never built ([D-24](../evidence/05-discrepancies.md#d-24)) |
| Verified evidence before any reasoning | Enforced by a single writer and the database ([Knowledge 02](../knowledge/02-admission-and-acceptance.md)) |
| Principles as aspirations | Principles as rules, each with the failure that created it and its named exceptions ([Product 02](02-principles.md)) |
| No operations, cost or measurement model | Governed model calls, a cost ledger, a release process, measured calibration and named measurement gaps (04–06) |
