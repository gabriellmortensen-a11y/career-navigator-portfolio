# Evidence 06 — Verification log

How the evidence behind each release was gathered and checked, and which publication checks it
passed. Investigations were run by Claude Code agents at my direction. Every step was read-only, and
no model or API spend was incurred to produce this portfolio.

## Release 2026.12.0 (2026-12-21)

### 2026.12.0 · Code and history

| Scope | Method | Result |
|---|---|---|
| Current system | Live `3bb67d8` (2026-12-18) exported read-only with `git archive`, plus `git log` / `git show` / `git diff 00eac95`. Six investigations, each citing file, test and commit: (1) Knowledge and History claims, with every discrepancy; (2) Product: model routing, cost, latency, measurement, operations, privacy, the delivery process and repository statistics; (3) Job Fit and assessment, gap conversations and Growth, Navi and the chat; (4) résumé planning, writing, review and the printed page; (5) discovery to application, research and interview preparation; (6) sharing and integrations, résumé import, a new person's first steps, career direction and the phone app. Three commits follow `3bb67d8` on Live, all on 2026-12-21: `94bd7bd`, `0277f13` and `e900315` (Discover's employer names and the pasted-posting reader). They change twelve files; I read them in full, investigation 5 read Discover at `e900315`, the claims that rest on the changed files were re-read there, and the release describes `e900315` | New claims `K-35`–`K-47`, `P-38`–`P-45`, `A-124`–`A-161` (59); discrepancies `D-40`–`D-78` (39); metrics `M-83`–`M-144` (62); decisions `DEC-76`–`DEC-147` (72) |
| Earlier claims | Each of the 188 re-checked at `3bb67d8`, and at `e900315` where it rests on a changed file. By investigation: (1) 49: 37 hold, 12 reworded; (2) 29: 20 hold, 8 reworded, 1 superseded; (3) 22: 12 hold, 10 reworded; (4) 30: 19 hold, 10 reworded, 1 changed status; (5) 40: 18 hold, 19 reworded, 1 changed status, 2 superseded; (6) 18: 16 hold, 2 reworded (one of them also changed status) | By section: Knowledge 30: 19 hold, 11 reworded. Product 29: 20 hold, 8 reworded, 1 superseded (`P-37`). History 18: all hold. Applications 111: 65 hold, 42 reworded, 2 superseded (`A-79`, `A-80`), and three status changes (`A-42`, `A-56`, `A-99`). Tallies in the [claim index](03-claim-index.md#status-summary-current-system-claims) |
| Earlier discrepancies | Each of `D-01`–`D-39` re-checked at `e900315` | 26 unchanged, 10 changed (one narrowed), 1 now a record lag only; none fixed. 27 entries updated with what the re-check found. The two withheld findings stay withheld ([D-02](05-discrepancies.md#d-02), [D-17](05-discrepancies.md#d-17)) |
| History | Beta and Live have shared one branch line again since 2026-12-14 (Beta first; on 2026-12-21 Beta carried one change not yet on Live). `git merge-base --is-ancestor` confirms `00eac95` is an ancestor of `e900315`; 208 non-merge commits lie between them | No cited hash needed replacing. Commits outside Live's history are cited only where a row says so (Beta-era work, a branch, the earlier build) |
| Branches | The Beta-only branches and the phone-app branch read only to tell work that is not on Live apart | Described as branch-only where cited, never as current |
| Test surface | Static count of `def test_` under `tests/` | 4,244 functions in 272 files at `e900315`; 4,235 at `3bb67d8` ([M-142](04-metric-ledger.md#m-142)). A recount at `00eac95` gives 3,548, not the 3,542 stated before ([D-60](05-discrepancies.md#d-60)) |

### 2026.12.0 · Live telemetry

None queried for this release, under my standing rule that Live data is not analyzed unless I say so
([DEC-78](../product/07-decision-log.md#dec-78)). The new numbers are measured runs, experiments and
replays recorded in commits, static counts of the code, and session records; earlier telemetry stays
dated to the day it was read ([metric ledger rule 6](04-metric-ledger.md#rules)).

### 2026.12.0 · Test suite

The last recorded full-suite run is on `af84408` (2026-12-18): 4,704 passed and 5 failed, the five known
failures ([M-143](04-metric-ledger.md#m-143), [D-57](05-discrepancies.md#d-57)). The record of the
`e900315` deploy notes only "the five known failures". Both are session records; this portfolio did not
re-run the suite.

### 2026.12.0 · Publication checks

| Check | Tool | Result |
|---|---|---|
| Every relative link and image resolves; every `#anchor` matches a heading or explicit anchor | `tools/check_links.py` | **Passed**: 4,468 links, 0 broken |
| Every Mermaid diagram renders | `tools/check_mermaid.sh` (mermaid-cli 12.0.0), SVGs re-exported | **Passed**: 12 of 12 |
| No credentials, private keys, emails, phone numbers, IP addresses, server paths, database URLs, environment files or contact data of any kind; no unfinished-work markers | `tools/scan_sensitive.py` | **Passed**: 75 files, 0 findings |
| No private term (the denylist kept outside the repository, now 74 terms: names that first appeared in the commits since `00eac95` were added before writing) | `tools/scan_sensitive.py` with `PRIVATE_TERMS` | **Passed**: 0 findings |
| No internal record identifiers (run, job, review, turn, link or account numbers) | `grep` | **Passed**: the only hits were counts ("578 found") and durations |
| The career-evidence file still imports | `tools/check_import.py` with Career Navigator's reader at `e900315` | **Passed**: 1 role, 39 bullets |

**Release run (2026-12-21):** `tools/check.sh` with `MMDC`, `PRIVATE_TERMS` and `APP_SRC` set, run after
the review's corrections. All sections passed.

### 2026.12.0 · Independent review

Two separate Claude Code agents, neither of which wrote the release, reviewed it in parallel. One
checked accuracy: the new and changed claims, metrics and discrepancies against the code at `e900315`
and the git history, and every number in the README against its source. It reported 33 findings
(3 wrong, 12 misleading, 4 weak citations, 14 nits). The other checked consistency across files,
stale text, readability and public safety. It reported 37 findings (3 wrong, 8 misleading, 3 stale,
4 unsafe, 8 unclear, 11 nits). The 4 unsafe findings were an invented person's first name in a
synthetic example, the mention of a private source that should not be named, wording about copies of
data used for testing, and one count limit judged to be public product behavior and kept. A third
agent verified each finding against the code before changing anything: 61 were applied, wherever the
same statement appeared; 6 were skipped with a reason (one suggested wording was itself wrong); 3
were left to me (this table, the re-rendered diagrams, the kept limit). No status or total changed.

### 2026.12.0 · What was not done

- **No model or API spend.** No model, search or scraping call was made for this portfolio, and no
  database, host, Beta or Live was contacted.
- **No Live telemetry** (above).
- **No application pages rendered and no screenshots taken.**
- **The withheld findings** ([D-02](05-discrepancies.md#d-02), [D-17](05-discrepancies.md#d-17)) stay withheld;
  their details are kept privately.

## Release 2026.10.1 (2026-10-31)

### 2026.10.1 · Code and history

| Scope | Method | Result |
|---|---|---|
| Current system | Live `79658ad` (2026-10-31) checked out read-only, plus `git log` / `git show` / `git diff 7322289`. Five investigations: Knowledge, Product and History claims with every discrepancy; Applications claims and documents; the interview coach, application chat and opportunities; résumé writing; Navi, Career Chat reads, Growth, the living résumé and the GitHub portfolio. Each cited file, test and commit. Three commits follow `79658ad` on Live: "Make all public" (`821b151`) and the summaries of a portfolio document a visitor asks about (`d6e7c36`, `00eac95`). I wrote and read them in full, and the release describes `00eac95` | New claims `K-31`–`K-34`, `P-33`–`P-37`, `A-61`–`A-123`; discrepancies `D-25`–`D-39` |
| Earlier claims | Each re-checked at the new commit | Knowledge 26: 21 hold, 5 with moved references. Product 24: 21 hold, 1 moved, 2 reworded. History 18: all hold. Applications 48: 27 hold, 8 moved, 11 reworded, 2 changed status (`A-52`, `A-53`). Discrepancies: none fixed, 10 updated |
| Rebuilt history | Live was rebuilt from Beta's commits by cherry-pick from 2026-10-28, so `7322289` is not an ancestor of `00eac95`. Cited commits outside Live's history were matched with `git patch-id --stable` | 14 cited hashes replaced by their identical copies |
| Beta | Beta `c1befd7` read only to tell Beta-only work apart | `A-97`–`A-100` Experimental |
| Test surface | Static count of `def test_` under `tests/` | 3,541 functions in 230 files at `79658ad` ([M-79](04-metric-ledger.md#m-79)) |

### 2026.10.1 · Live telemetry (read-only)

Queried on 2026-10-31 on the production host in a read-only transaction, aggregates only, my account
only. No record text was selected: no message, reply, posting, requirement or evidence column.

| Metric | Definition |
|---|---|
| [M-60](04-metric-ledger.md#m-60) | Complete `resume_generation_run` rows started after the Live deploy of `77acb9c` (2026-10-30 00:58 UTC, from the host's checkout history): count, mean, median, min and max of `cost_usd` and `seconds`; per run, `sum(cost_usd)` and `count(*)` from `model_execution` by stage, keyed by the run's selection |
| [M-67](04-metric-ledger.md#m-67) | `model_execution` stage `requirement_division` by model since 2026-10-25; `job_demand.division` counts |
| [M-68](04-metric-ledger.md#m-68) | `model_execution` grouped by stage and model since 2026-10-25 |
| [M-69](04-metric-ledger.md#m-69) | `shared_conversation_turn` since 2026-10-30 23:00 UTC by preview, basis, posting present and artifacts present, joined to its `model_execution` row for cost and seconds |
| [M-70](04-metric-ledger.md#m-70) | `evidence_chat_turn` rows since the Live deploy of `88123b4` (2026-10-28 18:45 UTC) with and without a `reads` entry; `model_execution` stage `chat_reads_route` |
| [M-71](04-metric-ledger.md#m-71) | `model_execution` stages `application_chat` and `application_question` since 2026-10-25 |

### 2026.10.1 · Test suite

The full suite ran on the Live code `00eac95` on 2026-10-31, before its deploy, on a test copy of the
schema: all passed ([M-79](04-metric-ledger.md#m-79)). It is a session record. The run is the
release gate for the application, not something this portfolio re-ran.

### 2026.10.1 · Publication checks

| Check | Tool | Result |
|---|---|---|
| Every relative link and image resolves; every `#anchor` matches a heading or explicit anchor | `tools/check_links.py` | **Passed**: 2,404 links, 0 broken |
| Every Mermaid diagram renders | `tools/check_mermaid.sh` (mermaid-cli 12.0.0), SVGs re-exported | **Passed**: 11 of 11 |
| No credentials, private keys, emails, phone numbers, IP addresses, server paths, database URLs, environment files or contact data of any kind; no unfinished-work markers | `tools/scan_sensitive.py` | **Passed**: 74 files, 0 findings |
| No private term (the denylist kept outside the repository, now 63 terms) | `tools/scan_sensitive.py` with `PRIVATE_TERMS` | **Passed**: 0 findings |
| No internal record identifiers (run, job, review, turn, link or account numbers) | `grep` | **Passed**: the only hits were durations ("66.5 s", "30–70 s") and a batch size |
| The career-evidence file still imports | `tools/check_import.py` with Career Navigator's reader at `00eac95` | **Passed**: 1 role, 39 bullets |
| US English throughout | A word-list conversion over prose, headings, tables and diagram labels; code, paths and quotes left as they are | 42 files converted |

**Release run (2026-10-31):** `tools/check.sh` with `MMDC`, `PRIVATE_TERMS` and `APP_SRC` set, run after
the review's corrections. All sections passed.

### 2026.10.1 · Independent review

A separate Claude Code agent, not one that wrote the release, reviewed it against the code at the
described commit and the git history. It spot-checked 109 claims (all 71 new ones and 38 changed or
carried ones); 88 held as written. Every linked ID resolved, all 192 cited commits exist, and the
claim-index tallies matched. Everything it found was corrected before release:

| Kind | Found | Examples of what changed |
|---|---:|---|
| Factual errors | 17 | The coach is given the posting's requirement lines when its role reading is missing or failed ([A-63](03-claim-index.md#a-63)); release notes keep fenced blocks ([P-34](03-claim-index.md#p-34)); requirement division is one call per posting, not per line; the summary retries cover server errors 500–504 only; a page render also asks Jev, not only embeddings ([D-35](05-discrepancies.md#d-35)) |
| Overclaims | 10 | Four claims moved from Verified to Limited: [A-64](03-claim-index.md#a-64) (its known defect [D-31](05-discrepancies.md#d-31)), [K-28](03-claim-index.md#k-28) (a text-scan test), [P-36](03-claim-index.md#p-36) and [P-37](03-claim-index.md#p-37) (no targeted test); "never in the owner's voice" and "lengths only as they add up" narrowed to what code does |
| Consistency | 11 | Window and period labels matched to their queries; time comparisons stated as different system states, not a trend; unledgered numbers removed |
| Quotes | 4 | One misquote corrected to the commit's words; quotes found in no commit, rule or governed document became paraphrases, including eight carried over from 2026.10.0 |
| Public safety | 0 | No company name, record identifier, hostname, record text or owner-set cap was added |

### 2026.10.1 · What was not done

- **The two withheld findings were not re-examined** ([D-02](05-discrepancies.md#d-02),
  [D-17](05-discrepancies.md#d-17)). They stay withheld.
- **No application pages rendered and no screenshots taken.**
- **No model, search or scraping call made for this portfolio.** The telemetry queries were reads.
- **Growth plans have not run on Live yet**, so the model they use there is unverified
  ([M-68](04-metric-ledger.md#m-68)).

## Release 2026.10.0 (2026-10-25)

How the evidence behind release **2026.10.0** was gathered and checked (2026-10-25), and which
publication checks it passed. The sections below keep their numbers so earlier links still work.

## 1. Code and history

| Scope | Method | Result |
|---|---|---|
| Current system | A read-only export of Live commit `7322289` (2026-10-24), plus `git log` / `git show`. Five investigations (evidence governance; job analysis and résumé; discovery, apply and interview; measurement and operations; chronology since the baseline) each cited `file:line` and commits | Claims `K-`, `P-`, `A-`; discrepancies `D-01`–`D-23` |
| Beta parity | Tree hash of Beta `2a5f749` compared with Live `7322289` | Identical trees |
| Baseline | Digest of the 2026-09-30 package, plus hash and quote checks | 113/113 hashes exist; 73/73 quoted figures match (see [01-baseline](01-baseline.md)) |
| Test surface | Static count of `def test_` under `tests/` at `7322289` | 3,167 functions in 209 files (not run) |

**Figures re-read directly in their source commits by the portfolio author:**

| Commit | Figure |
|---|---|
| `8bedc4c`, `2068a41` | Evidence reading: 1,164 → 68 judgments; 105 → 15 calls; 267 → 46.1 s; $0.4507 → $0.0385 |
| `d897201` | Jev top 4: 461 of 531 vs cosine 413; 93% agreement on 309 readings |
| `766061f` | 84% / 74% and 79% / 58% on 19 reviewed résumés; 320 of 602 light written strong |
| `4c984f8` | Pages at 4–6 s instead of ~1 s on a 2-core host |
| `e801ffa` | 578 found → 34 close → 8 read |
| `2d3482b` | 73% / 96% of summaries over the limit |
| `2cd7811` | 868 s, $0.2541, 31 calls; grounding 493.5 s |
| `5a8456a` | About 45% less time at low effort on 13 replayed turns |
| `a072e68` | $0.0047 per shared-link question |
| `ea06f2f` | 13 requirements → 1 theme; 10 → 4 |

**Code re-read directly:**
- the writer-prompt guard and the `UNGROUNDED` storage in `app/resume/recruiter_flow.py`;
- `role_key` in `app/authority/role_boundary.py`;
- the importer's role matching, locators and accepted formats (`app/evidence/resume_import.py`,
  `resume_reading.py`);
- the Change Document `inspect` return shape;
- the `_spend` cost definition (`app/resume/drafting.py`);
- the two governed résumé prompts and the model-assignments seed.

## 2. Live telemetry (read-only)

All queries ran on the production host as a read-only transaction
(`default_transaction_read_only=on`). They returned aggregates only, and no record text was
selected. Definitions, with `:owner` standing for my account:

| Metric | Definition |
|---|---|
| [M-03](04-metric-ledger.md#m-03) | `sum(cost_usd)` from `model_execution` where `account_id = :owner` and stage is one of the six résumé writing and review stages, `ran_at` in [2026-10-21, 2026-10-25) UTC, ÷ complete `resume_generation_run` rows started in the same window |
| [M-04](04-metric-ledger.md#m-04)–[M-07](04-metric-ledger.md#m-07) | Mean, median, min and max of `cost_usd` and `seconds`, and per-phase JSON fields, over complete `resume_generation_run` rows of `:owner` in the window (and before 2026-10-14 for M-06) |
| [M-08](04-metric-ledger.md#m-08) | `job_status_event` rows of `:owner` with `to_status = 'applied'`, excluding undo rows and rows undone; for each event, distinct jobs within the next 40/60/90/120/180 minutes; the maximum per window; distinct jobs per Pacific day |
| [M-10](04-metric-ledger.md#m-10), [M-11](04-metric-ledger.md#m-11) | `discovery_run.summary` fields (found, new, close, assessed, recommended) and `cost_usd` for `:owner`; `discovery_opening` counts |
| [M-21](04-metric-ledger.md#m-21) | `model_execution` stage `evidence_chat`, model, `count`, `sum(cost_usd)`, percentiles of `seconds`, in the window |
| [M-51](04-metric-ledger.md#m-51) | `job_preparation_run` complete rows of `:owner` started in the window: `count`, distinct jobs, mean and median `cost_usd`, mean `seconds` |
| [P-07](03-claim-index.md#p-07) | `count(*)` of `model_check` (0) |
| [P-17](03-claim-index.md#p-17), [D-21](05-discrepancies.md#d-21) | Rows with `seconds IS NULL` by résumé stage in the window |

**Other read-only checks on the host:**
- **Feature switches:** names and values from the production configuration, with secret-bearing
  keys excluded.
- **MCP probe:** two unauthenticated loopback requests. The OAuth discovery endpoint returned 200,
  and `/mcp` returned 401.
- **Import alignment:** one role row of my account (employer, title, start) and a count of existing
  import locators, which was 0.

## 3. The career-evidence file

`tools/check_import.py` ran Career Navigator's own reader (`app/evidence/resume_reading.py` at
`7322289`) on [career-navigator-learnings.txt](../career-evidence/career-navigator-learnings.txt).

| Field | Result |
|---|---|
| Roles | 1 |
| Employer | `Career Navigator (Independent)` |
| Title | `Founder / Product Leader` |
| Start | `2026-04` |
| Bullets | 39 |
| Unplaced lines | 0 |

**Passed.**

## 4. Publication checks for this release

| Check | Tool | Result |
|---|---|---|
| Every relative link and image resolves; every `#anchor` matches a heading or explicit anchor | `tools/check_links.py` | **Passed** (see the release run below) |
| Every Mermaid diagram renders | `tools/check_mermaid.sh` (mermaid-cli 12.0.0) | **Passed**: 9 of 9 |
| No credentials, private keys, emails, phone numbers, IP addresses, server paths, database URLs, environment files or contact data of any kind; no unfinished-work markers | `tools/scan_sensitive.py` | **Passed**: 0 findings |
| No private term: employer and company names from my career record and job search, my email, the host address, persona names, session-link prefixes (a 57-term list kept **outside** the repository) | `tools/scan_sensitive.py` with `PRIVATE_TERMS` | **Passed**: 0 findings |
| No internal record identifiers (run, job, review, turn or account numbers) | `grep` | **Passed** |
| No empty files | `tools/check.sh` | **Passed** |

Five generic words were removed from the private list because they matched legitimate text:
- a placeholder company name;
- the earlier build's internal name;
- the names of an applicant-tracking system and two model providers, used here as vendors.

**Release run (2026-10-25):** `tools/check.sh` with `MMDC`, `PRIVATE_TERMS` and `APP_SRC` set, run
after the review corrections below. All sections passed. An earlier run had passed too, but a late
edit then added a link to a metric not yet generated. The independent review caught it, which is why
the final run comes last.

## 5. Independent review before release

A separate Claude Code agent, not the one that wrote the portfolio, reviewed it against the code
snapshot and git history. It spot-checked 68 claims; 59 held as written. It also re-checked every
count. Everything it found was corrected before release:

| Kind | Found | Examples of what changed |
|---|---:|---|
| Factual errors | 17 | Two retired rules had been merged into one; the summary limit is "at most" 3 × 15 words, not fixed counts; forced row-level security was built alongside the data-loss incident, not because of it; wrong commit and test references in three claims; a weighted coverage figure described as accuracy |
| Overclaims | 13 | "Every rank and state goes to Jev" now names its exceptions; "person-picked role" became "confirmed role (guess preselected)"; "real review" became "the model reviewers' verdicts"; a cost "reduction" claim was removed; the learnings file now separates decisions I originated from agent proposals I accepted |
| Provenance gaps | 13 numbers | Each now has a metric-ledger entry (M-52–M-59) or was reworded |
| Clarity | — | [GLOSSARY.md](../GLOSSARY.md) added and linked from the README |

## 6. Publication decisions (2026-10-25)

I decided the following before the repository was made public:

1. **Public repository.**
2. **Two open security and privacy findings are withheld** ([D-02](05-discrepancies.md#d-02),
   [D-17](05-discrepancies.md#d-17)). Their details are recorded privately and will be published
   when they are fixed. The production hostname is left out for the same reason.
3. **My own job-search throughput figures stay**
   ([M-08](04-metric-ledger.md#m-08), [M-10](04-metric-ledger.md#m-10)).
4. **All rights reserved** ([LICENSE](../LICENSE)).
5. **Release checks:** `tools/check.sh` is run with `PRIVATE_TERMS` pointing at the private denylist,
   which is kept outside the repository.
6. **Commit metadata:** a GitHub noreply author address, as the baseline's publication audit
   recommends. The 2026.10.0 release was a single commit; later changes are added as further
   commits with the same author and no session or tool links in their messages.

## 7. What was not done

- **No test suite run.** The suite needs the private corpus database. The last recorded full run
  (2026-10-21) is cited as a session record ([M-30](04-metric-ledger.md#m-30)).
- **No application pages rendered and no screenshots taken.** Real pages show a real career record.
- **No model, search or scraping call made.** No spend.
- **No defect fixed in the application.** Findings are recorded in [discrepancies](05-discrepancies.md).
