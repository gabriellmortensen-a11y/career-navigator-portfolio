# Roadmap

**Nothing under Now, Next and Later is built** unless it says "experimental", which means built but
not on Live.
The current system is described in [Knowledge](knowledge/00-README.md), [Product](product/00-README.md)
and [Applications](applications/00-README.md). Every item links to the finding that motivates it.

*Updated for release 2026.12.0 (Live `e900315`, 2026-12-21).*

## Shipped or moved since 2026.10.1

These were on this page at 2026.10.1 and are no longer future work:

| Item | Where it went |
|---|---|
| Subheadings over long roles on a résumé (was Experimental, Beta only) | On Live as an opt-in from 2026-11-04, on every résumé run since 2026-12-09 ([A-99](evidence/03-claim-index.md#a-99), [Applications 03](applications/03-resume-planning-writing-review.md#subheadings-in-long-roles)) |
| Rejection-stage tracking (was Planned) | Partly built: Job Fit Performance says whether a rejection came after Interviewing. Which round ended it is still not tracked (below) ([A-42](evidence/03-claim-index.md#a-42), [A-150](evidence/03-claim-index.md#a-150)) |
| Career themes, major outcomes and the evidence timeline (was Experimental, Beta only) | Removed from Beta on 2026-12-14 when Beta moved onto Live's code; on a branch only, on no running system ([A-100](evidence/03-claim-index.md#a-100), [DEC-121](product/07-decision-log.md#dec-121)) |
| The connector's server name saying "Beta" (part of the stale-documents item) | Fixed on 2026-11-17; the code comments still say it ([D-01](evidence/05-discrepancies.md#d-01)) |

## Now: defects found in review (fix at the source)

| Item | Why | Finding |
|---|---|---|
| Fix two open security and privacy findings (details withheld from this public version until fixed) | Found in review | [D-02](evidence/05-discrepancies.md#d-02), [D-17](evidence/05-discrepancies.md#d-17) |
| Keep the hiring manager's own call when the recruiter's reading fails | A code defect replaces it with the estimate; its test cannot catch it | [D-67](evidence/05-discrepancies.md#d-67) |
| Make the grouped page fit protect the readers' must-haves and the person's carried bullets | Every résumé with a long role is fitted by the grouped fit, which protects only the posting's Required items | [D-69](evidence/05-discrepancies.md#d-69) |
| Bring the fix for Ashby roles placed abroad onto Live | A role placed "Remote" in a European city was shortlisted on Beta; the fix is on two branches outside Live's history | [D-74](evidence/05-discrepancies.md#d-74) |
| Narrow the eligibility pattern, and make one classifier decide fact vs requirement | Technical requirements (high availability, on-call, export-control programs) are never reviewed | [D-11](evidence/05-discrepancies.md#d-11) |
| Have the interview walkthrough read the evidence Jev chose | It reads the cosine candidate pool | [D-12](evidence/05-discrepancies.md#d-12) |
| Make Discover's "Already applied" write a status event | Seen before shows the opening applied, but the activity card and Job Fit Performance never count it | [D-13](evidence/05-discrepancies.md#d-13) |
| Make *Ask your record* narrow when the model omits fields | The fallback widens to "sufficient" | [D-15](evidence/05-discrepancies.md#d-15) |
| Run the evidence chat's figure check on application-chat offers and the coach's record cards | Both are stored with no findings | [D-36](evidence/05-discrepancies.md#d-36) |
| Leave out flagged stories the way the résumé does when writing the career journey | It leaves out only the ones the person flagged | [D-37](evidence/05-discrepancies.md#d-37) |
| Count gaps by theme without a paid call at page render, and say when grouping failed | A failed grouping counts by requirement silently | [D-35](evidence/05-discrepancies.md#d-35) |
| Count gaps the same way in the opportunities list and the chat | One job can read "5 requirements to review" in the list and "3 gaps" in the chat | [D-68](evidence/05-discrepancies.md#d-68) |
| Stop cutting requirement quotes short in the fit summary, the job chat's gap lists and the bullet card | The rest of the tab quotes them whole | [D-62](evidence/05-discrepancies.md#d-62) |
| Keep role summaries' sentences short | They grew from 16.4 to 16.9 words; named as a separate fault and not fixed | [D-71](evidence/05-discrepancies.md#d-71) |
| Record which turn a statement for an opportunity came from | `turn_id` is never written | [D-34](evidence/05-discrepancies.md#d-34) |
| Have the app create merge cards | The cards used on Live came from a one-off script; same-work pieces saved apart from now on can be joined only by hand | [D-41](evidence/05-discrepancies.md#d-41) |
| Make the evidence-boundary test see the US-spelling writer | It writes evidence rows the text scan cannot see | [D-40](evidence/05-discrepancies.md#d-40) |
| Have *Approve all pending* approve only what the person has seen | It also approves rows on later pages | [D-43](evidence/05-discrepancies.md#d-43) |
| Ask the import filter's question of postings read before 2026-12-16 | They keep their catch-all lines | [D-65](evidence/05-discrepancies.md#d-65) |
| Put the ChatGPT settings page in the Settings menu | It is reached only through two links | [D-77](evidence/05-discrepancies.md#d-77) |
| Update stale documents, comments and copy (the README pipeline, "Beta only" comments, the test inventory, the résumé flow's and the coach's own descriptions, the chat-read coverage document, the subheadings declaration and its dead code, "Chart My Course" left on three pages, the first-steps estimates, the views bar comment, the living-résumé docstring, and `main`, which has not moved since 2026-10-29) | Agents and readers act on them | [D-01](evidence/05-discrepancies.md#d-01), [D-03](evidence/05-discrepancies.md#d-03), [D-04](evidence/05-discrepancies.md#d-04), [D-18](evidence/05-discrepancies.md#d-18), [D-25](evidence/05-discrepancies.md#d-25), [D-29](evidence/05-discrepancies.md#d-29), [D-32](evidence/05-discrepancies.md#d-32), [D-48](evidence/05-discrepancies.md#d-48), [D-58](evidence/05-discrepancies.md#d-58), [D-63](evidence/05-discrepancies.md#d-63), [D-75](evidence/05-discrepancies.md#d-75), [D-76](evidence/05-discrepancies.md#d-76), [D-78](evidence/05-discrepancies.md#d-78) |

## Now: operations after the model switch

| Item | Why | Finding |
|---|---|---|
| Take the retired OpenAI models out of the code's fallback, the example settings, the seed's recommendations and Admin › Models | OpenAI retired them on 2026-12-11; an unset host would fall back to one | [D-49](evidence/05-discrepancies.md#d-49) |
| Point the dormant evaluator at a model that exists | Its setting names gpt-5, so the evaluation tools fail until it is changed | [D-50](evidence/05-discrepancies.md#d-50) |
| Make a model assignment reach a database that already has the document | New stages ran on the default model on Live until set by hand | [D-27](evidence/05-discrepancies.md#d-27) |
| Mark a run that completed on refused Jev readings | A refused reading is recorded as a failed $0 call and returned as "no answer"; nothing marks the run | [D-54](evidence/05-discrepancies.md#d-54) |
| An alert that reads work waiting in the queue | On 2026-12-08 the runner claimed nothing for about 12 hours while reporting itself running; the cause is fixed, the detection gap is not | [D-55](evidence/05-discrepancies.md#d-55) |
| Find the cause of the five known suite failures | They also fail on unchanged Live code against the local test database; the deploy script runs no tests | [D-57](evidence/05-discrepancies.md#d-57) |
| Stop parallel summary calls each paying to write the prompt cache | $0.18 of the first Sonnet résumé's $0.33; one run | [D-59](evidence/05-discrepancies.md#d-59) |
| Put the job-board search's billed amount on its ledger row | The row holds an estimate; the bill is reconciled only onto the run's summary | [D-56](evidence/05-discrepancies.md#d-56) |
| Clear the preparation rows that still read "running" | 12 rows from 2026-10-13 → 11-24 still say so | [D-61](evidence/05-discrepancies.md#d-61) |

## Now: open items left for my decision

Stated as they stand. None is decided. Those recorded as open are listed under the decision log's
*Decisions still open*.

| Item | Where it stands |
|---|---|
| **Navi over MCP** on Live | Ran on Beta from 2026-12-08 and left Beta on 2026-12-14; on branches only, never on Live ([A-158](evidence/03-claim-index.md#a-158)) |
| **Four onboarding items** left for me on 2026-12-10 | A role reading on the first read, an "optional" label, two chips, and the résumé's date format. Not built |
| **The fix for Ashby roles placed abroad** | Exists on two branches outside Live's history ([D-74](evidence/05-discrepancies.md#d-74), above) |
| **Discover's compare page and watch suggestions** | Since the one search page, no page links the compare page and no page shows the watch suggestions, though both still work at their addresses and each run still computes the suggestions: keep, link again or retire ([D-72](evidence/05-discrepancies.md#d-72), [D-73](evidence/05-discrepancies.md#d-73)) |
| **Interview Prep's earlier preparation, quick answers and walkthrough** | Still served, unlinked since 2026-10-25: keep, link again or retire ([D-39](evidence/05-discrepancies.md#d-39)) |
| **The ten-year rule on Job Fit** | By my scope the rule applies to gaps and Navi only, so one requirement can read as met on Job Fit, by an old role, and as a gap on the résumé review ([D-47](evidence/05-discrepancies.md#d-47)) |
| **The decisions recorded as open** | Thirteen, from grounding on Live to real outcomes, each with its finding ([decision log](product/07-decision-log.md#decisions-still-open)). Among them: Navi's bullets outside the writer and editor passes ([D-64](evidence/05-discrepancies.md#d-64)); Fix's re-review still running both readers ([D-70](evidence/05-discrepancies.md#d-70)); the coach's check that makes it write again ([D-31](evidence/05-discrepancies.md#d-31)) |

## Next: measurement I need before changing the design again

| Item | Why |
|---|---|
| **Support report on Live résumé bullets** (assertion-level grounding as a report, not a gate) | **Partly shipped:** since 2026-10-28 each summary sentence is read by Jev against its stories and reported ([A-84](evidence/03-claim-index.md#a-84)). Since then two narrower readings: a merged bullet must still state its direct-evidence bullet ([K-43](evidence/03-claim-index.md#k-43)), and a reworded bullet follows the story its words describe ([K-45](evidence/03-claim-index.md#k-45)). No bullet is read against the evidence; their risk is assumed, not measured ([K-23](evidence/03-claim-index.md#k-23)) |
| **Writer first-pass quality vs editor fixes**, plus per-call seconds for writer, selector, readers and summary calls, and the time of an interview-coach turn | Required by the project rules; today only cost is separable ([P-17](evidence/03-claim-index.md#p-17), Planned; [D-21](evidence/05-discrepancies.md#d-21)) |
| **Re-calibrate the readers on Claude Sonnet 5.5** | They were calibrated on gpt-5-mini and have run on Sonnet since 2026-12-11 with no re-calibration ([D-51](evidence/05-discrepancies.md#d-51)) |
| **Résumé time and cost on Claude Sonnet 5.5** | One measured Live run so far; I asked for half the time and cost, and no measurement since the speed route is a trend ([M-115](evidence/04-metric-ledger.md#m-115), [M-60](evidence/04-metric-ledger.md#m-60)) |
| **Join real outcomes to the assessment calibration** | Thresholds are calibrated against model personas, not hiring decisions. Job Fit Performance now sets fit beside what happened and calibrates nothing ([D-19](evidence/05-discrepancies.md#d-19), [A-150](evidence/03-claim-index.md#a-150)) |
| **Which interview round ended an application** | Job Fit Performance says whether a rejection came after Interviewing; the round is not tracked ([A-42](evidence/03-claim-index.md#a-42), Limited) |
| **Run the model check on Live** | Routing still rests on one trial; the stages governed since 2026-10-24 cannot be replayed, and the switch to Sonnet skipped it ([P-07](evidence/03-claim-index.md#p-07), [D-52](evidence/05-discrepancies.md#d-52)) |
| **A human-labeled evaluation set for the current pipeline** | The earlier build's sealed holdout has no result, and the current pipeline has none. The application chat's evaluation is scored by a code rubric, not by people ([M-42](evidence/04-metric-ledger.md#m-42), [A-74](evidence/03-claim-index.md#a-74)) |
| **Measure Career Chat's read routing on Live** | Calibrated once on Beta, one line set again from Live messages; Jev is stubbed in every test ([A-104](evidence/03-claim-index.md#a-104)) |
| **Count what the coach's parse discards** | It drops facts not in the person's words and keeps no count, so how often it invents cannot be measured ([D-46](evidence/05-discrepancies.md#d-46)) |

## Later: product capabilities requested or designed, not built

| Item | Status | Note |
|---|---|---|
| Move story selection and the gap-panel judgment to Jev | Planned | Brings remaining model selections under the "Jev selects" rule. **Partly:** the professional summary's stories are classed by Jev first (2026-10-28). D-10 now names nine places, three of them added knowingly since: subheadings and merges, the readers' must-have lists, and the job-summary reading's order of a posting's requirements ([D-10](evidence/05-discrepancies.md#d-10)) |
| Pass the "which requirement this story shows" link to the writer without shrinking résumés | Open question | The first attempt cut bullets from 18–20 to 10–13 and was reverted ([M-18](evidence/04-metric-ledger.md#m-18)) |
| Restore retired evidence from the product | Planned | The contract describes it; no code path ([K-18](evidence/03-claim-index.md#k-18)) |
| Lineage edges written in production | Planned | Table and writer exist and are tested; unused ([K-08](evidence/03-claim-index.md#k-08)) |
| Read Lever and Ashby forms from the page the person has open | Planned | Their public APIs expose no form. The person can add a form's questions by hand or in the application chat, which is not form reading ([A-40](evidence/03-claim-index.md#a-40)) |
| Referral asks and outcomes | Planned | Not tracked today ([A-45](evidence/03-claim-index.md#a-45)) |
| Career breaks shorter than ten years | Planned | Not surfaced today ([K-29](evidence/03-claim-index.md#k-29)) |
| Read past the five nearest pieces in *Search my record for this* | Candidate | A piece that says it in other words outside those five is never read ([D-66](evidence/05-discrepancies.md#d-66)) |
| Job Fit predicting the readers' must-haves | Waiting | Waits for usage data ([DEC-126](product/07-decision-log.md#dec-126)) |
| A failover model from another provider for every model | On hold | Asked for on 2026-12-11 and put on hold the same day; a Claude refusal or an outage fails the run ([DEC-113](product/07-decision-log.md#dec-113), [D-53](evidence/05-discrepancies.md#d-53)) |
| Evidence-tuning and dashboard requests beyond what shipped | Planned | The observability pages shipped, and since 2026-12-12 count bullets written and wasted. *Tune my evidence* shipped and was retired on 2026-10-30 ([A-107](evidence/03-claim-index.md#a-107)). Further requests stay here until built |
| Private repositories in the GitHub portfolio, and proof that a connected GitHub account is the owner's (sign-in through a GitHub App) | Planned | Today only public repositories are read, by account name ([A-122](evidence/03-claim-index.md#a-122)) |
| Use the "Career Navigator, for my preparation" portfolio level | Planned | The level can be chosen and is stored, but nothing reads it ([A-122](evidence/03-claim-index.md#a-122), [D-30](evidence/05-discrepancies.md#d-30)) |
| Phone app release | **Experimental** | Capacitor shell on a branch, not merged or deployed; side-load first; iOS needs a Mac ([A-60](evidence/03-claim-index.md#a-60)) |
| Navi over MCP | **Experimental** (branch only) | Above, under open items ([A-158](evidence/03-claim-index.md#a-158)) |
| Questions across the record: which requirements most often lack direct evidence, which evidence is used most in interviews, which reader concerns went away after evidence was added | Planned | Listed as not built in the read layer's own coverage document (`docs/chat-read-access.md` in the application's repository); the read layer is [A-102](evidence/03-claim-index.md#a-102) |
| Hosted career-site index for every account | Planned (today: admin-only, Limited) | Pending terms review and cost per relevant job at scale ([A-31](evidence/03-claim-index.md#a-31)) |
| A "résumé signal model" | Parked | Documented and deliberately not implemented (`docs/parked/resume-signal-model.md` in the application's repository, 2026-10-03); no claim or decision records it |

## Considered and declined

| Idea | Why not |
|---|---|
| A live answer tool for video interviews | Consent: covert transcription of an interviewer; preparation is the better product |
| Auto-submitting applications | The person submits. The system never does |
| Forcing ATS menus with trusted input | Bypasses site protections |
| Per-item human approval of derived indexes | It defeats the purpose; the boundary is use as evidence ([H-18](evidence/03-claim-index.md#h-18)) |
| A more selective story picker | Fewer bullets, no reviewer gain ([M-18](evidence/04-metric-ledger.md#m-18)) |
| A "polish" step after tightening each bullet | Changed the meaning of 6 to 8 of 23 bullets and flagged none; closed the same day ([M-64](evidence/04-metric-ledger.md#m-64), [DEC-58](product/07-decision-log.md#dec-58)) |
| Completing a living-résumé answer's outcome from other pieces of the same work | Borderline readings for more time and tokens; outcomes are governed by policy instead ([M-80](evidence/04-metric-ledger.md#m-80), [DEC-73](product/07-decision-log.md#dec-73)) |
| Résumé writing-quality measurements on Live | They were for testing writing changes on Beta only, and left Beta when it moved onto Live's code on 2026-12-14; on a branch only ([A-98](evidence/03-claim-index.md#a-98), [DEC-62](product/07-decision-log.md#dec-62), [DEC-121](product/07-decision-log.md#dec-121)) |
| A new résumé writer (the parked candidate, with the requirements in view) | It improved five bullets in every run but did worse than Live in two of three; Live keeps its writer ([M-110](evidence/04-metric-ledger.md#m-110), [DEC-89](product/07-decision-log.md#dec-89)) |
| An "unlimited" account outside the two-at-a-time limit | Built and tried for six minutes on Live; I kept two at a time, and the path stays switched off ([P-44](evidence/03-claim-index.md#p-44), [DEC-107](product/07-decision-log.md#dec-107)) |
| Splitting stories already glued | Measured across 63 jobs: it turned 20 strong requirements light and strengthened 3 ([K-07](evidence/03-claim-index.md#k-07), [M-53](evidence/04-metric-ledger.md#m-53)) |
