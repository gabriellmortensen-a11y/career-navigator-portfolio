# Evidence 05 — Discrepancies between documentation and behavior

*Where the application's own documents, comments, rules or earlier designs say one thing and the code at Live `e900315` (2026-12-21) does another. D-01 … D-24 were found during the 2026.10.0 review (2026-10-25), D-25 … D-39 during the 2026.10.1 review (2026-10-31), and D-40 … D-78 during the 2026.12.0 review (2026-12-21). For this release every earlier one was re-checked at Live `3bb67d8`, and at `e900315` where the last three commits changed a file it rests on; each entry's status says what the re-check found. None was fixed as part of this work: the portfolio records them; fixing each is a product decision. The product has fixed one since it was found ([D-44](#d-44)), and one was an error in this portfolio, corrected here ([D-60](#d-60)).*

| ID | Stated | Actual | Status |
|---|---|---|---|
| [D-01](#d-01) | Comments, and until 2026-11-17 the server's own name, say the ChatGPT (MCP) connector is "never on Live" / "Beta". | The connector is mounted on Live: `MCP_ORIGINS` includes Live's origin and a test asserts Live works. A read-only probe on the host (2026-10… | Open (documentation lag; the server's name was fixed on 2026-11-17, the comments were not) |
| [D-02](#d-02) | A security or privacy finding from this review (details withheld from the public version until fixed). | Withheld until fixed. Recorded privately on 2026-10-25 with its evidence and a proposed source fix. | Open — withheld until fixed |
| [D-03](#d-03) | README pipeline: "source → body → exactly one authoritative role" and "writing → grounding validation → final application resume → independe… | New evidence writes no Body/Atom (legacy only). On Live, grounding validation and the independent evaluator run only from measurement code; … | Open (documentation lag) |
| [D-04](#d-04) | `docs/test-inventory.md` (525 tests), `docs/backlog/import-a-resume.md` ("Not built"), `docs/known-defects.md` (2026-10-07), story V2-1065 (… | Static count at `e900315` (same method as at `00eac95`): 4,244 test functions in 272 files (M-142); at `00eac95` the same method gives 3,548… | Open (stale documents) |
| [D-05](#d-05) | The importer's docstring: approval is "a POST behind a button on a page that showed the whole proposal first". | Accept as is on a brought résumé records it as evidence with no proposal page. Accept as is now queues `evidence.record_resume` background w… | Open |
| [D-06](#d-06) | `stories.glue` docstring: "Proposes; writes nothing". | It applies COMPOSE changes and retires fragments. Gap answers and assistant-approved pieces are now kept out of glueing (`stories.py`, `agen… | Open (docstring) |
| [D-07](#d-07) | The capability registry says "a prompt holding the requirements is refused"; the writer's context package declares `demands`/`posting` forbi… | The declaration is never checked in the recruiter flow (each call is recorded as one undivided part); the only enforcement is a substring gu… | Open |
| [D-08](#d-08) | Writing policy V13/V14 attaches relation- and agency-preservation checks to bullets and summaries. | Neither check runs on recruiter-flow output; they run only in the older flow and inside Fix. The checks also do not run on the bullets the s… | Open |
| [D-09](#d-09) | Project rule: "one writer pass, one editor pass, no loops"; the registry labels the flow "One writer pass, one editor pass". | Bullets are drafted as finished lines, and only a bullet longer than two printed lines gets a second, tightening call. Summaries are planned… | Open — design decision to record |
| [D-10](#d-10) | Project rule: "Ranking, selecting, filtering and deciding a state are Jev's job." | Language models still select or decide in nine places: story selection for résumé bullets (by the owner's design of the recruiter-selects flo… | Open — partly deliberate |
| [D-11](#d-11) | Application facts are "current facts" about the person (eligibility, availability, logistics). | The pattern also matches technical requirements such as high availability, on-call incident response and export-control compliance programs,… | Open — defect |
| [D-12](#d-12) | The walkthrough docstring: its evidence is what "Jev chose". | It reads the preparation's stored input, which holds the cosine candidate pool; Jev's chosen set is passed to the preparation call but never… | Open — defect |
| [D-13](#d-13) | Discover's "Already applied" is a decision about an opening. | It writes no opportunity status event, so the activity card misses it (the kit and extension do write one). Through both Discover redesigns … | Open — defect |
| [D-14](#d-14) | Years toward a requirement count only from what the person said (gap chat). | Career Direction's role pages (the reading Tune my evidence used; the page itself was retired on 2026-10-30, A-107) sum dated roles that Jev… | Open — inconsistency |
| [D-15](#d-15) | *Ask your record*: "Code narrows and never widens." | When the model returns neither field, the fallback is "sufficient". | Open — defect |
| [D-16](#d-16) | `CE_MODEL_PROVIDER` selects the provider; a global spend ceiling bounds spend; `reserved_usd` records holds. | No code reads `CE_MODEL_PROVIDER` (routing is by model-name prefix); the ceiling binds only on calls that declare an estimate; `reserved_usd… | Open (configuration debt) |
| [D-17](#d-17) | A security or privacy finding from this review (details withheld from the public version until fixed). | Withheld until fixed. Recorded privately on 2026-10-25 with its evidence and a proposed source fix. | Open — withheld until fixed |
| [D-18](#d-18) | Code comments call the career world, work fit, discovery modules and first-five journeys "Beta only" / "an experiment on Beta". | All are switched on for Live; only the Experience Labs and Claude research search remain Beta-only. Discovery comments and `app/web/journeys… | Open (documentation lag) |
| [D-19](#d-19) | `assessment.py` refers to "the real recruiter and hiring manager". | These are the app's model reviewer personas, not people; calibration is model-vs-model and not joined to real outcomes. Job Fit Performance … | Open (wording) — named in every metric that uses them |
| [D-20](#d-20) | `provenance.py`: every prompt that carries earlier text labels it there. | The apply-kit answer drafts, the living résumé and the application chat label earlier text their own way and are outside the tested rule. Th… | Open |
| [D-21](#d-21) | A résumé run's recorded cost is its cost; stage latency is recorded per call. | Run cost is an account-wide before/after ledger difference (concurrent work inflates it: mean $0.187 vs $0.11 in attributable résumé calls);… | Open — measurement gap |
| [D-22](#d-22) | ORM models declare single-column natural keys. | The database enforces per-account keys (15 constraints re-scoped); the `account_id` column is in none of the evidence or chronology models; … | Open (model/schema drift) |
| [D-23](#d-23) | Headers in `career_switch.py` and `requirement_filter.py` say Jev costs $0. | Jev has been priced at $0.042 per million input tokens since 2026-10-14. | Open (comments) |
| [D-24](#d-24) | The 2026-07-08 Application layer described cover letters, executive biography, outreach, networking, application packages, promotion packets… | Of those, only résumés, interview preparation and opportunity analysis were built as products; cover letters exist only as drafted answers i… | Historical — superseded scope |
| [D-25](#d-25) | The résumé flow's own descriptions: the `recruiter_flow.py` module docstring says every section (the executive summary, each role's summary,… | Only bullets go through the four steps, and only bullets over 220 characters are tightened (A-91). Both summaries come from the positioning … | Open (documentation lag) |
| [D-26](#d-26) | The summary tests count toward the suite as tests of the résumé flow: `tests/resume/test_summary_tool.py` and the summary tests in `tests/re… | Most of them exercise the four-step summary branch of `recruiter_flow.section` and `summary_tool.write`, which no Live path has called since… | Open (test debt) |
| [D-27](#d-27) | The `model_assignments` seed names Claude Haiku for six stages added since 2026-10-25 (requirement division, application question, applicati… | The assignments document is created from the seed only where none exists and is "never republished from the seed file afterwards"; a seed ch… | Open (configuration: the seed and each database diverge by design) |
| [D-28](#d-28) | Product 03: governance is "the only path to any model, Jev, embedding, search or scrape call"; every such call writes a `model_execution` ro… | The GitHub portfolio reads GitHub's public API directly through `httpx` and writes no `model_execution` row; the capability `portfolio_read`… | Open (documentation and measurement gap) |
| [D-29](#d-29) | `docs/chat-read-access.md` on Live: career themes and major outcomes are kept apart by design at `/evidence/themes` and `/evidence/outcomes`… | On Live those pages, their models and that test don't exist (A-100); the document is Beta's, copied unchanged. | Open (documentation lag) |
| [D-30](#d-30) | Settings › Portfolio offers three uses for an approved repository, one of them "Career Navigator, for my preparation". | Nothing reads that level: such a repository's artifacts are read and stored but used nowhere. Only `sharing == "public"` is ever queried (A-… | Open — product gap |
| [D-31](#d-31) | CLAUDE.md: "Reviewers, editors and checks may detect and report a defect. Nothing may rely on them to repair it." | In the interview coach, approving a draft that the Jev line check reads as unsupported marks the draft stale and the coach writes it again (… | Open — design decision to record |
| [D-32](#d-32) | The coach's own descriptions: the capability registry labels coach routing (`coach_route`) as rules, "By the words of the message", and the … | `coach.mode` routes on Jev's readings of what the message means since `0018434` (A-66). The line check reads the cited claims' words against… | Open (documentation lag) |
| [D-33](#d-33) | Commit `0018434`: what a message means is "never matched against phrase lists"; code reads only "the app's own messages, dates, footnote num… | Word lists still read the person's words when a dispute must be pinned to one line: words for both or all, for first or second, for footnote… | Open (minor) |
| [D-34](#d-34) | The `JobStatement` docstring: the person's words are kept "for this opportunity and read again by its preparation"; the table has a `turn_id… | `turn_id` is never written (the only writer passes none), so a statement cannot be traced to its turn. The application chat reads stated rea… | Open (provenance gap and docstring lag) |
| [D-35](#d-35) | The opportunities pane's design (`05abced`): gap counts are kept so pages don't pay for counting (M-76). | Page renders call `job_gaps.counted` → `themes.group`, which embeds the gap texts and asks Jev about close pairs not already answered (paid … | Open (cost and consistency) |
| [D-36](#d-36) | The evidence chat reports, beside every proposal, any figure the person never said (K-25). | Offers made in the application chat are stored with no findings: the figure check is not run on them. Only the check that the named version … | Open (minor) |
| [D-37](#d-37) | `career_journey.py`: the journey is written from "every story of it a résumé may use (not retired, not flagged)". | It leaves out only stories the person flagged, not those the deterministic reading flags; the résumé flow leaves out both (K-17, A-86). | Open — defect |
| [D-38](#d-38) | Commit `61362ff` (closing the polish experiment): "the summary writer's changes stay on Beta, unpromoted". | Those summary-prompt changes are in Live's `resume_summary_tool_v1.md`: Live was rebuilt from Beta's commits by cherry-pick (P-37), and the … | Open (record lag; moot for current code) |
| [D-39](#d-39) | Starting a round preparation, Quick answers and the guided walkthrough are current interview features (A-52–A-54 in release 2026.10.0); thei… | Their only entry points were in the "Navigate the interview" card, which was removed on 2026-10-25 so the interview coach leads Interview Pr… | Open — product gap (keep, link again or retire) |
| [D-40](#d-40) | K-11: one module constructs authoritative evidence rows, and a test fails the build otherwise. | The US-spelling change writes new Source, Atom, Claim and EventClaim rows in `app/evidence/respell.py` itself, by copying each row's class. … | Open (test gap; the boundary is still a text scan) |
| [D-41](#d-41) | Commit `e16ec17`: a merge card joins a piece saved beside its same work into it. | The app saves and shows a merge card but has no code that creates one. The cards used on Live came from a one-off script outside the reposit… | Open — product gap |
| [D-42](#d-42) | K-25: the evidence chat reports any figure in a proposal the person never said. | A statement approved from a connected assistant is the assistant's wording. Its spans are verbatim of that statement, and no code compares i… | Open (minor; same family as D-36) |
| [D-43](#d-43) | The owner's rule for additions (2026-10-22): an addition goes to the role the person chose, never the chat's guess alone. | Approve all pending approves every counted pending submission, including any on later pages (25 a page) the person has not seen. Those rows … | Open (minor; only with more than 25 pending) |
| [D-44](#d-44) | K-05: one function defines eligible: not retired. | Until `195a4be` (2026-12-14) the résumé's alternates fill never checked retirement, so retired stories could reach the writer: found 2026-11… | Fixed `195a4be` (2026-12-14) |
| [D-45](#d-45) | H-03: a model may propose; only a person may approve. Evidence changes at a person's press. | The US-spelling change rewrote the spelling of 63 sources' text on Live on the owner's written approval, run by an agent's script with no in… | Deliberate — named exception |
| [D-46](#d-46) | The project rule: checks detect and report; a catch-and-repair step is named as one. | `coach_work._admit` silently discards any parsed fact whose words aren't in the person's reply and replaces a restatement that adds a figure… | Open (minor; measurement gap) |
| [D-47](#d-47) | The ten-year rule: a role that ended more than ten years ago never counts toward a requirement. | By the owner's scope ("Gaps and Navi only") the résumé review's standing, Navi, the must-haves and the summary apply it; the Job Fit assessm… | Open — inconsistency by scope (like D-14) |
| [D-48](#d-48) | The background-work description of `review.subheadings` says "headings only; no bullet is cut, moved or written"; the `resume_subheadings` c… | The step cuts the least important bullets to fit the page and rewrites flagged sets of similar bullets as one (step 8). The declaration's re… | Open (minor; text and dead code) |
| [D-49](#d-49) | The default, the recommendations and the choices on Admin › Models name a working model. | `model_default()` falls back to `gpt-5-mini-2025-08-07` when unset; `.env.example` sets that model and `CE_MODEL_PROVIDER=openai`; the seed'… | Open (configuration debt; reported to the owner 2026-12-11, not changed) |
| [D-50](#d-50) | P-16: the independent evaluator is dormant but runnable. | Its model setting (`CE_MODEL_EVALUATOR`, default `gpt-5`) names a retired model, so the quality-evaluation protocol, experiment hypotheses a… | Open |
| [D-51](#d-51) | The seed: "The reviewer stays the same so every résumé's verdict can be compared with every other's. Change it deliberately, not for cost." … | Since 2026-12-11 the recruiter and hiring-manager readers run on Claude Sonnet 5.5 (no assignment, so the default), so verdicts before and a… | Open (measurement continuity) |
| [D-52](#d-52) | Product 04 and 05: a model change goes through Admin › Models (a new document version recording who and why), and model check is the routing… | The largest routing change since (gpt-5-mini to Claude Sonnet 5.5 for every unassigned task) was a host setting: no document version, no mod… | Open (process; recorded) |
| [D-53](#d-53) | The owner's rule (2026-12-11): every model has a working failover from another provider. | None exists; a Claude refusal or a provider outage fails the run. The owner put the work on hold the same day. | Planned (on hold by the owner) |
| [D-54](#d-54) | Jev decides states and selections. | A refused Jev reading (for example, prepaid credits used up) is recorded as a failed $0 row and returned as "no answer"; nothing marks the r… | Open (known defect; not asked to fix) |
| [D-55](#d-55) | Alerts cover overdue work. | `scripts/alerts.py` reads failed or abandoned work, work running over 30 minutes, failed calls, daily spend and an optional host script; no … | Open (detection gap; the cause was fixed at the source, `ec27aee`) |
| [D-56](#d-56) | Product 02 §11 and P-03: costs are measured charges, never estimates. | Apify-backed searches (the career-site index, and since 2026-12-10 the job-board site search on Live) write `cost_usd` as pages or jobs time… | Open (measurement; the estimate is an upper bound) |
| [D-57](#d-57) | Product 02 §10 and 06, P-11, P-15: Live only after the full suite passes on that exact code. | `deploy.sh` runs no tests. Since about 2026-12-08 every recorded full run had 3, later 5, known failures that also fail on unchanged Live co… | Open (process; the five failures are unexplained) |
| [D-58](#d-58) | Commit `609d840` (2026-10-29): `main` becomes the integration branch for coordinated agent work. | `main` has not moved since 2026-10-29 and is not an ancestor of Live; work branches from the last Live branch. | Open (record lag) |
| [D-59](#d-59) | P-04: Claude calls cache stable prompt parts to pay a tenth for them. | On the first Live résumé on Claude Sonnet 5.5 the five summary calls ran in parallel with about 14k input tokens each and 0 cache reads, so … | Open (cost; one run) |
| [D-60](#d-60) | P-15 and D-04: 3,542 test functions at `00eac95`. | A static recount at `00eac95` gives 3,548 in 230 files (M-79 already says 3,548). | Corrected in this release |
| [D-61](#d-61) | The running-jobs check before a Live deploy. | A job preparation's `running` state also covers runs waiting for the person's next step; on Live 12 such rows from 2026-10-13 → 11-24 still … | Open (data hygiene; minor) |
| [D-62](#d-62) | Commits `80b647a`, `66afc77`: the fit summary quotes each requirement whole and no quote on the Job Fit tab is cut short; the chat keeps tex… | The fit summary's to-confirm and years sentences still cut quotes at 80 characters with "…" (the test passes no facts, so it never reaches t… | Open — defect (display) |
| [D-63](#d-63) | Since `c2074cf` the press is "Assess my fit" on the Job Fit tab. | Pages still say "Chart My Course": the failed loading bar, the résumé page's "Chart My Course's estimate" and Discover settings. The old "Ab… | Open (wording) |
| [D-64](#d-64) | The project rule: one writer pass, one editor pass, no other rewriting stage; every résumé line meets the quality bar. | Navi's bullets go onto the résumé as the person's edits, outside the writer and editor passes. Code checks only an unstated figure and the l… | Open — design question, not decided |
| [D-65](#d-65) | Commit `ed2fe52`: a catch-all such as "other duties as assigned" is not a requirement. | The filter is asked only on a posting's first reading, so postings read before 2026-12-16 keep such lines. A hand repair that changes requir… | Open (scope) |
| [D-66](#d-66) | Search my record for this: the owner asked Navi to "double check and prove there isnt". | It reads only the five pieces closest by embedding; a piece that says it in other words outside those five is never read. "% match" is Jev's… | Open (stated limit; the card names the five it read) |
| [D-67](#d-67) | "A reader who read the résumé decides its call" (`seats` docstring). | In `seats`, the loop reassigns its parameter `read` (the readings) to a list on the first seat that did not decide. If the recruiter's readi… | Open — defect (edge case; its test cannot catch it) |
| [D-68](#d-68) | A-78 (2026-10-30): a theme is one gap on every page, the opportunities pane included. | The list now says "N requirements to review", counted by requirement, while the chat and the résumé page count themes, so one job can read "… | Open (consistency; the requirement wording was the owner's 2026-12-09 request) |
| [D-69](#d-69) | Commits `5b764a2` and `a7d789f`: the page fit cuts a must-have's last bullet last, and a carried bullet last. | Only the plain fit protects the readers' must-haves and the person's carried bullets. Every run groups since 2026-12-09, and any résumé with… | Open — defect |
| [D-70](#d-70) | Readers run only when the person presses for them (`173274d`); one editor pass. | Fix's re-review runs both readers and a fresh editor reading, on a résumé the person never had read as on one they did. | Open (design gap) |
| [D-71](#d-71) | Summary writers are asked for sentences of at most 15 words. | Role summaries ran 16.4 words a sentence before and 16.9 after `c4660d1`; the commit names it a separate fault; not fixed. | Open — defect (known) |
| [D-72](#d-72) | The site-search shortlist is "a shortlist to compare" (`5b9b168`); the search settings page says the read roles "become this search's shortl… | Since `e8deda2` nothing links the compare page; the page and its Save still work at their address. Same pattern as D-39. | Open — product gap (keep, link or retire) |
| [D-73](#d-73) | Watching a company's board was offered after each run ("Read these companies' boards every run?"). | Each run still computes watch suggestions and the watch address still works, but since `e8deda2` the page shows neither ("Read directly (fre… | Open — dead output (minor) |
| [D-74](#d-74) | A-33 and Applications 04: remote is never assumed open to where the person lives unless the posting says so. | Ashby's API gives each place an address with its country, and the Ashby reader keeps the place names only, so a role placed "Remote" in a Eu… | Open — defect (fix Experimental) |
| [D-75](#d-75) | The list pane's header comment names "the views" among its controls. | The views bar was removed by `c2074cf`; the list is grouped by priority. | Open (comment lag, minor) |
| [D-76](#d-76) | The first-five "Add your career history" card: "About 7 min for a two-page résumé" (from the 12.3 s-a-piece measure of 2026-12-10), under a … | Since `63fe3d7` (2026-12-14) the import page itself estimates the measured 0.51 s a piece (34 pieces is about a minute); the card was not up… | Open (copy lag) |
| [D-77](#d-77) | The consent page and the assistant-approval page send the person to "Settings › ChatGPT". | The Settings menu lists Profile, Messages, Sharing, Downloads and Your data; the ChatGPT settings page is in no menu and is reached only thr… | Open (minor) |
| [D-78](#d-78) | The `app/sharing.py` docstring and the `Role.shareable` comment describe choosing which jobs a shared link reads. | Since `c5f791f` nothing in the app sets `Role.shareable`; the per-job switches and their route are gone. An older link's jobs are frozen as … | Open (docstring lag; a product gap only if older links should be editable) |

## Details

<a id="d-01"></a>
### D-01

- **Stated:** Comments, and until 2026-11-17 the server's own name, say the ChatGPT (MCP) connector is "never on Live" / "Beta".
- **Actual:** The connector is mounted on Live: `MCP_ORIGINS` includes Live's origin and a test asserts Live works. A read-only probe on the host (2026-10-25) got 200 from the OAuth discovery endpoint and 401 from `/mcp`. **Name fixed, comments stale.** Since `50ed0ab` (2026-11-17) the server, its instructions, the consent page and Settings › ChatGPT say "Career Navigator" on Live and "Career Navigator Beta" elsewhere (`config.product_name()`), with a test. Eight places still say "Beta only" or "never on Live": `app/mcp_beta/__init__.py`; `app/mcp_beta/server.py` (module docstring and the "Beta-only" error); `app/web/main.py` (two comments); `app/web/mcp_consent.py`; `tests/mcp_beta/test_isolation.py`; and the `LIVE_DATABASE` comment in `app/config.py`, which says the connection refuses to start against Live's database although `mcp_beta()` no longer checks it. The package name `mcp_beta` and the switch `CE_MCP_BETA` remain.
- **Evidence:** `app/config.py`, `app/web/main.py`, `app/mcp_beta/*`, `tests/mcp_beta/test_isolation.py`; commit `6c2723c` (2026-10-20, 23:01 PT). Comments unchanged at `79658ad`. 2026.12.0: `app/config.py` (`product_name`, `MCP_ORIGINS`); `tests/mcp_beta/test_consent_choice.py`.
- **Status:** Open (documentation lag; the server's name was fixed on 2026-11-17, the comments were not) · re-checked at `e900315`: changed (narrowed)

<a id="d-02"></a>
### D-02

- **Stated:** A security or privacy finding from this review (details withheld from the public version until fixed).
- **Actual:** Withheld until fixed. Recorded privately on 2026-10-25 with its evidence and a proposed source fix.
- **Evidence:** Recorded privately.
- **Status:** Open — withheld until fixed

<a id="d-03"></a>
### D-03

- **Stated:** README pipeline: "source → body → exactly one authoritative role" and "writing → grounding validation → final application resume → independent quality evaluation".
- **Actual:** New evidence writes no Body/Atom (legacy only). On Live, grounding validation and the independent evaluator run only from measurement code; résumés come from the recruiter-selects flow. New evidence still writes no Body. The one write of new Atom rows since extraction is the US-spelling change, which copied atoms of legacy sources ([D-40](#d-40)).
- **Evidence:** `app/evidence/change.py`; `app/resume/recruiter_flow.py`; `app/pipeline/baseline.py`. 2026.12.0: `app/evidence/respell.py`.
- **Status:** Open (documentation lag) · re-checked at `e900315`: unchanged

<a id="d-04"></a>
### D-04

- **Stated:** `docs/test-inventory.md` (525 tests), `docs/backlog/import-a-resume.md` ("Not built"), `docs/known-defects.md` (2026-10-07), story V2-1065 ("not started"); `docs/reliability/` referenced in planning.
- **Actual:** Static count at `e900315` (same method as at `00eac95`): 4,244 test functions in 272 files ([M-142](04-metric-ledger.md#m-142)); at `00eac95` the same method gives 3,548 in 230 ([M-79](04-metric-ledger.md#m-79)). The 3,542 given here before came from a slightly different count ([D-60](#d-60)). The importer shipped 2026-10-05; the optimizer was built the day it was backlogged; `docs/reliability/` does not exist. The four stale texts and the missing `docs/reliability/` are unchanged.
- **Evidence:** Static count; commits `fb2caa7`, `cf27ec8`. `docs/` unchanged since 2026-10-24 apart from a new `docs/chat-read-access.md` ([D-29](#d-29)). 2026.12.0: `git grep -cE '^\s*(async )?def test_' -- 'tests/*.py'`.
- **Status:** Open (stale documents) · re-checked at `e900315`: unchanged (count corrected)

<a id="d-05"></a>
### D-05

- **Stated:** The importer's docstring: approval is "a POST behind a button on a page that showed the whole proposal first".
- **Actual:** Accept as is on a brought résumé records it as evidence with no proposal page. Accept as is now queues `evidence.record_resume` background work; still no proposal page.
- **Evidence:** `app/evidence/resume_import.py`; `app/evidence/guided_add.py` (`record_the_resume`). 2026.12.0: `app/operations.py` (`evidence.record_resume`).
- **Status:** Open · re-checked at `e900315`: unchanged

<a id="d-06"></a>
### D-06

- **Stated:** `stories.glue` docstring: "Proposes; writes nothing".
- **Actual:** It applies COMPOSE changes and retires fragments. Gap answers and assistant-approved pieces are now kept out of glueing (`stories.py`, `agent_submissions`); the docstring is unchanged.
- **Evidence:** `app/pipeline/stories.py`. 2026.12.0: `app/pipeline/stories.py`.
- **Status:** Open (docstring) · re-checked at `e900315`: unchanged

<a id="d-07"></a>
### D-07

- **Stated:** The capability registry says "a prompt holding the requirements is refused"; the writer's context package declares `demands`/`posting` forbidden.
- **Actual:** The declaration is never checked in the recruiter flow (each call is recorded as one undivided part); the only enforcement is a substring guard, which no test exercises. A unit test of prompt construction does assert the requirements are absent. The summary writer added on 2026-10-28 has its own guard, which a test exercises; the bullet writer's still has none ([A-12](03-claim-index.md#a-12), [A-83](03-claim-index.md#a-83)).
- **Evidence:** `app/capabilities.py`; `app/context/packages.py`; `app/resume/recruiter_flow.py`; `tests/resume/test_recruiter_flow.py`; `app/resume/main_summary.py` (`written`, `role_written`); `tests/resume/test_main_summary.py` (`test_a_writer_message_carrying_a_requirement_is_refused`).
- **Status:** Open · re-checked at `e900315`: unchanged

<a id="d-08"></a>
### D-08

- **Stated:** Writing policy V13/V14 attaches relation- and agency-preservation checks to bullets and summaries.
- **Actual:** Neither check runs on recruiter-flow output; they run only in the older flow and inside Fix. The checks also do not run on the bullets the subheadings step merges (step 8).
- **Evidence:** `app/resume/writing_policy.py`; `app/resume/recruiter_flow.py`. 2026.12.0: `app/resume/subheadings.py`.
- **Status:** Open · re-checked at `e900315`: unchanged

<a id="d-09"></a>
### D-09

- **Stated:** Project rule: "one writer pass, one editor pass, no loops"; the registry labels the flow "One writer pass, one editor pass".
- **Actual:** Bullets are drafted as finished lines, and only a bullet longer than two printed lines gets a second, tightening call. Summaries are planned, restated in plain words, briefed and written once, never rewritten or replaced. Editor corrections still get a verify read. Fix (person-pressed) rewrites lines up to twice and re-reviews; a missing summary can be written on its own from a person-pressed button, without a new review. The rule is interpreted, not literal. **Another writing step besides the writer and the editor:** the subheadings step (`5059157`, 2026-11-10; on every résumé since `540c7a0`, 2026-12-09) runs after the bullets are written and before the editor's one pass, and the editor reads the grouped résumé, merged lines included. Only the Group press on a résumé written before 2026-12-09 (`review.add_subheadings`) runs after that résumé's editor. Its step 8 has Claude Haiku write one bullet in place of each flagged set of similar bullets. The module records that the owner set this knowingly against the standing rules.
- **Evidence:** `CLAUDE.md`; `app/resume/recruiter_flow.py`; `app/resume/main_summary.py`; `app/resume/editor_review.py`; `app/resume/repair.py`; `app/operations.py` (`review.summary`); commits `77acb9c`, `ba6f332`, `62d4327`, `caa6460` ([A-11](03-claim-index.md#a-11), [A-84](03-claim-index.md#a-84), [A-90](03-claim-index.md#a-90)). 2026.12.0: `app/resume/subheadings.py` (module docstring, step 8); `app/resume/review.py`; commits `8b1036d`, `3157dac`.
- **Status:** Open — design decision to record · re-checked at `e900315`: changed

<a id="d-10"></a>
### D-10

- **Stated:** Project rule: "Ranking, selecting, filtering and deciding a state are Jev's job."
- **Actual:** Language models still select or decide in nine places: story selection for résumé bullets (by the owner's design of the recruiter-selects flow), the gap-panel "closes the gap" judgment, concept indexing, What's Next's fix kind deciding whether a shortfall counts as a gap, whether a posting line holds several asks (the owner's stated exception, 2026-10-27, [A-05](03-claim-index.md#a-05)), and an application question's kind (evidence, motivation, judgment, reflection or mixed), which code then uses to route the answer. The professional summary's stories are now classed by Jev first; the summary planner then chooses which of those each assertion cites. Three more places: (a) Claude Haiku decides subheading splits, combinations, which bullets merge and the last regrouping (owner-set); (b) each model reader's most-important list fixes the job's must-have checklist at its first reading, which carries evidence onto a new résumé and limits the page cut; (c) the job-summary reading (Claude Haiku) orders the posting's qualifications inside its own groups, and without a Required split decides which lines lead; the order is frozen and feeds the résumé (owner-chosen 2026-11-11, `ab49a99`; [A-125](03-claim-index.md#a-125)).
- **Evidence:** `app/resume/recruiter_flow.py`; `app/evidence/guided_add.py`; `app/pipeline/ingestion.py`; `app/evidence/job_gaps.py`; `app/pipeline/requirement_division.py` (`a41a455`); `app/apply/assist.py`, `app/documents/seeds/application_question_v1.md`; `app/resume/main_summary.py` (`classified`, `ba6f332`). 2026.12.0: `app/resume/subheadings.py`; `app/resume/review_work.py`; `app/resume/must_haves.py`; commits `1fbc854`, `d495757`, `5b764a2`, `5059157`, `6e3a3e4`; `app/journey/role_model.py` (`_ordered`, `ranked_demands`), commit `ab49a99`.
- **Status:** Open — partly deliberate · re-checked at `e900315`: changed

<a id="d-11"></a>
### D-11

- **Stated:** Application facts are "current facts" about the person (eligibility, availability, logistics).
- **Actual:** The pattern also matches technical requirements such as high availability, on-call incident response and export-control compliance programs, which are then never sent to reviewers. A second classifier used by the assessment disagrees with it on several phrasings (remote teams, hybrid cloud, certification programs). Since 2026-10-27 the second classifier also decides which lines the résumé review counts as gaps, so the disagreement reaches the review page's gap count too. The second classifier `is_structural` now also keeps lines off each reader's must-have checklist.
- **Evidence:** `app/resume/requirement_kinds.py`; `app/pipeline/demand_index.py` (`is_structural`); `app/evidence/job_gaps.py` (`of_view`); `tests/jobs/test_not_this_postings_asks.py`; commit `728f903`. 2026.12.0: `app/resume/review_work.py`.
- **Status:** Open — defect · re-checked at `e900315`: unchanged (wider reach)

<a id="d-12"></a>
### D-12

- **Stated:** The walkthrough docstring: its evidence is what "Jev chose".
- **Actual:** It reads the preparation's stored input, which holds the cosine candidate pool; Jev's chosen set is passed to the preparation call but never saved. Since 2026-10-25 no page links to the walkthrough ([D-39](#d-39)).
- **Evidence:** `app/journey/walkthrough.py`; `app/journey/prep.py`.
- **Status:** Open — defect · re-checked at `e900315`: unchanged

<a id="d-13"></a>
### D-13

- **Stated:** Discover's "Already applied" is a decision about an opening.
- **Actual:** It writes no opportunity status event, so the activity card misses it (the kit and extension do write one). Through both Discover redesigns `queue.act` still writes no status change. Seen before now labels such an opening "Applied", so Discover shows it applied while the activity card and Job Fit Performance never count it. The Apply tab's Mark as applied does write one.
- **Evidence:** `app/discovery/queue.py`; `app/apply/kit.py`. 2026.12.0: `app/discovery/queue.py` (`act`, `seen`); `app/web/templates/_job_apply.html`.
- **Status:** Open — defect · re-checked at `e900315`: unchanged (wider)

<a id="d-14"></a>
### D-14

- **Stated:** Years toward a requirement count only from what the person said (gap chat).
- **Actual:** Career Direction's role pages (the reading Tune my evidence used; the page itself was retired on 2026-10-30, [A-107](03-claim-index.md#a-107)) sum dated roles that Jev reads as that function; the two can disagree for the same person. In the gap chat, since `bebfc4c` the whole time in a role counts, with the role's dates ([K-26](03-claim-index.md#k-26)). Career Direction role pages still sum dated roles Jev reads as the function.
- **Evidence:** `app/evidence/requirement_parts.py`; `app/evidence/tune.py`; `app/web/tune.py` (`retired`); commit `a98124c`. 2026.12.0: `app/evidence/requirement_parts.py`; `app/evidence/tune.py`.
- **Status:** Open — inconsistency · re-checked at `e900315`: changed

<a id="d-15"></a>
### D-15

- **Stated:** *Ask your record*: "Code narrows and never widens."
- **Actual:** When the model returns neither field, the fallback is "sufficient".
- **Evidence:** `app/evidence/answer.py`.
- **Status:** Open — defect · re-checked at `e900315`: unchanged

<a id="d-16"></a>
### D-16

- **Stated:** `CE_MODEL_PROVIDER` selects the provider; a global spend ceiling bounds spend; `reserved_usd` records holds.
- **Actual:** No code reads `CE_MODEL_PROVIDER` (routing is by model-name prefix); the ceiling binds only on calls that declare an estimate; `reserved_usd` is never written. New stale defaults: the code falls back to `gpt-5-mini-2025-08-07` and the evaluator to `gpt-5`, both retired by OpenAI, while Live runs Claude Sonnet 5.5 through the host setting `CE_MODEL_DEFAULT` (since 2026-12-11; [D-49](#d-49)).
- **Evidence:** `app/governance/provider.py`; `app/governance/execution.py`. 2026.12.0: `app/config.py`.
- **Status:** Open (configuration debt) · re-checked at `e900315`: changed

<a id="d-17"></a>
### D-17

- **Stated:** A security or privacy finding from this review (details withheld from the public version until fixed).
- **Actual:** Withheld until fixed. Recorded privately on 2026-10-25 with its evidence and a proposed source fix.
- **Evidence:** Recorded privately.
- **Status:** Open — withheld until fixed

<a id="d-18"></a>
### D-18

- **Stated:** Code comments call the career world, work fit, discovery modules and first-five journeys "Beta only" / "an experiment on Beta".
- **Actual:** All are switched on for Live; only the Experience Labs and Claude research search remain Beta-only. Discovery comments and `app/web/journeys.py` no longer say "Beta only"; `app/web/work_fit.py` still says "Production has no way in" while `config.work_fit()` says it went to Live on 2026-10-21. Correctly Beta-only today: Experience Labs and the Claude research search.
- **Evidence:** `app/config.py` and module headers; Live switches (2026-10-25). 2026.12.0: `app/config.py`; `app/journeys.py`; `app/web/work_fit.py`; `app/web/nav.py`.
- **Status:** Open (documentation lag) · re-checked at `e900315`: unchanged (for work fit)

<a id="d-19"></a>
### D-19

- **Stated:** `assessment.py` refers to "the real recruiter and hiring manager".
- **Actual:** These are the app's model reviewer personas, not people; calibration is model-vs-model and not joined to real outcomes. Job Fit Performance (`f7ca37b`, 2026-11-12) shows fit bands beside real outcomes; it is a display, not a calibration. Since `2f8d2bf` reader calls are worded as likelihoods.
- **Evidence:** `app/pipeline/assessment.py`; `app/resume/coverage_review.py`. 2026.12.0: `app/journey/fit.py`.
- **Status:** Open (wording) — named in every metric that uses them · re-checked at `e900315`: unchanged

<a id="d-20"></a>
### D-20

- **Stated:** `provenance.py`: every prompt that carries earlier text labels it there.
- **Actual:** The apply-kit answer drafts, the living résumé and the application chat label earlier text their own way and are outside the tested rule. The living résumé still labels earlier turns its own way. Also outside the rule: the interview reminders' preparation (`reminder_prep`, `6607a84`), which labels earlier material its own way, the coach's work parse, the job summary, résumé subheadings and Optimize my search.
- **Evidence:** `app/context/provenance.py`; `app/apply/kit.py`; `app/career_conversation.py`; `app/apply/assist.py`; `app/documents/seeds/application_chat_v1.md`. 2026.12.0: `app/context/provenance.py`; `app/documents/seeds/reminder_prep_v1.md`; `app/career_conversation.py`.
- **Status:** Open · re-checked at `e900315`: unchanged (more policies outside)

<a id="d-21"></a>
### D-21

- **Stated:** A résumé run's recorded cost is its cost; stage latency is recorded per call.
- **Actual:** Run cost is an account-wide before/after ledger difference (concurrent work inflates it: mean $0.187 vs $0.11 in attributable résumé calls); per-call seconds are NULL for the writer, selector and reviewer stages, and for the summary calls added on 2026-10-28, whose step times are kept only in the run's phases. Interview-coach turns store no wall-clock seconds on the turn (the application chat stores them), and the application chat's rejections of a named version of what the person told (`stands_alone`) are only logged, so their rate cannot be measured. A billed answer the app couldn't use now records its cost (`7f66c13`). The reviewer now runs only on the person's press (`173274d`) and still records no per-call seconds.
- **Evidence:** `app/resume/pipeline.py`, `app/resume/drafting.py` (`_spend`); `app/resume/main_summary.py`; `app/journey/coach.py`; `app/apply/assist.py`; Live telemetry 2026-10-21..24 and 2026-10-31. 2026.12.0: `app/governance/execution.py`.
- **Status:** Open — measurement gap · re-checked at `e900315`: changed

<a id="d-22"></a>
### D-22

- **Stated:** ORM models declare single-column natural keys.
- **Actual:** The database enforces per-account keys (15 constraints re-scoped); the `account_id` column is in none of the evidence or chronology models; tables added since declare it in their own models.
- **Evidence:** `app/models/evidence.py`, `app/models/chronology.py`; migration `f1b6c284a9e3`. 2026.12.0: `app/models/evidence.py`; `app/models/chronology.py`; `app/models/piece_context.py`.
- **Status:** Open (model/schema drift) · re-checked at `e900315`: unchanged in substance; reworded

<a id="d-23"></a>
### D-23

- **Stated:** Headers in `career_switch.py` and `requirement_filter.py` say Jev costs $0.
- **Actual:** Jev has been priced at $0.042 per million input tokens since 2026-10-14.
- **Evidence:** `app/journey/career_switch.py`; `app/pipeline/requirement_filter.py`; `app/governance/jev.py`.
- **Status:** Open (comments) · re-checked at `e900315`: unchanged

<a id="d-24"></a>
### D-24

- **Stated:** The 2026-07-08 Application layer described cover letters, executive biography, outreach, networking, application packages, promotion packets, performance reviews and a learning engine.
- **Actual:** Of those, only résumés, interview preparation and opportunity analysis were built as products; cover letters exist only as drafted answers inside Greenhouse apply kits; networking exists only as connections import and a message draft. Since then, application answers are also written in the application chat (2026-10-27), and Growth action plans (2026-10-30) suggest outcomes and milestones for stated limits; neither is a learning engine.
- **Evidence:** Predecessor `application/` documents; current code; `app/apply/assist.py`; `app/evidence/growth_plans.py`.
- **Status:** Historical — superseded scope · re-checked at `e900315`: unchanged

<a id="d-25"></a>
### D-25

- **Stated:** The résumé flow's own descriptions: the `recruiter_flow.py` module docstring says every section (the executive summary, each role's summary, each role's bullets) is written in the same four steps and "the writer tightens exactly what was kept"; the `main_summary.py` docstring says only the professional summary changes and the role summaries "stay the summary tool's", in three sentences of who, how they operate and how the career progressed; the capability registry (`summary_tool`), the context declaration (`resume_summary_tool`), the seed registration and the `test_main_summary.py` docstring and two test names say the summary is placed only when Jev supports every sentence, otherwise the summary tool's stays; the run trace says "the writer writes the summaries, then the bullets".
- **Actual:** Only bullets go through the four steps, and only bullets over 220 characters are tightened ([A-91](03-claim-index.md#a-91)). Both summaries come from the positioning tool ([A-82](03-claim-index.md#a-82), [A-85](03-claim-index.md#a-85)), in the parts who and the problems they solve, scope, current work, and are placed as written ([A-84](03-claim-index.md#a-84)); `summary_tool.write` has no caller; the tests check the `accepted` label. The bullets come first and the summaries are written beside them, with their counts in the enrichment phase. The `main_summary` docstring also omits the earlier-work phrase added 2026-12-15 (`c89ba7e`, `0c126a5`). The capability registry still says the recruiter "then picks which drafts to keep" and lists the page fit before the editor and the readers (now: subheadings, editor, page fit; readers on press); its page-fit entry says "at most 8 cuts", which only the plain fit is capped at; the `subheadings.py` docstring still says "Remove puts back every bullet", with no route. The comment at `review.py` step 3b says the summaries, bullets, cut and editor are all written before subheadings are placed; on the recruiter flow, Live's, the review's own editor does not run and the editor's one pass comes after the review (`pipeline._edit`), so subheadings are placed before it.
- **Evidence:** `app/resume/recruiter_flow.py` (module docstring); `app/resume/main_summary.py` (docstring, `PARTS`); `app/capabilities.py` (`summary_tool`); `app/context/packages.py` (`resume_summary_tool`); `app/documents/seed.py`; `tests/resume/test_main_summary.py`; `app/models/resume_generation.py` (`RECRUITER_LABELS`); `app/web/templates/partials/resume_trace_rows.html`; commits `ba6f332`, `2ac4c41`, `62d4327`, `77acb9c`. 2026.12.0: `app/resume/main_summary.py`; `app/capabilities.py`; `app/resume/subheadings.py`; `app/resume/review.py` (step 3b comment); `app/resume/pipeline.py` (`_edit`, after `review.run`).
- **Status:** Open (documentation lag) · re-checked at `e900315`: unchanged (wider)

<a id="d-26"></a>
### D-26

- **Stated:** The summary tests count toward the suite as tests of the résumé flow: `tests/resume/test_summary_tool.py` and the summary tests in `tests/resume/test_recruiter_flow.py`.
- **Actual:** Most of them exercise the four-step summary branch of `recruiter_flow.section` and `summary_tool.write`, which no Live path has called since 2026-10-28 ([A-101](03-claim-index.md#a-101)). The suite's size overstates its coverage of live behavior.
- **Evidence:** `tests/resume/test_summary_tool.py`; `tests/resume/test_recruiter_flow.py` (`test_the_writer_sees_stories_and_its_own_draft_never_the_recruiter`, `test_a_tightened_summary_fits_the_readability_check_by_its_shape`); no caller of the summary kinds of `section()` or of `summary_tool.write` at `79658ad`.
- **Status:** Open (test debt) · re-checked at `e900315`: unchanged

<a id="d-27"></a>
### D-27

- **Stated:** The `model_assignments` seed names Claude Haiku for six stages added since 2026-10-25 (requirement division, application question, application chat, role understanding, Growth plan, Growth chat), and a test asserts Haiku for both Growth stages.
- **Actual:** The assignments document is created from the seed only where none exists and is "never republished from the seed file afterwards"; a seed change reaches an existing database only when someone sets it in Admin › Models. On Live the first calls of two new stages ran on gpt-5-mini before the assignment was set by hand: 1 of 20 application-chat calls and 2 of 21 requirement-division calls ([M-68](04-metric-ledger.md#m-68), [M-67](04-metric-ledger.md#m-67)). The résumé summaries and the career journey have no assignment and run on the default model (gpt-5-mini on Live until 2026-12-11). The Growth stages had no Live call by 2026-10-31, so their Live model is unverified; the test reads the seed, not the document in force. `ensure_seeded` still never republishes. The seed names 26 tasks, 17 on Claude Haiku 5.5 (new: résumé subheadings and the job summary) and 9 with no model whose recommendation is still gpt-5-mini. The coach's work parse, the reminders' preparation and Optimize my search have no entry and run on the default. Since 2026-12-11 that default is Claude Sonnet 5.5 by host setting; the code's built-in default and `.env.example` still name gpt-5-mini.
- **Evidence:** `app/governance/models.py` (`ensure_seeded`); `app/documents/seeds/model_assignments_v1.md`; `experiments/application_chat_log.md` (the assignment "never reached the document in force"); `tests/evidence/test_growth_plans.py::test_the_policy_asks_for_evidence_and_small_milestones_and_both_calls_are_haiku`; read-only Live query 2026-10-31. 2026.12.0: `app/documents/seeds/model_assignments_v1.md`; `app/config.py`; `tests/evidence/test_growth_plans.py`.
- **Status:** Open (configuration: the seed and each database diverge by design) · re-checked at `e900315`: changed

<a id="d-28"></a>
### D-28

- **Stated:** Product 03: governance is "the only path to any model, Jev, embedding, search or scrape call"; every such call writes a `model_execution` row ([P-03](03-claim-index.md#p-03)).
- **Actual:** The GitHub portfolio reads GitHub's public API directly through `httpx` and writes no `model_execution` row; the capability `portfolio_read` declares only the `embedding` stage. The reads are free and carry no credential. Discover's ATS reads, by contrast, are recorded as `job_board_fetch` ([P-36](03-claim-index.md#p-36)). New outside calls are recorded: Apify site search (`site_search`), the career-site index (`career_site_index`) and Tavily (`company_search`).
- **Evidence:** `app/portfolio.py` (`_get`); `app/capabilities.py` (`portfolio_read`); `app/discovery/fetch.py` (`STAGE`); Live telemetry 2026-10-31 (`job_board_fetch` rows present, no GitHub rows). 2026.12.0: `app/discovery/site_search.py`; `app/discovery/indexed.py`; `app/governance/web_search.py`.
- **Status:** Open (documentation and measurement gap) · re-checked at `e900315`: unchanged for GitHub

<a id="d-29"></a>
### D-29

- **Stated:** `docs/chat-read-access.md` on Live: career themes and major outcomes are kept apart by design at `/evidence/themes` and `/evidence/outcomes`, enforced by `tests/structural/test_evidence_backend_boundary.py`.
- **Actual:** On Live those pages, their models and that test don't exist ([A-100](03-claim-index.md#a-100)); the document is Beta's, copied unchanged.
- **Evidence:** `docs/chat-read-access.md`; `tests/structural/` holds only `test_authority_boundaries.py` at `79658ad`; commit `8edc02a`.
- **Status:** Open (documentation lag) · re-checked at `e900315`: unchanged

<a id="d-30"></a>
### D-30

- **Stated:** Settings › Portfolio offers three uses for an approved repository, one of them "Career Navigator, for my preparation".
- **Actual:** Nothing reads that level: such a repository's artifacts are read and stored but used nowhere. Only `sharing == "public"` is ever queried ([A-122](03-claim-index.md#a-122)).
- **Evidence:** `app/models/portfolio.py` (`SHARING`, `SHARING_LABEL`); `app/portfolio.py` (`served`).
- **Status:** Open — product gap · re-checked at `e900315`: unchanged

<a id="d-31"></a>
### D-31

- **Stated:** CLAUDE.md: "Reviewers, editors and checks may detect and report a defect. Nothing may rely on them to repair it."
- **Actual:** In the interview coach, approving a draft that the Jev line check reads as unsupported marks the draft stale and the coach writes it again ([A-64](03-claim-index.md#a-64)). The application chat, by contrast, only reports unsupported lines ([A-73](03-claim-index.md#a-73)). A second route to a redraft since `563917f` (2026-11-15): an out-of-date draft is said to be, with the claims it lacked, for the whole draft to be written again.
- **Evidence:** `app/journey/coach.py` (`prepare`); `tests/journey/test_verified_answers.py::test_approving_an_answer_with_an_untraced_line_rewrites_it`; commit `c91793c` (2026-10-25). 2026.12.0: `app/journey/coach.py` (`state_part`).
- **Status:** Open — design decision to record · re-checked at `e900315`: changed

<a id="d-32"></a>
### D-32

- **Stated:** The coach's own descriptions: the capability registry labels coach routing (`coach_route`) as rules, "By the words of the message", and the `coach.mode` docstring says "by code"; `UNGOVERNED_STAGES["interview_coach_line"]` says Jev is asked "about one posting line and one line of a draft"; the `heard.py` docstring gives readings for two calibration messages; the `rounds.py` docstring says "Reading their words is code's".
- **Actual:** `coach.mode` routes on Jev's readings of what the message means since `0018434` ([A-66](03-claim-index.md#a-66)). The line check reads the cited claims' words against the draft line (and, for reason lines, whether it is a fair inference); no posting line is read. The calibration readings in the commit and the test's fixed data differ from the docstring's ([M-73](04-metric-ledger.md#m-73)). In rounds, an interview's outcome and the next interview's kind are Jev's readings, dates are code's, and who the next interview is with is the coaching model's reading, shown on the card for Save. `heard.py` gained five readings in `QUESTIONS` (`work`, `coaching`, `names`, `missed`, `another`) and a three-question `EXAMPLE` set (`decided`, `weighed`, `result`) while its docstring gives only the 2026-10-27 readings.
- **Evidence:** `app/capabilities.py` (`coach_route`); `app/journey/coach.py` (`mode`); `app/governance/execution.py`; `app/journey/heard.py`; `app/journey/rounds.py`; commits `0018434`, `291517d`, `a81cf41`. 2026.12.0: `app/journey/heard.py`.
- **Status:** Open (documentation lag) · re-checked at `e900315`: unchanged (lag grew)

<a id="d-33"></a>
### D-33

- **Stated:** Commit `0018434`: what a message means is "never matched against phrase lists"; code reads only "the app's own messages, dates, footnote numbers, the question mark".
- **Actual:** Word lists still read the person's words when a dispute must be pinned to one line: words for both or all, for first or second, for footnote, line, sentence or claim, overlap with a role's name, and "previous" or "latest" message or draft.
- **Evidence:** `app/journey/coach.py` (`_BOTH`, `_PICK`, `_POINTS`, `_chosen_option`); `app/journey/answer.py` (`_WHICH`).
- **Status:** Open (minor) · re-checked at `e900315`: unchanged

<a id="d-34"></a>
### D-34

- **Stated:** The `JobStatement` docstring: the person's words are kept "for this opportunity and read again by its preparation"; the table has a `turn_id` column.
- **Actual:** `turn_id` is never written (the only writer passes none), so a statement cannot be traced to its turn. The application chat reads stated reasons from every opportunity, not only this one (deliberate, `7518723`), which the docstring does not say ([A-70](03-claim-index.md#a-70)).
- **Evidence:** `app/models/journey.py` (`JobStatement`); `app/evidence/chat.py` (the call to `keep_words`); `app/apply/assist.py`; commits `05b0624`, `7518723`.
- **Status:** Open (provenance gap and docstring lag) · re-checked at `e900315`: unchanged

<a id="d-35"></a>
### D-35

- **Stated:** The opportunities pane's design (`05abced`): gap counts are kept so pages don't pay for counting ([M-76](04-metric-ledger.md#m-76)).
- **Actual:** Page renders call `job_gaps.counted` → `themes.group`, which embeds the gap texts and asks Jev about close pairs not already answered (paid `embedding` and Jev calls) on an in-process cache miss. If the grouping fails it is logged and each requirement counts as its own gap, so the page can show a different count from the chat without saying why ([A-78](03-claim-index.md#a-78)). The opportunity page now computes the theme count on every render of an assessed job though neither workspace tab shows it; the résumé page and the review page do show it.
- **Evidence:** `app/evidence/job_gaps.py`; `app/evidence/themes.py`; `app/journey/standing.py`; commits `05abced`, `798fbf9`. 2026.12.0: `app/web/journey.py`; `app/web/main.py` (`_course`); `app/evidence/job_gaps.py` (`gap_count`).
- **Status:** Open (cost and consistency) · re-checked at `e900315`: changed

<a id="d-36"></a>
### D-36

- **Stated:** The evidence chat reports, beside every proposal, any figure the person never said ([K-25](03-claim-index.md#k-25)).
- **Actual:** Offers made in the application chat are stored with no findings: the figure check is not run on them. Only the check that the named version keeps every word they said guards the text ([A-75](03-claim-index.md#a-75)). Since `2d78c0d` (2026-11-13) the coach's record cards come from its evidence tools, also with no findings; code instead drops a fact whose words aren't in the reply and replaces a figure-adding restatement with the person's words, and neither is recorded ([D-46](#d-46)). The figure check runs on coach offers only when the tools did not run.
- **Evidence:** `app/apply/assist.py` (`_stored`, `stands_alone`); `app/evidence/chat.py` (`check`). 2026.12.0: `app/evidence/chat.py`; `app/journey/coach_work.py` (`_admit`).
- **Status:** Open (minor) · re-checked at `e900315`: changed

<a id="d-37"></a>
### D-37

- **Stated:** `career_journey.py`: the journey is written from "every story of it a résumé may use (not retired, not flagged)".
- **Actual:** It leaves out only stories the person flagged, not those the deterministic reading flags; the résumé flow leaves out both ([K-17](03-claim-index.md#k-17), [A-86](03-claim-index.md#a-86)).
- **Evidence:** `app/evidence/career_journey.py` (`roles`); `app/evidence/instance_gap.py` (`is_flagged`).
- **Status:** Open — defect · re-checked at `e900315`: unchanged

<a id="d-38"></a>
### D-38

- **Stated:** Commit `61362ff` (closing the polish experiment): "the summary writer's changes stay on Beta, unpromoted".
- **Actual:** Those summary-prompt changes are in Live's `resume_summary_tool_v1.md`: Live was rebuilt from Beta's commits by cherry-pick ([P-37](03-claim-index.md#p-37)), and the seed is identical on Live `79658ad` and Beta. The prompt was rewritten again by `7411d3f` and `77acb9c`. The seed was rewritten four more times (`4a8e126`, `c4660d1`, `c89ba7e`, `0c126a5`). Beta and Live have run the same `resume_summary_tool_v1.md` since 2026-12-14, so "stay on Beta" no longer describes a difference.
- **Evidence:** `app/documents/seeds/resume_summary_tool_v1.md` (identical at Live `79658ad` and Beta `c1befd7`); commits `61362ff`, `7411d3f`, `77acb9c`. 2026.12.0: `app/documents/seeds/resume_summary_tool_v1.md`.
- **Status:** Open (record lag; moot for current code) · re-checked at `e900315`: the record lag stands, now moot for the code

<a id="d-39"></a>
### D-39

- **Stated:** Starting a round preparation, Quick answers and the guided walkthrough are current interview features ([A-52](03-claim-index.md#a-52)–[A-54](03-claim-index.md#a-54) in release 2026.10.0); their routes are still served, and Quick answers is still listed among the page's children.
- **Actual:** Their only entry points were in the "Navigate the interview" card, which was removed on 2026-10-25 so the interview coach leads Interview Prep ([A-71](03-claim-index.md#a-71)). No page posts to or links to them, except the quick-answer chat's own way back. An earlier preparation still shows.
- **Evidence:** `app/web/templates/journey.html`; `app/web/journey.py`; `app/web/walkthrough.py`; `app/web/nav.py` (`CHILDREN`); commit `2c05495`.
- **Status:** Open — product gap (keep, link again or retire) · re-checked at `e900315`: unchanged

<a id="d-40"></a>
### D-40

- **Stated:** [K-11](03-claim-index.md#k-11): one module constructs authoritative evidence rows, and a test fails the build otherwise.
- **Actual:** The US-spelling change writes new Source, Atom, Claim and EventClaim rows in `app/evidence/respell.py` itself, by copying each row's class. The text scan for `Source(` and the others cannot see this. It records its own RESPELL Change Document with a frozen contract, but it bypasses `change.propose`/`apply` and the evidence contract's inspection.
- **Evidence:** `app/evidence/respell.py` (`_copy`, `apply`); `tests/evidence/test_change_document.py` (boundary scan).
- **Status:** Open (test gap; the boundary is still a text scan)

<a id="d-41"></a>
### D-41

- **Stated:** Commit `e16ec17`: a merge card joins a piece saved beside its same work into it.
- **Actual:** The app saves and shows a merge card but has no code that creates one. The cards used on Live came from a one-off script outside the repository. A same-work piece saved apart from now on can be joined only if such a card is made by hand; prevention ([K-38](03-claim-index.md#k-38)) is in the app.
- **Evidence:** grep for producers of `absorbs` in `app/` and `scripts/`: none; `app/evidence/chat.py` (`absorbs`).
- **Status:** Open — product gap

<a id="d-42"></a>
### D-42

- **Stated:** [K-25](03-claim-index.md#k-25): the evidence chat reports any figure in a proposal the person never said.
- **Actual:** A statement approved from a connected assistant is the assistant's wording. Its spans are verbatim of that statement, and no code compares it with the person's quoted words (the excerpt is optional). The card asks the person to use the quote to check what the assistant based its draft on.
- **Evidence:** `app/mcp_beta/submissions.py` (`_supplied`, `_add`); `tests/mcp_beta/test_submissions.py`.
- **Status:** Open (minor; same family as [D-36](#d-36))

<a id="d-43"></a>
### D-43

- **Stated:** The owner's rule for additions (2026-10-22): an addition goes to the role the person chose, never the chat's guess alone.
- **Actual:** **Approve all pending** approves every counted pending submission, including any on later pages (25 a page) the person has not seen. Those rows are filed under the assistant's suggested job when it names one of the person's jobs. Rows shown on the page carry the person's choice.
- **Evidence:** `app/mcp_beta/submissions.py` (`approve_all`); `app/web/agent_evidence.py` (`PAGE_SIZE`); `tests/mcp_beta/test_submissions.py`.
- **Status:** Open (minor; only with more than 25 pending)

<a id="d-44"></a>
### D-44

- **Stated:** [K-05](03-claim-index.md#k-05): one function defines eligible: not retired.
- **Actual:** Until `195a4be` (2026-12-14) the résumé's alternates fill never checked retirement, so retired stories could reach the writer: found 2026-11-09, when 8 of the 24 stories given to the writer for one job were retired ([M-99](04-metric-ledger.md#m-99)).
- **Evidence:** `app/resume/drafting.py` (`_fill_with_alternates`); `tests/pipeline/test_stories.py` (`test_a_retired_story_is_never_an_alternate`).
- **Status:** **Fixed** `195a4be` (2026-12-14)

<a id="d-45"></a>
### D-45

- **Stated:** [H-03](03-claim-index.md#h-03): a model may propose; only a person may approve. Evidence changes at a person's press.
- **Actual:** The US-spelling change rewrote the spelling of 63 sources' text on Live on the owner's written approval, run by an agent's script with no in-app press or per-item review. It changed spelling only, made no model call, retired rather than deleted, and can be reproduced ([K-37](03-claim-index.md#k-37)).
- **Evidence:** `app/evidence/respell.py` (contract rule "only on the person's say-so"); `f909ddb`; session record `british-spelling-respell`.
- **Status:** Deliberate — named exception

<a id="d-46"></a>
### D-46

- **Stated:** The project rule: checks detect and report; a catch-and-repair step is named as one.
- **Actual:** `coach_work._admit` silently discards any parsed fact whose words aren't in the person's reply and replaces a restatement that adds a figure with the person's words. The docstring names it, but no count or record is kept, so how often the parse stage invents facts or figures cannot be measured.
- **Evidence:** `app/journey/coach_work.py` (`_admit`); `2d78c0d`.
- **Status:** Open (minor; measurement gap)

<a id="d-47"></a>
### D-47

- **Stated:** The ten-year rule: a role that ended more than ten years ago never counts toward a requirement.
- **Actual:** By the owner's scope ("Gaps and Navi only") the résumé review's standing, Navi, the must-haves and the summary apply it; the Job Fit assessment and its tab do not. One requirement can read as met on Job Fit (by an old role) and as a gap on the résumé review.
- **Evidence:** `app/evidence/old_roles.py`; no reference in `app/journey/workspace.py`, `app/evidence/job_gaps.py`, `app/pipeline/`.
- **Status:** Open — inconsistency by scope (like [D-14](#d-14))

<a id="d-48"></a>
### D-48

- **Stated:** The background-work description of `review.subheadings` says "headings only; no bullet is cut, moved or written"; the `resume_subheadings` context declaration describes one call naming each group's heading.
- **Actual:** The step cuts the least important bullets to fit the page and rewrites flagged sets of similar bullets as one (step 8). The declaration's required and forbidden lists still describe the one-call design. `remove_subheadings` is no longer reached by any route.
- **Evidence:** `app/operations.py` (`review.subheadings`); `app/resume/review.py`; `app/resume/subheadings.py`; `app/context/packages.py` (`resume_subheadings`).
- **Status:** Open (minor; text and dead code)

<a id="d-49"></a>
### D-49

- **Stated:** The default, the recommendations and the choices on Admin › Models name a working model.
- **Actual:** `model_default()` falls back to `gpt-5-mini-2025-08-07` when unset; `.env.example` sets that model and `CE_MODEL_PROVIDER=openai`; the seed's starred recommendation is gpt-5-mini for 9 tasks, with reasons saying résumé work stays on gpt-5-mini; Admin › Models still offers gpt-5 and gpt-5-mini. OpenAI retired them on 2026-12-11.
- **Evidence:** `app/config.py` (`model_default`); `.env.example`; `app/documents/seeds/model_assignments_v1.md`; `app/governance/models.py` (`options`).
- **Status:** Open (configuration debt; reported to the owner 2026-12-11, not changed)

<a id="d-50"></a>
### D-50

- **Stated:** [P-16](03-claim-index.md#p-16): the independent evaluator is dormant but runnable.
- **Actual:** Its model setting (`CE_MODEL_EVALUATOR`, default `gpt-5`) names a retired model, so the quality-evaluation protocol, experiment hypotheses and the optimize and equivalence tools fail until it is changed.
- **Evidence:** `app/config.py` (`evaluator_model`); `app/governance/models.py`.
- **Status:** Open

<a id="d-51"></a>
### D-51

- **Stated:** The seed: "The reviewer stays the same so every résumé's verdict can be compared with every other's. Change it deliberately, not for cost." The assessment thresholds were calibrated against those reviewers ([M-13](04-metric-ledger.md#m-13)–[M-15](04-metric-ledger.md#m-15)).
- **Actual:** Since 2026-12-11 the recruiter and hiring-manager readers run on Claude Sonnet 5.5 (no assignment, so the default), so verdicts before and after that date come from different models. No re-calibration is recorded.
- **Evidence:** seed entry `resume_coverage_review` (recommendation only); [P-40](03-claim-index.md#p-40).
- **Status:** Open (measurement continuity)

<a id="d-52"></a>
### D-52

- **Stated:** Product 04 and 05: a model change goes through Admin › Models (a new document version recording who and why), and model check is the routing loop.
- **Actual:** The largest routing change since (gpt-5-mini to Claude Sonnet 5.5 for every unassigned task) was a host setting: no document version, no model check, no Beta check, no full suite, by the owner's choice under a provider retirement. It needed a code fix the same hour ([P-42](03-claim-index.md#p-42)).
- **Evidence:** `app/config.py` (`model_default`); session record `default-model-claude-sonnet`.
- **Status:** Open (process; recorded)

<a id="d-53"></a>
### D-53

- **Stated:** The owner's rule (2026-12-11): every model has a working failover from another provider.
- **Actual:** None exists; a Claude refusal or a provider outage fails the run. The owner put the work on hold the same day.
- **Evidence:** `app/governance/provider.py`; session record `model-failover-always`.
- **Status:** Planned (on hold by the owner)

<a id="d-54"></a>
### D-54

- **Stated:** Jev decides states and selections.
- **Actual:** A refused Jev reading (for example, prepaid credits used up) is recorded as a failed $0 row and returned as "no answer"; nothing marks the run, so a run can complete on refused readings. On 2026-12-12 a Beta preparation run completed with 604 refused readings, and an agent reported refused readings as results before correcting it. The failed-calls alert detects; nothing stops.
- **Evidence:** `app/pipeline/stories.py`; `app/journey/heard.py`; session record `jev-credits-refusals`.
- **Status:** Open (known defect; not asked to fix)

<a id="d-55"></a>
### D-55

- **Stated:** Alerts cover overdue work.
- **Actual:** `scripts/alerts.py` reads failed or abandoned work, work running over 30 minutes, failed calls, daily spend and an optional host script; no rule reads work waiting in the queue. On 2026-12-08 the runner claimed nothing for about 12 hours while reporting itself running.
- **Evidence:** `scripts/alerts.py`; commit `ec27aee`.
- **Status:** Open (detection gap; the cause was fixed at the source, `ec27aee`)

<a id="d-56"></a>
### D-56

- **Stated:** Product 02 §11 and [P-03](03-claim-index.md#p-03): costs are measured charges, never estimates.
- **Actual:** Apify-backed searches (the career-site index, and since 2026-12-10 the job-board site search on Live) write `cost_usd` as pages or jobs times the plan's list price, labeled as estimated; the provider's bill is reconciled later only onto the discovery run's summary, not onto the ledger row.
- **Evidence:** `app/discovery/site_search.py`; `app/discovery/indexed.py`.
- **Status:** Open (measurement; the estimate is an upper bound)

<a id="d-57"></a>
### D-57

- **Stated:** Product 02 §10 and 06, [P-11](03-claim-index.md#p-11), [P-15](03-claim-index.md#p-15): Live only after the full suite passes on that exact code.
- **Actual:** `deploy.sh` runs no tests. Since about 2026-12-08 every recorded full run had 3, later 5, known failures that also fail on unchanged Live code against the local test database; their cause is not recorded. The suite for `3bb67d8` (Live before `e900315`) ran on its parent `af84408` plus `tests/discovery`. The 2026-12-11 schema fix went to Live with targeted tests only, on the owner's word; three 2026-12-15 Live deploys name no suite run in the records.
- **Evidence:** `scripts/deploy.sh`; session records `beta-live-unified`, `background-runner-process`, `default-model-claude-sonnet`.
- **Status:** Open (process; the five failures are unexplained)

<a id="d-58"></a>
### D-58

- **Stated:** Commit `609d840` (2026-10-29): `main` becomes the integration branch for coordinated agent work.
- **Actual:** `main` has not moved since 2026-10-29 and is not an ancestor of Live; work branches from the last Live branch.
- **Evidence:** `git log -1 origin/main`; `git merge-base --is-ancestor`.
- **Status:** Open (record lag)

<a id="d-59"></a>
### D-59

- **Stated:** [P-04](03-claim-index.md#p-04): Claude calls cache stable prompt parts to pay a tenth for them.
- **Actual:** On the first Live résumé on Claude Sonnet 5.5 the five summary calls ran in parallel with about 14k input tokens each and 0 cache reads, so each paid the cache-write premium; they were $0.18 of the run's $0.33.
- **Evidence:** session record `default-model-claude-sonnet`.
- **Status:** Open (cost; one run)

<a id="d-60"></a>
### D-60

- **Stated:** [P-15](03-claim-index.md#p-15) and [D-04](#d-04): 3,542 test functions at `00eac95`.
- **Actual:** A static recount at `00eac95` gives 3,548 in 230 files ([M-79](04-metric-ledger.md#m-79) already says 3,548).
- **Evidence:** `git archive 00eac95 tests` + the same grep.
- **Status:** Corrected in this release

<a id="d-61"></a>
### D-61

- **Stated:** The running-jobs check before a Live deploy.
- **Actual:** A job preparation's `running` state also covers runs waiting for the person's next step; on Live 12 such rows from 2026-10-13 → 11-24 still read "running". In-flight work is judged by background work and `python -m app.operations --running` instead.
- **Evidence:** session records `background-runner-process`, `beta-live-unified`.
- **Status:** Open (data hygiene; minor)

<a id="d-62"></a>
### D-62

- **Stated:** Commits `80b647a`, `66afc77`: the fit summary quotes each requirement whole and no quote on the Job Fit tab is cut short; the chat keeps text whole ("Nothing is ever cut").
- **Actual:** The fit summary's to-confirm and years sentences still cut quotes at 80 characters with "…" (the test passes no facts, so it never reaches that path). The job chat's gap lists cut requirement text at 110–130 characters, and the bullet card cuts "For …" at 140 and "In place of …" at 200. Messages and proposals are kept whole.
- **Evidence:** `app/journey/workspace.py` (`summary`, `_short`); `app/web/templates/evidence_chat.html`; `tests/journey/test_opportunity_workspace.py` (`test_the_fit_summary_quotes_each_requirement_whole`).
- **Status:** Open — defect (display)

<a id="d-63"></a>
### D-63

- **Stated:** Since `c2074cf` the press is "Assess my fit" on the Job Fit tab.
- **Actual:** Pages still say "Chart My Course": the failed loading bar, the résumé page's "Chart My Course's estimate" and Discover settings. The old "About the role" template is orphaned: no route or caller renders it.
- **Evidence:** `app/pipeline/assessment.py` (`STOPPED`); `app/web/templates/_written_for.html`, `discover_settings.html`, `job_course.html`.
- **Status:** Open (wording)

<a id="d-64"></a>
### D-64

- **Stated:** The project rule: one writer pass, one editor pass, no other rewriting stage; every résumé line meets the quality bar.
- **Actual:** Navi's bullets go onto the résumé as the person's edits, outside the writer and editor passes. Code checks only an unstated figure and the length; the editor and the written checks don't run on them.
- **Evidence:** `app/resume/review_bullets.py`; `app/evidence/chat.py` (`_use_bullet`); `CLAUDE.md`.
- **Status:** Open — design question, not decided

<a id="d-65"></a>
### D-65

- **Stated:** Commit `ed2fe52`: a catch-all such as "other duties as assigned" is not a requirement.
- **Actual:** The filter is asked only on a posting's first reading, so postings read before 2026-12-16 keep such lines. A hand repair that changes requirements must also restamp the freeze, or the next press is refused.
- **Evidence:** `app/pipeline/requirement_filter.py`; `tests/jobs/test_requirement_filter.py` (`test_never_after_the_first_reading`).
- **Status:** Open (scope)

<a id="d-66"></a>
### D-66

- **Stated:** Search my record for this: the owner asked Navi to "double check and prove there isnt".
- **Actual:** It reads only the five pieces closest by embedding; a piece that says it in other words outside those five is never read. "% match" is Jev's probability that the piece already says it, not a closeness score.
- **Evidence:** `app/evidence/record_search.py` (`CLOSEST`).
- **Status:** Open (stated limit; the card names the five it read)

<a id="d-67"></a>
### D-67

- **Stated:** "A reader who read the résumé decides its call" (`seats` docstring).
- **Actual:** In `seats`, the loop reassigns its parameter `read` (the readings) to a list on the first seat that did not decide. If the recruiter's reading failed or did not decide while the hiring manager's did, the hiring manager's own call is replaced by the estimate (its "no" items still count). The test reaches this path (a hiring-manager reading alone) but passes only because the estimate there also says forward; the case where both readers decide is not tested. Confirmed by reading the code at `e900315`.
- **Evidence:** `app/pipeline/assessment.py` (`seats`, `reading`); `tests/jobs/test_assess_first.py` (`test_a_reader_who_read_the_resume_decides_its_call`: a recruiter-only reading, then a hiring-manager-only one).
- **Status:** Open — defect (edge case; its test cannot catch it)

<a id="d-68"></a>
### D-68

- **Stated:** [A-78](03-claim-index.md#a-78) (2026-10-30): a theme is one gap on every page, the opportunities pane included.
- **Actual:** The list now says "N requirements to review", counted by requirement, while the chat and the résumé page count themes, so one job can read "5 requirements to review" in the list and "3 gaps" in the chat. The pane's kept "N gaps" standing is still computed and refreshed in the background, but no page shows it.
- **Evidence:** `app/journey/priority.py` (`view`); `app/web/journey.py`; `app/web/templates/_opportunity_pane.html`.
- **Status:** Open (consistency; the requirement wording was the owner's 2026-12-09 request)

<a id="d-69"></a>
### D-69

- **Stated:** Commits `5b764a2` and `a7d789f`: the page fit cuts a must-have's last bullet last, and a carried bullet last.
- **Actual:** Only the plain fit protects the readers' must-haves and the person's carried bullets. Every run groups since 2026-12-09, and any résumé with a role of five or more bullets is fitted by the grouped fit, which protects only the posting's Required items and knows nothing of must-haves or carried bullets. The carried-bullet test exercises the plain fit only. Confirmed by reading the code at `e900315`.
- **Evidence:** `app/resume/review.py` (`fit_printed` and `required_demands` vs `_fit_by_importance`); `app/resume/subheadings.py` (`held["required"]`); `tests/resume/test_review.py`.
- **Status:** Open — defect

<a id="d-70"></a>
### D-70

- **Stated:** Readers run only when the person presses for them (`173274d`); one editor pass.
- **Actual:** Fix's re-review runs both readers and a fresh editor reading, on a résumé the person never had read as on one they did.
- **Evidence:** `app/resume/repair.py` (`fix`); `app/resume/coverage_review.py` (`review`).
- **Status:** Open (design gap)

<a id="d-71"></a>
### D-71

- **Stated:** Summary writers are asked for sentences of at most 15 words.
- **Actual:** Role summaries ran 16.4 words a sentence before and 16.9 after `c4660d1`; the commit names it a separate fault; not fixed.
- **Evidence:** commit `c4660d1`; seed `resume_summary_tool_v1.md`.
- **Status:** Open — defect (known)

<a id="d-72"></a>
### D-72

- **Stated:** The site-search shortlist is "a shortlist to compare" (`5b9b168`); the search settings page says the read roles "become this search's shortlist to compare".
- **Actual:** Since `e8deda2` nothing links the compare page; the page and its Save still work at their address. Same pattern as [D-39](#d-39).
- **Evidence:** `app/web/discovery.py` (compare route); grep for `discover/compare` in templates finds only the page's own form.
- **Status:** Open — product gap (keep, link or retire)

<a id="d-73"></a>
### D-73

- **Stated:** Watching a company's board was offered after each run ("Read these companies' boards every run?").
- **Actual:** Each run still computes watch suggestions and the watch address still works, but since `e8deda2` the page shows neither ("Read directly (free)" chips replace them).
- **Evidence:** `app/discovery/runs.py` (`suggest_watch`); `app/web/templates/discover.html`.
- **Status:** Open — dead output (minor)

<a id="d-74"></a>
### D-74

- **Stated:** [A-33](03-claim-index.md#a-33) and Applications 04: remote is never assumed open to where the person lives unless the posting says so.
- **Actual:** Ashby's API gives each place an address with its country, and the Ashby reader keeps the place names only, so a role placed "Remote" in a European city was shortlisted on a Beta run (2026-12-11). The fix (`b94b4e0`, on Beta from 2026-12-11 until Beta moved onto Live's code on 2026-12-14; `866a364` on an undeployed branch) is in neither Live's history nor Beta's.
- **Evidence:** `git merge-base --is-ancestor` → no for `866a364` and `b94b4e0` against `e900315` and against Beta's current commit; session record `beta-live-unified`; session record `discover-site-search-shortlist`.
- **Status:** Open — defect (fix Experimental)

<a id="d-75"></a>
### D-75

- **Stated:** The list pane's header comment names "the views" among its controls.
- **Actual:** The views bar was removed by `c2074cf`; the list is grouped by priority.
- **Evidence:** `app/web/templates/_opportunity_pane.html` (header comment).
- **Status:** Open (comment lag, minor)

<a id="d-76"></a>
### D-76

- **Stated:** The first-five "Add your career history" card: "About 7 min for a two-page résumé" (from the 12.3 s-a-piece measure of 2026-12-10), under a bar titled "Your first five minutes".
- **Actual:** Since `63fe3d7` (2026-12-14) the import page itself estimates the measured 0.51 s a piece (34 pieces is about a minute); the card was not updated. The Chart a course card says "About 15 minutes" (measured 2026-12-10, before the speed work), under the same "first five minutes" bar.
- **Evidence:** `app/web/templates/first_five_history.html`, `first_five_choose.html`.
- **Status:** Open (copy lag)

<a id="d-77"></a>
### D-77

- **Stated:** The consent page and the assistant-approval page send the person to "Settings › ChatGPT".
- **Actual:** The Settings menu lists Profile, Messages, Sharing, Downloads and Your data; the ChatGPT settings page is in no menu and is reached only through those two links.
- **Evidence:** `app/web/templates/mcp_consent.html`, `agent_evidence.html`; `app/web/nav.py`.
- **Status:** Open (minor)

<a id="d-78"></a>
### D-78

- **Stated:** The `app/sharing.py` docstring and the `Role.shareable` comment describe choosing which jobs a shared link reads.
- **Actual:** Since `c5f791f` nothing in the app sets `Role.shareable`; the per-job switches and their route are gone. An older link's jobs are frozen as they were on 2026-12-14, and the owner can only revoke it; new links ignore the flag (`01d3a43`).
- **Evidence:** `grep -rn "shareable\s*=" app/` finds no writer; `app/sharing.py`; `app/models/chronology.py`.
- **Status:** Open (docstring lag; a product gap only if older links should be editable)
