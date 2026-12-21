# Changelog

This file records portfolio releases. Portfolio versions use calendar versioning and are
independent of the section versions and of the application's commits
([COMPATIBILITY](COMPATIBILITY.md#versions)).

## 2026.12.0 — 2026-12-21

Describes Live seven weeks later. In that time the application gained an opportunity workspace with
a Job Fit tab and an Apply tab, a review of gaps with Navi built on what each reader needs, Discover
on one search page, interview reminders, evidence from connected assistants added only on the
person's approval, and a faster import. On 2026-12-11 OpenAI retired the default model, and every
task without an assigned model moved to Claude Sonnet 5.5. Since 2026-12-14 Beta and Live share one
branch line again, Beta first. This release describes all of it, re-checks every earlier claim and
discrepancy, and corrects what was wrong.

**Pins:** Knowledge 4.0 · Product 5.0 · Applications 6.0 · describes Live `e900315` (2026-12-21),
which is `3bb67d8` (2026-12-18) plus `94bd7bd`, `0277f13` and `e900315` (Discover reads employer
names from the boards; the pasted-posting reader stops taking the far side of a dash, or a name
after "with" followed by a comma, as the employer; a page that opened but could not be read is
marked Not verified) · Beta and Live have shared one branch line since 2026-12-14 (Beta first) · baseline unchanged (the 2026-09-30 case-study source package,
earlier build `38f4bbf`).

### Added
- **The opportunity workspace.** Opportunities grouped by application priority, each with its fit
  beside the title, and an opportunity as two tabs, Job Fit and Apply; Job Fit Performance; interview
  reminders ([Applications 01](applications/01-job-analysis-and-assessment.md#4-what-the-person-sees-and-controls),
  [Applications 04](applications/04-discovery-to-application.md#2-the-opportunity-assess-close-gaps-write),
  [Applications 05](applications/05-research-and-interview-prep.md#interview-reminders-with-what-to-prepare)).
- **What the role is looking for.** One reading of the posting alone states what the job is about
  and orders its qualifications ([A-124](evidence/03-claim-index.md#a-124),
  [A-125](evidence/03-claim-index.md#a-125), [M-92](evidence/04-metric-ledger.md#m-92)).
- **Reviewing gaps with Navi:** what each reader needs, the readers' must-have checklist with its
  risk, Navi's bullets, and one gap at a time
  ([Applications 02](applications/02-gap-conversations.md#what-each-reader-needs),
  [Navi's bullets](applications/02-gap-conversations.md#navis-bullets)).
- **Discover on one search page:** the job-board site search, the quick-read shortlist, Seen before,
  Optimize my search, and employer names read from the boards
  ([Applications 04](applications/04-discovery-to-application.md#1-discover-jobs)).
- **Evidence from connected assistants,** added only on the person's approval, and **RESPELL**, the
  fourth write operation, run once
  ([Knowledge 02](knowledge/02-admission-and-acceptance.md#every-way-in),
  [One writer, four operations](knowledge/02-admission-and-acceptance.md#one-writer-four-operations)).
- **Résumés:** subheadings on every run (after the bullets are written, before the editor's one
  pass), the printed-page fit after the editor, three written checks,
  readers on the person's press, and related evidence for requirements with no chosen story
  ([Applications 03](applications/03-resume-planning-writing-review.md#subheadings-in-long-roles),
  [K-44](evidence/03-claim-index.md#k-44)).
- **A new person's first steps:** projects imported, a faster save, the fit started when the save
  finishes, Navi's four looking-for questions, and the Share your living résumé screen
  ([Applications 06](applications/06-sharing-and-integrations.md#a-new-persons-first-steps),
  [Making a link](applications/06-sharing-and-integrations.md#making-a-link)).
- **The model switch,** how it was done and what it skipped
  ([Product 04](product/04-model-routing-cost-latency.md#the-switch-from-gpt-5-mini-to-claude-sonnet-55-2026-12-11)).
- **Where each working rule lives,** in code or only in the agents' instructions
  ([Product 02](product/02-principles.md), [P-38](evidence/03-claim-index.md#p-38)).
- **Evidence:** claims K-35–K-47, P-38–P-45 and A-124–A-161 (59); metrics M-83–M-144 (62);
  discrepancies D-40–D-78 (39); decisions DEC-76–DEC-147 (72). DEC-144–DEC-147 are four working
  rules I set before 2026-10-31, logged in this release
  ([decision log](product/07-decision-log.md#working-rules-set-earlier-logged-in-this-release)).

### Changed
- **Knowledge 3.1 → 4.0:** connected assistants can submit evidence that only the person's approval
  adds ([K-36](evidence/03-claim-index.md#k-36)); a fourth write operation, RESPELL, ran once
  ([K-37](evidence/03-claim-index.md#k-37)); new rules for reading the record: a piece's project is
  kept beside it ([K-35](evidence/03-claim-index.md#k-35)), and a role that ended more than ten years
  ago never counts toward a requirement ([K-47](evidence/03-claim-index.md#k-47))
  ([what changed](knowledge/00-README.md#what-changed-since-knowledge-31)).
- **Product 4.1 → 5.0:** the default model moved from OpenAI to Claude Sonnet 5.5
  ([P-40](evidence/03-claim-index.md#p-40)); model work runs through one queue for everybody
  ([P-43](evidence/03-claim-index.md#p-43)); Beta and Live are one line again, and the Beta-only labs
  were removed ([P-39](evidence/03-claim-index.md#p-39))
  ([what changed](product/00-README.md#what-changed-since-product-41)).
- **Applications 5.0 → 6.0:** capabilities added and removed. The opportunity workspace and priority
  list replace the pane's labels and views; Discover's one search page, site search, shortlist and
  Optimize; interview reminders; the Sharing screen replaces *Make a link*
  ([what changed](applications/00-README.md#what-changed-since-applications-50)).
- **Status changes:** subheadings Experimental → Verified ([A-99](evidence/03-claim-index.md#a-99));
  the ChatGPT connector Limited → Verified ([A-56](evidence/03-claim-index.md#a-56)); rejection-stage
  tracking Planned → Limited ([A-42](evidence/03-claim-index.md#a-42)).
- **Dated figures are labeled with their system state.** Every cost and time figure from before
  2026-12-11 belongs to the gpt-5-mini system, and the readers' calibration was made on gpt-5-mini
  ([D-51](evidence/05-discrepancies.md#d-51)). They are kept, dated, and never set beside the Claude
  figures as a trend.
- **The discrepancies D-01–D-39** were each re-checked at `e900315`: 26 unchanged, 10 changed, 1 now
  only a record lag; 27 entries updated. [D-10](evidence/05-discrepancies.md#d-10) now names nine
  places where a language model still selects or decides.

### Removed / superseded
- The opportunities pane's labels and views, replaced by the priority list
  ([A-79](evidence/03-claim-index.md#a-79), [A-80](evidence/03-claim-index.md#a-80) →
  [A-148](evidence/03-claim-index.md#a-148)).
- Live as its own cherry-picked line (2026-10-28 → 12-14) ([P-37](evidence/03-claim-index.md#p-37) →
  [P-39](evidence/03-claim-index.md#p-39)).
- The Beta-only labs (writing measurements, career themes, major outcomes, the evidence timeline) and
  Navi over MCP: removed from Beta on 2026-12-14 and kept on branches only, on no running system
  ([A-98](evidence/03-claim-index.md#a-98), [A-100](evidence/03-claim-index.md#a-100),
  [A-158](evidence/03-claim-index.md#a-158)).
- *Make a link* and the per-job sharing switches; older links keep answering until revoked
  ([D-78](evidence/05-discrepancies.md#d-78)).

### Corrected
- [P-15](evidence/03-claim-index.md#p-15) and [D-04](evidence/05-discrepancies.md#d-04) counted 3,542
  test functions at `00eac95`. A recount gives 3,548 ([D-60](evidence/05-discrepancies.md#d-60)).
- [A-120](evidence/03-claim-index.md#a-120) said the portfolio test file held 7 tests. It held 13 at
  `00eac95` and still does.
- [A-94](evidence/03-claim-index.md#a-94) said résumé selection never offers a retired story, and
  [K-05](evidence/03-claim-index.md#k-05) that one rule defines what is eligible. The alternates fill
  could take a retired story until `195a4be`
  (2026-12-14); it was found on 2026-11-09, when 8 of 24 stories given to the writer for one job
  were retired ([D-44](evidence/05-discrepancies.md#d-44), [M-99](evidence/04-metric-ledger.md#m-99)).
- [M-31](evidence/04-metric-ledger.md#m-31)'s 683 commits included 39 that are not in Live's history;
  its limits now say so.
- [INSPECT](INSPECT.md) counted 187 claims and 74 decisions. There were 188 and 75.

### Verified for this release
- Every earlier claim (188) was re-checked at `3bb67d8`, and at `e900315` where it rests on a changed
  file: Knowledge 30 (19 hold, 11 reworded), Product 29 (20 hold, 8 reworded, 1 superseded), History
  18 (all hold), Applications 111 (65 hold, 42 reworded, 2 superseded, 3 status changes)
  ([evidence/06](evidence/06-verification-log.md#release-2026120-2026-12-21)).
- The test surface was counted statically: 4,244 test functions in 272 files at `e900315`
  ([M-142](evidence/04-metric-ledger.md#m-142)). The suite was not re-run for the portfolio; the last
  recorded full run is 4,704 passed and 5 failed on `af84408`
  ([M-143](evidence/04-metric-ledger.md#m-143)).
- **No Live telemetry was queried, and no model or API spend was incurred** for this release. No
  database, host, Beta or Live was contacted. The new numbers come from measured runs, experiments
  and replays recorded in commits, static counts of the code, and session records.
- The two withheld findings ([D-02](evidence/05-discrepancies.md#d-02), [D-17](evidence/05-discrepancies.md#d-17))
  stay withheld.

## 2026.10.1 — 2026-10-31

Describes Live a week later. The application gained an interview coach, an application chat, a chat
on every page that can read the account, Growth action plans, a rebuilt way of writing résumé
summaries, and a living résumé that can show a GitHub portfolio. This release describes those,
re-verifies every earlier claim against the new commit, and corrects what had become false.

**Pins:** Knowledge 3.1 · Product 4.1 · Applications 5.0 · describes Live `00eac95` (2026-10-31)
· baseline unchanged (the 2026-09-30 case-study source package, earlier build `38f4bbf`).

### Added
- **[Applications 07](applications/07-navi-and-career-chat.md): Navi, the chat on every page.** The
  tab that opens the page's own chat, the rail, and Career Chat's governed, read-only access to the
  account.
- **The interview coach** ([Applications 05](applications/05-research-and-interview-prep.md)) and a new
  diagram, [Architecture 08](architecture/08-interview-coach.md).
- **The application chat**, the Upcoming card and the opportunities pane's labels
  ([Applications 04](applications/04-discovery-to-application.md)).
- **Growth action plans** ([Applications 02](applications/02-gap-conversations.md)).
- **The living résumé** (formerly "Share my career conversation") and **the GitHub portfolio behind
  it** ([Applications 06](applications/06-sharing-and-integrations.md)). This repository is the one
  connected to my own living résumé.
- **Résumé summaries from a supported positioning**, bullets written as their finished line, and
  citations that follow a line's words ([Applications 03](applications/03-resume-planning-writing-review.md),
  [Architecture 04](architecture/04-resume-flow.md)).
- **Asking the living résumé about a portfolio document.** A visitor can ask it to show or summarize
  a document ("case study 1", then "summarize it"), and the answer is written from that document
  ([A-123](evidence/03-claim-index.md#a-123)).
- **Evidence:** claims K-31–K-34, P-33–P-37 and A-61–A-123; metrics M-60–M-82 (Live telemetry,
  re-queried on 2026-10-31, for M-60 and M-67–M-71); discrepancies D-25–D-39; decisions DEC-37–DEC-75.
- **Decision IDs.** Every row of the [decision log](product/07-decision-log.md) has a stable ID with
  its own anchor (for example [`#dec-01`](product/07-decision-log.md#dec-01)). Added to the published
  repository on 2026-10-31, before this release.
- [INSPECT.md](INSPECT.md): where to inspect each kind of artifact, linked to the exact file, section
  or anchor. Added on 2026-10-31, before this release, and extended in it.

### Changed
- **Applications 4.0 → 5.0**: capabilities added (above) and removed. *Tune my evidence* was retired
  ([A-107](evidence/03-claim-index.md#a-107)). Interview Prep's *Prepare* button, *Quick answers* link
  and walkthrough link went with the card that held them ([A-52](evidence/03-claim-index.md#a-52),
  [D-39](evidence/05-discrepancies.md#d-39)).
- **Product 4.0 → 4.1**: Beta and Live no longer run the same code. Since 2026-10-28 Live is its own
  line, with three Beta-only evidence features left off ([P-37](evidence/03-claim-index.md#p-37)).
  Assessment has one stated model exception ([DEC-47](product/07-decision-log.md#dec-47)).
- **Knowledge 3.0 → 3.1**: new paths that *offer* changes to the record (all still through the
  person's Save), new things that are never evidence, and authority labels on what the chat reads.
- Commit hashes that are no longer in Live's history, because Live was rebuilt by cherry-pick, are
  replaced by their identical copies.

### Corrected
- [A-19](evidence/03-claim-index.md#a-19) said saving person edits re-ran the review. It never did,
  and a test says so.
- [A-21](evidence/03-claim-index.md#a-21) said the reverted experiment was not in Live's history. Its
  two commits are, and they cancel out.
- [D-01](evidence/05-discrepancies.md#d-01) cited a file path that does not exist.
- The Upcoming card, which 2026.10.0 noted as not covered, is now described
  ([A-72](evidence/03-claim-index.md#a-72)).

### Verified for this release
- Every existing claim and discrepancy was re-checked against `00eac95` (the investigations read
  `79658ad`; the three commits after it, "Make all public" `821b151` and the document summaries
  `d6e7c36` and `00eac95`, touch only the portfolio module and the living résumé, read in full). See
  [evidence/06](evidence/06-verification-log.md).
- Live telemetry re-queried read-only on 2026-10-31, my account only
  ([M-60](evidence/04-metric-ledger.md#m-60), [M-67](evidence/04-metric-ledger.md#m-67)–[M-71](evidence/04-metric-ledger.md#m-71)).
- The full test suite passed on `00eac95` before its deploy ([M-79](evidence/04-metric-ledger.md#m-79)).
- An independent review spot-checked 109 claims; 88 held as written. Its 42 findings (17 factual, 10
  overclaims, 11 consistency, 4 quotes, no public-safety finding) were all corrected, four claims moved
  from Verified to Limited ([evidence/06](evidence/06-verification-log.md#2026101--independent-review)).
- The two withheld findings ([D-02](evidence/05-discrepancies.md#d-02), [D-17](evidence/05-discrepancies.md#d-17))
  stay withheld; their status was not re-examined in this release.

## 2026.10.0 — 2026-10-25

First release of this portfolio repository.

**Pins:** Knowledge 3.0 · Product 4.0 · Applications 4.0 · describes Live `7322289` (2026-10-24)
· baseline: the 2026-09-30 case-study source package (earlier build `38f4bbf`).

### Added
- Front door ([README](README.md)) with reading paths for hiring managers and technical reviewers,
  and a [GLOSSARY](GLOSSARY.md).
- [LICENSE](LICENSE): all rights reserved; published for reading and evaluation.
- **Knowledge 3.0** (supersedes Knowledge layer 2.2 of 2026-07-08): evidence model, admission and
  acceptance, provenance and support, incomplete information.
- **Product 4.0** (supersedes Product layer 3.0): problem, users and role; principles with their
  origins and exceptions; architecture; model routing, cost and latency; quality and measurement;
  operations and privacy; decision log.
- **Applications 4.0** (supersedes Application layer 3.0): job analysis and assessment; gap
  conversations; résumé planning, writing and review; discovery to application; research and
  interview preparation; sharing and integrations.
- Six case studies: governed evidence; unsupported claims; evaluation quality, latency and cost;
  discovery to application; gap conversations; operating the human/agent loop.
- Nine Mermaid diagrams with one legend (code, Jev, model, human, storage, external), rendered to SVG.
- Evidence: baseline, source inventory, claim index (116 claims), metric ledger (59 metrics),
  discrepancies (24), verification log.
- [EVOLUTION](EVOLUTION.md) from the layer documents to the current application, and a separated
  [ROADMAP](ROADMAP.md).
- Sanitized examples: verbatim governed prompts, a model-routing excerpt, aggregate run telemetry,
  and a synthetic end-to-end walkthrough.
- [career-evidence/](career-evidence/README.md): the learnings as an importable career-evidence file
  for Career Navigator, checked against the application's own parser.
- Publication checks in `tools/`: links and anchors, Mermaid rendering, sensitive content and
  unfinished markers, and the import shape.

### Verified for this release
- Metric leads checked against sources:
  - contamination 49% → 4% and admission yield 20% → 46%: **verified** (historical, QC-1);
  - résumé cost: **≈ $0.11** in writing and review model calls, plus **≈ $0.02** per assessment run.
    The "$0.15 per résumé" lead is not a single measured figure;
  - "21 applications in ~40 minutes": **not corroborated**;
  - model trial and discovery pilot: **recorded with their limits**.
  See the [metric ledger](evidence/04-metric-ledger.md).
- Discrepancies found in the application are recorded, not fixed ([evidence/05](evidence/05-discrepancies.md)).
- Two open security and privacy findings in the application are listed but their details are
  withheld until fixed ([D-02](evidence/05-discrepancies.md#d-02), [D-17](evidence/05-discrepancies.md#d-17)).
- An independent review found 17 factual errors, 13 overclaims and 13 unsourced numbers before release.
  All were corrected ([evidence/06 §5](evidence/06-verification-log.md#5-independent-review-before-release)).
- Describes Live as of 2026-10-24 (`7322289`). Live received one more commit on 2026-10-25 (a My
  Journey "Upcoming" card), which this release does not cover. (Covered in 2026.10.1.)
