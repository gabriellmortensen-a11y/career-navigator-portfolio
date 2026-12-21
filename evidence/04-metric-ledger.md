# Evidence 04 — Metric ledger

*Every number the portfolio publishes, with its definition, sample, period, source and kind. Read the rules first. Release 2026.12.0 (describes Live `e900315`, 2026-12-21) adds M-83 … M-144 and dates the earlier metrics whose system state has since changed; release 2026.10.1 (Live `00eac95`, 2026-10-31) added M-60 … M-82.*

## Rules

1. **Never combine numbers from different system states.** Each entry names its system (earlier build, current Live, Beta, local). Figures from different states are not a trend, even when they sit side by side. The default model is part of the state: gpt-5-mini until 2026-12-11, Claude Sonnet 5.5 since ([P-40](03-claim-index.md#p-40)).
2. **Kinds are kept apart:** *telemetry* (the product's own records), *controlled experiment* (frozen inputs, pre-declared question), *measured run* (one run, reported in a commit), *replay* (real inputs re-run), *session record* (measured in a working session and recorded in project notes, not in a commit or document), *owner-reported* (my recollection, uncorroborated).
3. **Counts are size, not quality** (commits, tests, lines).
4. **Costs are measured charges** from the call ledger (`model_execution.cost_usd`: tokens × listed price), never reservations or estimates. No invoice is used. Since 2026-12-13 an answer that was billed but could not be used is recorded with what it cost ([P-03](03-claim-index.md#p-03)). Apify-backed searches write an estimate into the same column ([D-56](05-discrepancies.md#d-56)); no metric here quotes one as a cost.
5. **Model personas are not people.** Where a metric uses the app's "recruiter" and "hiring manager" reviewer seats as the reference, it says so. Those seats ran on gpt-5-mini until 2026-12-11 and on Claude Sonnet 5.5 since ([D-51](05-discrepancies.md#d-51)): a reading from either side of that date is a different system state.
6. **No Live telemetry was queried for release 2026.12.0**, by the owner's standing rule that Live data is analyzed only when the owner says so ([DEC-78](../product/07-decision-log.md#dec-78)). The numbers this release adds are measured runs, controlled experiments and replays reported in commits, static counts of the repository at `e900315`, and session records. Where one of them describes Live, it was measured at the time of the work and written into a commit or a session record; none was queried again. **Earlier telemetry stays as dated history:** read-only aggregate data from one account (mine), queried on 2026-10-25 (release 2026.10.0) and on 2026-10-31 (release 2026.10.1); each entry's source says which, and its period bounds it. No record text was read. Usage by any other account is not reported; answers given to visitors of my living-résumé links are reported only as aggregates.

## Index

| ID | Group | Metric | Value |
|---|---|---|---|
| [M-01](#m-01) | Evidence quality (historical) | Prompt contamination in evidence canonicalization | 49.47% → 3.62% of proposals |
| [M-02](#m-02) | Evidence quality (historical) | Admission yield of the canonicalization funnel | 19.65% → 45.65% (commit rounds to 20% → 46%) |
| [M-03](#m-03) | Résumé cost | Language-model cost of writing and reviewing one résumé | ≈ $0.11 per résumé ($3.59 / 32): selector + writer ≈ $0.06 ($1.94), two-seat review ≈ $0.03 ($0.97), editor, competencies and next actions ≈ $0.02 |
| [M-04](#m-04) | Résumé cost | Recorded cost per résumé run (run ledger) | mean $0.187, median $0.198 (min $0.083, max $0.284) |
| [M-05](#m-05) | Résumé time | Wall-clock time of a résumé run | median 207 s, mean 215 s; the bullets phase averages 86.5 s and the two-seat review 66.5 s |
| [M-06](#m-06) | Résumé cost | Run-ledger cost before the recruiter-selects flow | mean $0.105, median $0.073 |
| [M-07](#m-07) | Résumé output | Bullets per résumé | mean 17.6 (min 9, max 30) |
| [M-08](#m-08) | Workflow throughput | Applications recorded in a session | 13 jobs within 38.6 min (densest 40-min window); 16 in one evening; 44 jobs moved to Applied between 2026-10-09 and 10-24 |
| [M-09](#m-09) | Workflow throughput | 21 applications in about 40 minutes | Not corroborated |
| [M-10](#m-10) | Discovery | Discover funnel on Live | 18 runs: 4,290 found (incl. repeats across runs), 297 openings stored, 92 assessed against evidence, 54 recommended, 59 saved as opportunities; $1.86 total ($0–0.064 per ordinary run; $1.27 for the run that included the paid career-site index) |
| [M-11](#m-11) | Discovery | Reach before and after widening sources | Before: 578 found → 34 close → 8 read. After (next comparable manual run): 338 found → 60 close → 30 read → 21 recommended, $0.048 |
| [M-12](#m-12) | Discovery | Hosted career-site index pilot | 2 title-led searches: 40 jobs, 0 overlap with existing sources, 37 close, 10 recommended (~$0.05 per relevant job); 25 of 40 on systems the other sources cannot read; responsibility-led searches returned 1 and 0 jobs |
| [M-13](#m-13) | Assessment calibration | Would-a-reader-pass call vs reviewer verdict | Recruiter seat right 84% (always-forward baseline 74%); hiring-manager seat 79% (58%) |
| [M-14](#m-14) | Assessment calibration | Chance a requirement is called a critical weakness | missing 76% (n=75); light but core and < 0.1: 91% (32); light < 0.2: 48% (258); < 0.3: 35% (222); other light: 24% (343); strong: 10% |
| [M-15](#m-15) | Assessment calibration | Lightly shown requirements written strong | 320 of 602 |
| [M-16](#m-16) | Job analysis | Posting lines that are not requirements | 143 of 500 (29%) set aside by Jev; all junk on inspection |
| [M-17](#m-17) | Résumé quality | Summaries over the readability limit | 73% of executive summaries and 96% of role summaries → 0 of 20 each after the shape change |
| [M-18](#m-18) | Résumé quality | Bullets after narrowing the story picker (experiment) | 18–20 → 10–13 bullets, no gain the reviewers found |
| [M-19](#m-19) | Model routing | Haiku 5.5 vs gpt-5-mini on short tasks (replay) | Chat: 8 s vs 13 s at about half the cost (6 chats); evidence answers 4 s vs 7 s at about a quarter (5); claim extraction about a tenth of the cost with every claim kept (6); concept indexing: Haiku tagged 2 of 21 concepts (10 calls); relationship review same verdict on 55% of 105 pieces; demand reading 62% of 37 |
| [M-20](#m-20) | Model routing | Résumé trial | Haiku at high effort ≈ half the cost, but reviewers counted fewer relevant accomplishments on 4 of 6 postings; Haiku's résumés carried 2–4 grammar slips where gpt-5-mini's had none; Sonnet ≈ 3× the cost |
| [M-21](#m-21) | Cost | Evidence-chat turn cost | Mean $0.0033 per call (108 calls, p50 11.5 s); Beta measurement on the caching day: $0.003–0.005 → $0.0017–0.0023 per turn, about 13k of 25k tokens read from cache. An earlier quote of "$0.02 a turn" was the estimate passed to the spend check; measured cost was about $0.004 |
| [M-22](#m-22) | Cost/latency | Evidence reading vs exhaustive review | 1,164 → 68 judgments, 105 → 15 calls, 267 → 46.1 s, $0.4507 → $0.0385 per posting |
| [M-23](#m-23) | Evidence reading | Jev vs cosine at keeping directly relevant evidence | Jev's top 4 kept 461 of 531 direct pieces vs cosine's 413; Jev's sure cases agreed with the model reader 93% |
| [M-24](#m-24) | Evidence reading | Jev stability on a repeated input | 0.45–0.54 across 11 runs (flips at 0.5) |
| [M-25](#m-25) | Grounding | Sentence-level vs assertion-level grounding | Old validator: 48/48 statements established; assertion-level: 19/48 fully established; adversarial set 9/9 correct after two bug fixes |
| [M-26](#m-26) | Evaluation | Evaluator variance on an unchanged artifact | Major findings ranged by up to 3 across four blind readings (7,7,6,5 and 6,8,5,5; declared tolerance ±3); an optimizer acceptance inside that noise was reversed |
| [M-27](#m-27) | Retrieval experiments | Requirement × role top-3 reproduction | Indexing score reproduced the reference exactly in 21.3% (item recall 55.0%); requirement↔evidence cosine needed depth 27 for lossless top-3; deterministic floor 24 (765 slots vs 1,142) |
| [M-28](#m-28) | Retrieval experiments | Hosted reranker vs Jev on the same population | Voyage reranker: depth 22, rank correlation 0.365 with the dense ordering and 0.359 with the cascade, $0.0028, p50 185 ms; Jev: depth 17 (17–22 over tie orders), p50 146 ms, $0.0223 |
| [M-29](#m-29) | Latency | Page load while background work ran | 4–6 s instead of ~1 s per opportunity page |
| [M-30](#m-30) | Engineering size | Test suite | 209 files, 3,167 test functions (static); last recorded full run 3,135 passed / 0 failed / 141 skipped |
| [M-31](#m-31) | Engineering size | Commits and co-authorship | 683 non-merge commits from 2026-10-03 to 10-24, 652 (95.5%) with a Claude co-author trailer; busiest days 73, 62, 56 and 50 non-merge commits; by a rough text search about 112 of 621 distinct messages cite a decision or request of the owner |
| [M-32](#m-32) | Historical cost | Reservations vs charges | $113.66 reserved vs $12.39 charged (9.2×) over 14,377 requests |
| [M-33](#m-33) | Historical quality | Deterministic validators vs a model validator at judging support | 5, 5, 6 and 7 of 17 (chance ≈ 6) vs 13/17 |
| [M-34](#m-34) | Historical repeatability | Persisting gated findings | Re-judging every run gave 16, then 2, then 7 established requirements on an unchanged posting; persisting gated findings raised pair agreement 170 → 197 of 248, and an unchanged rerun took ~2 s at $0 with 21/21 identical |
| [M-35](#m-35) | Résumé cost/latency (earlier flow) | First one-button résumé of the extracted application | 868 s, $0.2541, 31 calls; grounding alone 493.5 s (two thirds of the generation) |
| [M-36](#m-36) | Latency | Chat effort for plain questions | About 45% less time at low reasoning effort, with answers judged as good on questions (wrong once on a hard correction, which keeps medium effort) |
| [M-37](#m-37) | Experiments | Jev filter before the costly relationship review | 16.4% of 122 requirement × role pairs would have lost evidence; projected saving ~$1.03 per $1.11 review |
| [M-38](#m-38) | Experiments | Frozen baseline + coverage floor for rebuilds | Regressions 4 → 0; rebuild $0.072 / 154 s → $0.028 / 86 s |
| [M-39](#m-39) | Experiments | Reusing proven bullets across jobs | 0–1 writer calls saved, 13–60 s added |
| [M-40](#m-40) | Experiments | Named-artifact certainty routing | Routed result equaled the fallback on 47 of 47 pairs; precision 2/2, recall 2/3 |
| [M-41](#m-41) | Résumé quality | Repeat-detection thresholds | Shared facts: 22 within-role sentence pairs at cosine ≥ 0.70, repeats read 0.86–0.94 and different work ≤ 0.84 (threshold 0.85); twin bullets: repeats 0.75–0.81, different ≤ 0.66 (threshold 0.75) |
| [M-42](#m-42) | Historical evaluation | Human-labeled evaluation set (earlier build) | Eval Set v1: 47 blind human-judged pairs, baseline 37/47 (78.7%) → 38/47 (80.9%); a sealed 56-pair holdout has no recorded result |
| [M-43](#m-43) | Résumé quality (older flow) | Bullets with phrases copied from the requirement | 2 of 220 on Live; 52 of 265 on Beta |
| [M-44](#m-44) | Cost | Shared-link question cost | About $0.0047 per question |
| [M-45](#m-45) | Gap conversations | Gap themes | 13 related compliance requirements → 1 theme; 11 growth requirements → 3; 10 requirements on a third posting → 4 |
| [M-46](#m-46) | Gap conversations | One job's gap record reconciled | 16 gaps: 12 reviewed (7 with new evidence, 5 with no more to add), 1 in progress, 3 still to explore |
| [M-47](#m-47) | Gap conversations | Paid test of a full gap conversation | $0.020 for a full run that found four defects (fields not nested, draft holding only the last turn's facts, question appended twice, facts restated on reopen) |
| [M-48](#m-48) | Engineering size (historical) | Legacy release suite at the end of the earlier build | 9,453 passed / 27 failed, each failure classified |
| [M-49](#m-49) | Engineering size | Test suite at extraction vs the earlier build | 117 contracts in 3.16 s vs 10,541 in the earlier build |
| [M-50](#m-50) | Engineering size (historical) | Agent-instruction file size in the earlier build | 130 → 1,030 lines across 55 commits |
| [M-51](#m-51) | Assessment cost | Cost of preparing and assessing a job (Chart My Course, now pressed as Assess my fit) | mean $0.0198, median $0.0148, mean 53.7 s per preparation run |
| [M-52](#m-52) | Evidence model | Evidence count after story composition | 176 "evidence pieces" → 86 examples on one account |
| [M-53](#m-53) | Evidence model | Splitting already-glued stories (experiment) | 20 strong requirements became light and 3 became stronger, over 63 jobs |
| [M-54](#m-54) | Evidence model | Role agreement before the bullet constraint | 0 disagreements across 12,440 candidates, 46 selections and 34 bullets |
| [M-55](#m-55) | Operations | Data-loss incident | 17,183 rows across 50 tables deleted; suite went from 1,298 passed / 1 failed to 1,182 passed / 84 failed / 19 errors; 215 of 221 retired events would have been re-indexed by the re-import |
| [M-56](#m-56) | Résumé quality | Bullets matched to stories by position | 17 bullets written from 15 stories; every bullet after the first split was stored against the wrong story |
| [M-57](#m-57) | Résumé quality | Strong evidence written weakly | About 1 in 6 requirements assessed strong came out partial or absent on the reviewed résumé |
| [M-58](#m-58) | Gap conversations | Gap list vs reviewer verdicts (before the gap redefinition) | One job showed 15 gaps while both model reviewers would advance the candidate |
| [M-59](#m-59) | Latency | Jev question latency | p50 0.31–1.10 s depending on the question (e.g. 0.31 s repeat labels, 0.34 s interview evidence, 1.10 s story reading); Jev runs up to 32 questions at a time |
| [M-60](#m-60) | Résumé cost/time | Résumé cost and time on Live after the speed route | 17 runs: cost mean $0.160, median $0.128 (min $0.103, max $0.278); time mean 214 s, median 210 s (min 165 s, max 304 s); per run: selector $0.0130, bullet writer $0.0135, summaries $0.0222 |
| [M-61](#m-61) | Résumé time | Summary time at low vs medium reasoning | 86 s at low vs 148 s and 174 s at medium, with comparable Jev support per sentence (one posting) |
| [M-62](#m-62) | Résumé output | Characters that fit two printed lines | Every bullet up to 228 characters printed on two lines; one of 244 printed on three, which the page measure counted as two → limit 220 |
| [M-63](#m-63) | Résumé output | Finished-line bullets on fixed inputs | Same 20 bullets, same order, same 40 printed lines; 3 writer calls where there were 6 |
| [M-64](#m-64) | Résumé quality | Polish experiment: meaning changed | 6 of 23 bullets at low reasoning, 8 at medium, different ones each time; none flagged |
| [M-65](#m-65) | Résumé quality | A summary over the page's cap | 538 characters against a 520 cap; the page dropped the third sentence |
| [M-66](#m-66) | Latency | Citation re-reading before caching | About 1,100 (requirement, line) Jev pairs and 60–130 s per view; 3,276 readings in three views |
| [M-67](#m-67) | Job analysis | Requirement division on Live | 21 calls: 19 on Claude Haiku 5.5 ($0.0244, median 9.4 s), 2 on gpt-5-mini ($0.0140, median 30.1 s); 190 lines read as one ask, 145 divided into 416 asks |
| [M-68](#m-68) | Model routing | Models used on Live by the new stages | Application chat 19 Haiku + 1 gpt-5-mini; application question 6 Haiku; role understanding 8 Haiku; requirement division 19 Haiku + 2 gpt-5-mini; living résumé 71 Haiku; evidence chat incl. coach 170 Haiku; résumé summaries 136 gpt-5-mini; career journey 1 gpt-5-mini; Growth plan and chat: no Live calls |
| [M-69](#m-69) | Living résumé | Answer cost on Live | 14 visitor answers: mean model-call cost $0.00066, highest $0.0015 (with a posting $0.0008–0.0015); 5 owner previews, highest $0.0018; mean 2–8 s per kind |
| [M-70](#m-70) | Career Chat | Career Chat reads on Live | 40 chat turns, 1 read the account; 336 routing questions to Jev, $0.0071 in all, median 0.2 s each |
| [M-71](#m-71) | Application chat | Application chat on Live | 20 writer calls (19 Haiku, 1 gpt-5-mini), $0.029 in all, median 9.3 s per call; 6 question readings (Haiku), $0.005 |
| [M-72](#m-72) | Application chat | Application chat evaluation | 5 questions, 10 code-scored criteria; measured spend $0.5036 (nine evaluation runs and calibration) and $0.1311 (second story); a first turn 30–70 s |
| [M-73](#m-73) | Interview coach | Meaning questions calibration | 106 messages; "Let's come back to this" read 0.90 as leaving vs a story with "moved on" 0.32 |
| [M-74](#m-74) | Application chat | Pasted application questions | Pasted questions 0.41–0.54; answers and requests 0.07 or less; a question about a draft 0.21 (Beta); new-question line 0.45 → 0.35 |
| [M-75](#m-75) | Career Chat | Read-layer calibration | Routing lines set on 52 asks and 11 ordinary messages; note readings on the 187 gaps of Beta's rejected opportunities |
| [M-76](#m-76) | Latency | Counting gaps for 71 résumés | 86 s to build every review view, so counts are kept |
| [M-77](#m-77) | Interview coach | An introduction drafted from 35 pieces | 35 record pieces in one introduction, before claims-only answers |
| [M-78](#m-78) | Gap conversations | Page said 4 gaps, chat said 2 | 4 vs 2: two of the four were one theme, and a just-saved story still read light |
| [M-79](#m-79) | Engineering size | Test suite at the described commit | Full run on `00eac95`: 3,926 passed, 142 skipped, 0 failed in 652 s; 3,548 test functions in 230 files (static) |
| [M-80](#m-80) | Living résumé | Same-work outcome completion | About +1 s and +60% tokens, with borderline readings; not adopted |
| [M-81](#m-81) | Growth | Growth suggestions on Beta | One call for 15 Growth items, $0.0027 (Haiku) |
| [M-82](#m-82) | Living résumé | Portfolio documents a visitor asks about | "Case study 1": 18th of 55 by content, 2nd by name, Jev 0.90–0.92; 4 of 4 document requests answered from the document; $0.0011–0.0017 an answer |
| [M-83](#m-83) | Evidence | Where British spellings in the evidence came from | 59 of 175 sources of the earlier build's second import held a British spelling; the first import had none, and nothing saved since had any. On Beta, 0 of 161 of the person's chat messages used one, while 2 of 33 drafted stories did (one saved) |
| [M-84](#m-84) | Evidence | The US-spelling change on Live | 63 sources, 293 claims and 28 live stories written again; 0 British spellings left in 93 live stories; 0 model calls |
| [M-85](#m-85) | Evidence | Pieces that name no project | 89 of 111 pieces read as naming no project (product names read 0.65–0.98); $0.0023 |
| [M-86](#m-86) | Evidence | First use of assistant submissions | After the owner reauthorized with Allow reading and submitting, ChatGPT made 113 read calls; its first submission (2 statements) was approved and filed the same day; 16 approved by the next day |
| [M-87](#m-87) | Import | Time to save an imported résumé | 12.3 s a piece one at a time (2026-12-10); 203 s for 34 pieces → 17.4 s after the import fixes (concept vectors read once per process, a faster shortlist, every piece written first and indexed together; 0.51 s a piece, the page's estimate since `63fe3d7`) |
| [M-88](#m-88) | Import | A new person's wait from Save to first fit, before and after the import fixes | Save → first fit 245 s → 51 s; the save bar 205 s → 31 s (approval's own clock 17.4 s, indexing 14.2 s); first fit shown 2 s after arriving on the job (was 34 s, its bar showing one step for all 27 s) |
| [M-89](#m-89) | Import | Time spent on the O*NET concept vectors | Before the fix each saved piece spent 3.1–4.3 s of about 6 s re-reading the 3,046 concept vectors; a concept shortlist took 1.2 s on the host and 0.46 s locally, and about 0.065 s locally after (same concepts, order and scores) |
| [M-90](#m-90) | Import | Charges of new-user walks | The after-measurement (34-piece import plus its first fit): $0.104, 380 calls, none unanswered; the Beta walk of Navi's looking-for questions: rail opened 2 s after Save, four answers by 26 s, $0.102 and 283 calls for the whole walk; the full new-user trace (two walks and a video take: import, first fit, résumé): $0.581, 1,912 calls, all answered |
| [M-91](#m-91) | Gap conversations | A gap answer written onto the piece its question asked about | 3 of 3 in each of 4 probes ($0.049); the Jev alternative failed its own rule twice (about $0.025) |
| [M-92](#m-92) | Job analysis | Requirement ranking accuracy | 86.6% of the employer's Required items in one Claude Haiku reading's top places on 9 tuning postings, 80% on 6 held back (best ensemble 88.5% / 78.3%; two 3-reading averages differed by 8.4%) |
| [M-93](#m-93) | Job analysis | Ranking end to end | 3 of 3 postings passed the owner's pre-set criteria (every non-years Required item on the page, headings in order, summary points cite Required, two pages), at about $0.085 a résumé including about $0.003 for the reading |
| [M-94](#m-94) | Job analysis | The estimate's call against the readers' own calls | 32 of 43 résumés for each reader; none of 30 stricter rules matched more often |
| [M-95](#m-95) | Job analysis | The import filter's edited question | 3 catch-all lines scored 0.04–0.17; 5 lines near 0.5 moved; nothing else crossed |
| [M-96](#m-96) | Job analysis | Jobs read again when the priority rule changed | 11 of 193 opportunities |
| [M-97](#m-97) | Résumé writing | Merged lines that held a direct-evidence story | Old instructions: 29 of 38 merges made, 20 dropping the direct story. With the rule: 5 of 38 made, none dropping it (22 left because nothing from the other story fit, 11 because a direct story would be dropped) |
| [M-98](#m-98) | Résumé writing | Edited bullets linked to the right story | 23 of 29 by Jev's reading vs 15 of 29 for the link as it stood (9 gains, 1 loss); about $0.003 of Jev readings |
| [M-99](#m-99) | Résumé writing | Retired stories given to the writer through the alternates fill | 8 of 24 stories for one job |
| [M-100](#m-100) | Résumé writing | The editor on Claude Sonnet 5.5 | 9 of the first 24 Sonnet editor readings failed as unreadable JSON (0 of 54 on gpt-5-mini, a different system state); fixed by giving its two calls a schema. Listing what it considered first: false flags on 7 known-correct lines 8 of 21 → 0 of 21; certain errors caught 12 of 12 both ways; real errors caught 15 of 18 → 14 of 18; about 0.4 cents and 3 seconds more a reading |
| [M-101](#m-101) | Résumé writing | Bullets written and wasted | Live: 198 résumés, 4,118 bullets written, 438 wasted (10.6%), no related bullets yet. Beta the same day: 203 résumés, 4,293 written, 469 wasted (10.9%): chosen 3,247 / 366 (11.3%), related 34 / 24 (70.6%), spare room 1,012 / 79 (7.8%) |
| [M-102](#m-102) | Résumé writing | Coverage before and after the coverage rules | Before: step 1 left out 6 of one long role's 21 winning stories, and the keep step cut two requirements' only bullets. After `cc788d9`: 49 requirements answered vs 44, 24 bullets vs 21, against the Live run on the same job |
| [M-103](#m-103) | Résumé writing | Ten-step subheadings on one written résumé | 7 headings, 4 pairs combined (a fifth refused at 28 words), 2 printed pages; Claude Haiku $0.0066, 327 Jev readings, 45 s |
| [M-104](#m-104) | Résumé writing | Chosen stories cut while fill-ins printed | 15 chosen stories cut while 53 fill-ins printed, 12 of the 15 by the grouped fit |
| [M-105](#m-105) | Résumé writing | The first-person check over stored lines | Found every real first-person line (10 bullets, 9 professional summaries, 2 role summaries) and none of 13 lines it would otherwise flag wrongly |
| [M-106](#m-106) | Résumé writing | Summary voice changes | Briefs referring to the candidate: 2 of 3 → 0 of 15; role summaries in the first person: 5 of 18 → 0 of 15; grammar slips 0 → 0; sentence length 16.4 → 16.9 words |
| [M-107](#m-107) | Résumé writing | Professional summaries opening in lowercase | 7 of the last 17 opened with a lowercase fragment; the editor's correction was refused for 3 |
| [M-108](#m-108) | Résumé writing | Summary length with earlier work | An earlier-work phrase of 34 words took one summary to 76 words against 70, the only one of Beta's last 77 over; fixed by `0c126a5` |
| [M-109](#m-109) | Résumé writing | Page count after moving the fit behind the editor | 3 of 3 résumés printed 2 pages (fit cut 5, 5 and 3); on Live's code one job printed 2 pages where the earlier order printed 3, with 1 real correction and 10 checks passing |
| [M-110](#m-110) | Résumé writing | The parked writer candidate | The candidate (Claude Haiku 5.5, medium effort, requirements in view) improved five bullets in all three runs but regressed against Live in two of three; nothing shipped and Live kept its writer |
| [M-111](#m-111) | Résumé review | Size and basis of the readers' needs and checklists | Before `6af8fc8`, 98 of 199 readers' needs read "not on your record" for requirements Job Fit reads as partly shown (44 reviews with a no). A reader's decision turned on 1–5 requirements per no-verdict, against up to 19 on the older "Fix before you submit" list (68 no-verdicts, 2 named none). Each reader's checklist held 3–9 must-haves (mostly 5; 6 for both readers together), with about 20 optional requirements, 19 of them on the résumé (136 reviews both readers decided) |
| [M-112](#m-112) | Résumé review | Must-have lists that changed between readings | 51 of 52 back-to-back readings of one job named a different must-have list (for example the recruiter swapped 2 of 6, the hiring manager 3 of 6) |
| [M-113](#m-113) | Résumé speed | Time and cost moved out of the build by readers on press | Readers and What's Next took 83–155 s of each 164–304 s run (6 runs), and about $0.031–0.033 and 50–110 s of each build (12 runs) |
| [M-114](#m-114) | Résumé speed | Cost and time of related evidence | 372–558 more Jev calls (1–1.5 cents) a run; selection about 1 s → 15–21 s; run 152–170 s vs 119–131 s; on one job 12 related bullets were written and all cut by the page fit |
| [M-115](#m-115) | Résumé cost | First Live résumé on Claude Sonnet 5.5 | 149 s and $0.331 in all ($0.298 Sonnet over 12 calls, $0.0066 Haiku subheadings, the rest Jev), 0 failed calls; the five parallel summary calls were $0.18 of it |
| [M-116](#m-116) | Résumé cost | Live's last 30 days on gpt-5-mini | 61 résumés, $3.60 on gpt-5-mini, 3.7M input and 1.3M output tokens |
| [M-117](#m-117) | Résumé cost | One résumé after the quality fixes | $0.290, two printed pages, all 10 written checks passing |
| [M-118](#m-118) | Navi | Routing reading for the application-form line | Job-chat messages that ask nothing about a form read 0.67–0.70; 10 asks about a form's questions or answers read 0.79–0.96 |
| [M-119](#m-119) | Navi | Cost of single Navi uses | A 5-turn test of Navi's view on the odds: $0.0233. Assessing a 10-requirement posting against 9 pieces (Jev plus one job-summary call): about $0.006. One Navi review turn: about $0.003–0.004 plus about 14 Jev calls. Search my record for this: about $0.0003 a press |
| [M-120](#m-120) | Discovery | Quick read against the full read | The same strong-or-not answer on 94.5% of requirements (23 lost, 23 gained) with about a tenth of the Jev questions; reading every nominated story: 94.8%; six: 93%; three: 88% |
| [M-121](#m-121) | Discovery | Fit labels from the quick read | The fit label unchanged on 14 of 16 roles (2 Strong → Partial, none the other way); weighted fit 2.9 points apart on average; 784 of 830 requirement answers the same |
| [M-122](#m-122) | Discovery | Cost of the quick read | $0.0176 a role on average ($0.0107–$0.0247), 251 story questions a role vs 3,214 in full; a full assessment about $0.06–$0.14; run total $0.41 |
| [M-123](#m-123) | Discovery | First real site search | 30 results (25 open, 5 closed); two full assessments at $0.059 (26 requirements) and $0.141 (68); the search took 223 s for three pages |
| [M-124](#m-124) | Discovery | Discover use before the one-page redesign | Compare opened 0 times; suggestions from feedback used 0 times; apply kits started from Discover 0 (all 28 kits for Discover jobs started from the job page) |
| [M-125](#m-125) | Discovery | Openings with no employer name | 135 |
| [M-126](#m-126) | Tracking | Job Fit Performance coverage | 79 applications, 24 listed (20 rejected, 4 interviewing), 4 with a fit; an earlier check: 78 applications, 31 with a fit (all retrospective), 6 reached interviewing |
| [M-127](#m-127) | Tracking | Cost of the example walkthrough | $0.0387 for the paid run; recording one piece about $0.0013 (nine $0.012) |
| [M-128](#m-128) | Tracking | Time to open the row menu | About 450 ms on an assessed job |
| [M-129](#m-129) | Interview prep | Time to write a reminder's prep | 12–14 s for a 24-hour email (budget 45 s) |
| [M-130](#m-130) | Interview prep | Introductions before and after `7db5086` | Unsupported lines 16 → 3; ready 8 → 17 of 24; untold reasons said as a feeling or mission 11 of 12 → 0 of 17; unsourced figures, revoked words and overstated ownership 0 → 0; current role said 0 → 22 of 22; lines of four or more items 17 → 15; writer cost $0.00246 → $0.00239 a call |
| [M-131](#m-131) | Interview prep | Calibration of the coach's and application chat's Jev readings | Concrete sentences 0.66–0.97 vs labels 0.07–0.44; interest-to-explore reasons 0.83–0.85 vs feeling or mission lines 0.11–0.50. Pieces holding a named work 0.74–0.99, other nearby pieces ≤ 0.65, no-work messages ≤ 0.20 (14 messages); "names" 0.45+ vs ≤ 0.15 (24); "missed" 0.82–0.96 vs real disputes ≤ 0.18 (14). Work told ≥ 0.59 vs feedback, approval or moving on ≤ 0.42 (52 messages, 78 sentences; 117 + 143 readings, $0.0042). The introduction lead's best piece ranked 19th of 60, beyond the 8 read, so the lead reads 24. "Another example": requests 0.69–0.98, other messages 0.03–0.33 (34 messages; paid check $0.0513, every request left the earlier work) |
| [M-132](#m-132) | Interview prep | Paid replays of coach and application-chat fixes | Coach-tool replays about $0.045–$0.054 each, one replayed turn 86 s (over the coach's own 75 s mark); the application-chat record-card fix proven on 5 Beta replays, $0.115 |
| [M-133](#m-133) | Model routing | The provider retirement on Live | Résumé runs failed on Live from 17:28 UTC (the first "deprecated" answer) to the schema fix's deploy at 17:56 UTC on 2026-12-11; the default was switched at 17:44, and the first Claude Sonnet 5.5 run failed at its first calls, at $0, on the schema |
| [M-134](#m-134) | Model routing | Structured-output schemas accepted by Claude Sonnet 5.5 | 25 of 25 résumé and shared schemas accepted; 5 needed rewording |
| [M-135](#m-135) | Operations | Runner throughput by work at once | 2 at once: about 1,110 model and Jev calls a minute; 3: 1,000–1,300; 16: 150–650, with the runner at 100% of one CPU (rolled back after 6 minutes). Each assessment took 128–588 s and about $0.08 (about 2,200 Jev readings), over 27 assessments |
| [M-136](#m-136) | Operations | Runner stall | No work claimed for about 12 hours (2026-12-08 06:26 → 18:42 UTC) on Live and Beta while the service reported itself running; slots were lost one per failed claim |
| [M-137](#m-137) | Operations | Backup clean-up | 636 old backups removed (47 GB); disk use 88% → 30%; every kept dump passed `pg_restore --list`. 22 Live pre-deploy backups are named in the session records for 2026-12-14 → 12-18 |
| [M-138](#m-138) | Governance | Registry, seeds and exemptions | 72 capabilities (rules 23, language model 21, Jev 20, embeddings 4, outside service 4) in 10 flows (67 in 9 at `00eac95`); 54 governed document seeds (49); 37 declared ungoverned stages (33); the model-assignment seed names 26 tasks (17 on Claude Haiku 5.5, 9 recommendation only); 39 background-work kinds (32) |
| [M-139](#m-139) | Governance | Jev credits used up | Every Jev call was refused for about 11 hours until the owner added credits; a Beta run completed with 604 refused readings |
| [M-140](#m-140) | Repository | Commits since the last release and since extraction | `00eac95..e900315`: 208 non-merge commits, all 208 with a Claude co-author trailer (149 Claude Opus 5.5, 59 Claude Fable 5.2), 1 merge; about 94 messages cite a decision or request of the owner (84 say "product owner"); busiest days 2026-12-14 (50), 11-13 (15), 12-09 (15); `git diff --shortstat`: 316 files, +45,064 / −2,904 lines. Since extraction (`0a83529`, 2026-10-03 → `e900315`): 1,064 non-merge commits, 1,017 with a Claude trailer, 130 merges |
| [M-141](#m-141) | Repository | Commits per ISO week since the last release | W44 17 · W45 10 · W46 38 · W47 13 · W48 0 · W49 0 · W50 55 · W51 72 · W52 3 |
| [M-142](#m-142) | Tests | Test functions | 4,244 test functions in 272 files at `e900315` (4,235 at `3bb67d8`; 3,548 in 230 at `00eac95`) |
| [M-143](#m-143) | Tests | Last recorded full-suite runs on Live code | 4,704 passed and 5 failed on `af84408` (2026-12-18, the parent of `3bb67d8`, Live before `e900315`); earlier 4,476 and 4,545 (12-14), 4,604 and 4,672 (12-15), each with the same 5 failures; 4,260 passed and 3 failed on `ec27aee` (12-08). Before the `e900315` deploy: only the 5 known failures, pass count not recorded |
| [M-144](#m-144) | Tests | Test functions in sharing, the connector and onboarding | `tests/sharing` 62 → 65; `tests/mcp_beta` 16 → 80 (64 for the submission flow); `test_resume_import.py` 21 → 33; `tests/web/test_first_five.py` 43 → 46; new: `test_looking_for.py` 12, `test_concept_vectors.py` 4, `test_posting_read_early.py` 4, `test_consent_choice.py` 6 |

## Entries

<a id="m-01"></a>
### M-01 — Prompt contamination in evidence canonicalization

| Field | |
|---|---|
| Value | 49.47% → 3.62% of proposals |
| Definition / denominator | Proposals whose citation was traceable to the Career Story summary the prompt itself supplied ÷ all proposals (141/285 → 5/138) |
| Sample | 8 real projections, one run per arm, paired before/after |
| Period | 2026-08-13 |
| Source | beta4 commit `4e8e3e0` (QC-1) body; Observatory fixture `tests/fixtures/qc1.py` at `dd881b7` (re-summed 2026-10-25) |
| Kind | Controlled before/after run, reproduced by a second instrument |
| System state | Earlier build (beta4), Beta data read-only, local models |
| Limits | One run per arm; counts differ ~20% between runs while rates differ 0.1–0.3 pp, so rates are the robust figure. Historical system. |

<a id="m-02"></a>
### M-02 — Admission yield of the canonicalization funnel

| Field | |
|---|---|
| Value | 19.65% → 45.65% (commit rounds to 20% → 46%) |
| Definition / denominator | Admitted ÷ proposals (56/285 → 63/138). "Admission" here is the canonicalization funnel, not résumé admission |
| Sample | Same 8 projections |
| Period | 2026-08-13 |
| Source | Same as M-01 |
| Kind | Controlled before/after run |
| System state | Earlier build |
| Limits | Same as M-01. Never conflate with résumé admission. |

<a id="m-03"></a>
### M-03 — Language-model cost of writing and reviewing one résumé

| Field | |
|---|---|
| Value | ≈ $0.11 per résumé ($3.59 / 32): selector + writer ≈ $0.06 ($1.94), two-seat review ≈ $0.03 ($0.97), editor, competencies and next actions ≈ $0.02 |
| Definition / denominator | Sum of `model_execution.cost_usd` for the owner's account over the stages resume_flow_writer, resume_recruiter_select, resume_coverage_review, resume_editor_review, resume_competencies, whats_next_actions ÷ complete résumé runs in the window |
| Sample | 32 complete runs (one account) |
| Period | 2026-10-21 00:00 → 2026-10-25 00:00 UTC |
| Source | Live `model_execution` + `resume_generation_run`, read-only aggregate query 2026-10-25 |
| Kind | Telemetry |
| System state | Live `7322289`-era code (recruiter-selects flow); gpt-5-mini default (before 2026-12-11), readers in every build (before `173274d`). Dated history, not today's cost; the Claude Sonnet 5.5 runs ([M-115](#m-115), [M-117](#m-117)) are a different state, never one series with this |
| Limits | Excludes Jev reading shared with assessment (stories_establishes $1.02 for the account in the window), embeddings and posting preparation; coverage-review cost includes re-reviews after person edits. Single user. |

<a id="m-04"></a>
### M-04 — Recorded cost per résumé run (run ledger)

| Field | |
|---|---|
| Value | mean $0.187, median $0.198 (min $0.083, max $0.284) |
| Definition / denominator | `resume_generation_run.cost_usd`: account-wide before/after difference of the call ledger across the run |
| Sample | 32 complete runs |
| Period | 2026-10-21 → 10-24 |
| Source | Live `resume_generation_run`, read-only |
| Kind | Telemetry |
| System state | Live; gpt-5-mini default (before 2026-12-11), readers in every build (before `173274d`). Dated history, not today's cost; the Claude Sonnet 5.5 runs ([M-115](#m-115), [M-117](#m-117)) are a different state, never one series with this |
| Limits | Upper bound: concurrent work on the same account (other builds, chat, discovery) is included (D-21). Do not quote as the cost of a résumé. |

<a id="m-05"></a>
### M-05 — Wall-clock time of a résumé run

| Field | |
|---|---|
| Value | median 207 s, mean 215 s; the bullets phase averages 86.5 s and the two-seat review 66.5 s |
| Definition / denominator | Sum of phase seconds per complete run |
| Sample | 32 complete runs |
| Period | 2026-10-21 → 10-24 |
| Source | Live `resume_generation_run.phases` |
| Kind | Telemetry |
| System state | Live; gpt-5-mini default (before 2026-12-11), readers in every build (before `173274d`). Dated history, not today's cost; the Claude Sonnet 5.5 runs ([M-115](#m-115), [M-117](#m-117)) are a different state, never one series with this |
| Limits | Includes queueing inside phases; per-call seconds are not recorded for writer/selector/reviewer calls (D-21). |

<a id="m-06"></a>
### M-06 — Run-ledger cost before the recruiter-selects flow

| Field | |
|---|---|
| Value | mean $0.105, median $0.073 |
| Definition / denominator | As M-04 |
| Sample | 25 complete runs |
| Period | 2026-10-06 → 10-13 |
| Source | Live `resume_generation_run` |
| Kind | Telemetry |
| System state | Earlier flows of the current app; gpt-5-mini default (before 2026-12-11). Dated history |
| Limits | Different system state from M-03/M-04 — not comparable as a trend. |

<a id="m-07"></a>
### M-07 — Bullets per résumé

| Field | |
|---|---|
| Value | mean 17.6 (min 9, max 30) |
| Definition / denominator | Bullets written by the recruiter-selects flow per complete run |
| Sample | 32 complete runs |
| Period | 2026-10-21 → 10-24 |
| Source | Live `resume_generation_run.phases` (bullets phase) |
| Kind | Telemetry |
| System state | Live; gpt-5-mini default (before 2026-12-11), readers in every build (before `173274d`). Dated history, not today's cost; the Claude Sonnet 5.5 runs ([M-115](#m-115), [M-117](#m-117)) are a different state, never one series with this |
| Limits | One person's career; number of roles varies. |

<a id="m-08"></a>
### M-08 — Applications recorded in a session

| Field | |
|---|---|
| Value | 13 jobs within 38.6 min (densest 40-min window); 16 in one evening; 44 jobs moved to Applied between 2026-10-09 and 10-24 |
| Definition / denominator | Distinct jobs moved to status Applied (undo events excluded), by the time the person recorded the status |
| Sample | 45 status events, one account |
| Period | 2026-10-09 → 10-24 |
| Source | Live `job_status_event`, read-only |
| Kind | Telemetry |
| System state | Live |
| Limits | Status time is when the person marked it, not when the employer received it. Throughput only — says nothing about interviews or offers. Status history before 2026-10-08 is undated. Dated history (period above). |

<a id="m-09"></a>
### M-09 — 21 applications in about 40 minutes

| Field | |
|---|---|
| Value | Not corroborated |
| Definition / denominator | Owner-reported session |
| Sample | — |
| Period | 2026-10 (owner recollection) |
| Source | Owner report |
| Kind | Owner-reported |
| System state | Live |
| Limits | Status telemetry shows at most 13 in any 40-minute window and 16 in one evening (M-08). Applications may have been submitted before being recorded; the claim is kept only as owner-reported. Dated history (period above). |

<a id="m-10"></a>
### M-10 — Discover funnel on Live

| Field | |
|---|---|
| Value | 18 runs: 4,290 found (incl. repeats across runs), 297 openings stored, 92 assessed against evidence, 54 recommended, 59 saved as opportunities; $1.86 total ($0–0.064 per ordinary run; $1.27 for the run that included the paid career-site index) |
| Definition / denominator | Run summaries: found → close (embedding ≥ 0.5, capped at 60) → assessed (Jev on requirement lines) → recommended (rules) |
| Sample | 18 runs, one account, 2 search profiles |
| Period | 2026-10-20 → 2026-10-25 |
| Source | Live `discovery_run`, `discovery_opening`, read-only |
| Kind | Telemetry |
| System state | Live |
| Limits | Close saturates at the 60 cap. Recommendation is not a hiring outcome. Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-11"></a>
### M-11 — Reach before and after widening sources

| Field | |
|---|---|
| Value | Before: 578 found → 34 close → 8 read. After (next comparable manual run): 338 found → 60 close → 30 read → 21 recommended, $0.048 |
| Definition / denominator | As M-10 |
| Sample | One run each |
| Period | 2026-10-20 |
| Source | Commit `e801ffa` (before); Live `discovery_run` 6 and 7 (both verified in telemetry) |
| Kind | Telemetry, uncontrolled before/after |
| System state | Live |
| Limits | Not a controlled comparison: the same change raised the read cap from 8 to 30 per run, "close" is capped at 60, and "found" fell; different queries and days. Shows the funnel's shape, not the effect of new sources. Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-12"></a>
### M-12 — Hosted career-site index pilot

| Field | |
|---|---|
| Value | 2 title-led searches: 40 jobs, 0 overlap with existing sources, 37 close, 10 recommended (~$0.05 per relevant job); 25 of 40 on systems the other sources cannot read; responsibility-led searches returned 1 and 0 jobs |
| Definition / denominator | Pilot on a copy of the owner's account |
| Sample | 6 searches, 69 jobs, $0.888 billed of $1 approved |
| Period | 2026-10-21 |
| Source | Session record; "10 recommended in 40" and the responsibility-led result are also recorded in `app/discovery/indexed.py` comments |
| Kind | Session record (partly corroborated in code) |
| System state | Beta |
| Limits | Small pilot; one person's targets; supported the admin-only, title-led design. Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-13"></a>
### M-13 — Would-a-reader-pass call vs reviewer verdict

| Field | |
|---|---|
| Value | Recruiter seat right 84% (always-forward baseline 74%); hiring-manager seat 79% (58%) |
| Definition / denominator | Jev "would pass" with missing at ≥ 0.6 vs the coverage reviewers' advance yes/no on the same job |
| Sample | 19 reviewed résumés, one account |
| Period | 2026-10-23 |
| Source | Commit `766061f`; `app/pipeline/assessment.py` constants |
| Kind | Offline replay on Live data |
| System state | Live data; calibrated against reviewer readings that ran on gpt-5-mini. Since 2026-12-11 the readers run on Claude Sonnet 5.5, so readings before and after differ by model ([D-51](05-discrepancies.md#d-51)). Figures unchanged |
| Limits | The "reviewers" are the app's model personas, not people; not joined to hiring outcomes; one account. |

<a id="m-14"></a>
### M-14 — Chance a requirement is called a critical weakness

| Field | |
|---|---|
| Value | missing 76% (n=75); light but core and < 0.1: 91% (32); light < 0.2: 48% (258); < 0.3: 35% (222); other light: 24% (343); strong: 10% |
| Definition / denominator | Reviewer coverage partial/absent and marked critical, by assessment fit |
| Sample | 55 reviewed résumés, one account |
| Period | 2026-10-23/24 |
| Source | `app/pipeline/assessment.py` (`NOTICED`); commit `6026681` |
| Kind | Offline replay on Live data |
| System state | Live data; calibrated against reviewer readings that ran on gpt-5-mini. Since 2026-12-11 the readers run on Claude Sonnet 5.5, so readings before and after differ by model ([D-51](05-discrepancies.md#d-51)). Figures unchanged |
| Limits | Same as M-13. |

<a id="m-15"></a>
### M-15 — Lightly shown requirements written strong

| Field | |
|---|---|
| Value | 320 of 602 |
| Definition / denominator | Light at assessment vs strong in the reviewers' reading of the written résumé |
| Sample | 19 résumés |
| Period | 2026-10-22/23 |
| Source | Commit `766061f` |
| Kind | Offline replay |
| System state | Live data; calibrated against reviewer readings that ran on gpt-5-mini. Since 2026-12-11 the readers run on Claude Sonnet 5.5, so readings before and after differ by model ([D-51](05-discrepancies.md#d-51)). Figures unchanged |
| Limits | Same as M-13; this is why "light" is never a deal-breaker. |

<a id="m-16"></a>
### M-16 — Posting lines that are not requirements

| Field | |
|---|---|
| Value | 143 of 500 (29%) set aside by Jev; all junk on inspection |
| Definition / denominator | Jev "is this a requirement?" < 0.5 |
| Sample | 500 lines from 16 postings |
| Period | 2026-10-12 |
| Source | `app/pipeline/requirement_filter.py`; commit `4452c6d` |
| Kind | Inspection |
| System state | Live data |
| Limits | One inspector; no recall estimate. |

<a id="m-17"></a>
### M-17 — Summaries over the readability limit

*Describes the summary path superseded on Live on 2026-10-28 ([A-101](03-claim-index.md#a-101)); Live summaries are now written to the page's own character cap ([M-65](#m-65)).*

| Field | |
|---|---|
| Value | 73% of executive summaries and 96% of role summaries → 0 of 20 each after the shape change |
| Definition / denominator | Summaries over the readability threshold. Before: ten Live days asking for one text "of at most N words". After: replay asking for at most 3 sentences of at most 15 words (2 for a role summary), requested in the prompt |
| Sample | Live 10 days; 20 + 20 replay |
| Period | 2026-10-22 |
| Source | Commit `2d3482b`; `app/resume/recruiter_flow.py` |
| Kind | Before/after replay |
| System state | Live data |
| Limits | Shape still prompt-enforced. |

<a id="m-18"></a>
### M-18 — Bullets after narrowing the story picker (experiment)

| Field | |
|---|---|
| Value | 18–20 → 10–13 bullets, no gain the reviewers found |
| Definition / denominator | Bullet count on three Beta résumés |
| Sample | 3 résumés |
| Period | 2026-10-23 |
| Source | Beta commits `4e4f206` → `4c2f06d` |
| Kind | Small A/B |
| System state | Beta |
| Limits | Reverted; never on Live. |

<a id="m-19"></a>
### M-19 — Haiku 5.5 vs gpt-5-mini on short tasks (replay)

| Field | |
|---|---|
| Value | Chat: 8 s vs 13 s at about half the cost (6 chats); evidence answers 4 s vs 7 s at about a quarter (5); claim extraction about a tenth of the cost with every claim kept (6); concept indexing: Haiku tagged 2 of 21 concepts (10 calls); relationship review same verdict on 55% of 105 pieces; demand reading 62% of 37 |
| Definition / denominator | Replay of real recent calls; agreement with gpt-5-mini, which is not ground truth |
| Sample | 50 real calls |
| Period | 2026-10-19 |
| Source | `app/documents/seeds/model_assignments_v1.md` (`why` lines) |
| Kind | Replay experiment |
| System state | Copy of Live; trials against gpt-5-mini as Live's default. Their conclusion, gpt-5-mini kept for résumé work, ended on 2026-12-11 ([P-40](03-claim-index.md#p-40)). Figures unchanged |
| Limits | Very small samples; recorded as the evidence behind each assignment. |

<a id="m-20"></a>
### M-20 — Résumé trial

| Field | |
|---|---|
| Value | Haiku at high effort ≈ half the cost, but reviewers counted fewer relevant accomplishments on 4 of 6 postings; Haiku's résumés carried 2–4 grammar slips where gpt-5-mini's had none; Sonnet ≈ 3× the cost |
| Definition / denominator | Same reviewer for all |
| Sample | 6 postings |
| Period | 2026-10-19 |
| Source | `app/documents/seeds/model_assignments_v1.md`; trial branch `anthropic-trial` |
| Kind | Experiment (single runs) |
| System state | Copy of Live (dropped after); trials against gpt-5-mini as Live's default. Their conclusion, gpt-5-mini kept for résumé work, ended on 2026-12-11 ([P-40](03-claim-index.md#p-40)). Figures unchanged |
| Limits | Single runs are noisy; the trial database was dropped, so only the recorded conclusions remain. |

<a id="m-21"></a>
### M-21 — Evidence-chat turn cost

| Field | |
|---|---|
| Value | Mean $0.0033 per call (108 calls, p50 11.5 s); Beta measurement on the caching day: $0.003–0.005 → $0.0017–0.0023 per turn, about 13k of 25k tokens read from cache. An earlier quote of "$0.02 a turn" was the estimate passed to the spend check; measured cost was about $0.004 |
| Definition / denominator | `model_execution.cost_usd` for stage evidence_chat (Haiku) |
| Sample | 108 Live calls; Beta probe |
| Period | 2026-10-21 → 10-24 (Live; the window opens on the day caching shipped); 2026-10-21 (Beta) |
| Source | Live telemetry; session record for the Beta probe; commits `95c0297`, `f9332c7` |
| Kind | Telemetry + session record |
| System state | Live / Beta |
| Limits | Live mean includes long gap-discovery turns; the $0.02 figure seen in code is an estimate passed to the ceiling check, never a cost. |

<a id="m-22"></a>
### M-22 — Evidence reading vs exhaustive review

| Field | |
|---|---|
| Value | 1,164 → 68 judgments, 105 → 15 calls, 267 → 46.1 s, $0.4507 → $0.0385 per posting |
| Definition / denominator | Old: every candidate judged by a model; new: six pieces per demand, read once, eight calls in parallel |
| Sample | 1 posting |
| Period | 2026-10-05 |
| Source | Commits `8bedc4c`, `2068a41` |
| Kind | Measured run |
| System state | Local / then Live |
| Limits | One posting; later replaced by Jev ranking and stories. |

<a id="m-23"></a>
### M-23 — Jev vs cosine at keeping directly relevant evidence

| Field | |
|---|---|
| Value | Jev's top 4 kept 461 of 531 direct pieces vs cosine's 413; Jev's sure cases agreed with the model reader 93% |
| Definition / denominator | Direct pieces per the model reader's verdicts |
| Sample | 309 Live readings |
| Period | 2026-10-12 |
| Source | Commit `d897201` |
| Kind | Offline comparison |
| System state | Live data |
| Limits | Reference is a model's verdicts, not human labels. |

<a id="m-24"></a>
### M-24 — Jev stability on a repeated input

| Field | |
|---|---|
| Value | 0.45–0.54 across 11 runs (flips at 0.5) |
| Definition / denominator | Repeated identical question |
| Sample | 1 input × 11 |
| Period | 2026-10-21 |
| Source | Commit `346d751` |
| Kind | Probe |
| System state | Beta |
| Limits | Led to reusing the first stored reading for identical inputs. |

<a id="m-25"></a>
### M-25 — Sentence-level vs assertion-level grounding

| Field | |
|---|---|
| Value | Old validator: 48/48 statements established; assertion-level: 19/48 fully established; adversarial set 9/9 correct after two bug fixes |
| Definition / denominator | Statements in 5 artifacts; frozen adversarial cases |
| Sample | 48 statements; 9 cases |
| Period | 2026-10-03 |
| Source | `docs/measurement-calibration.md`; commit `335e8d4` |
| Kind | Measured experiment |
| System state | Local |
| Limits | Tiny n; one job. |

<a id="m-26"></a>
### M-26 — Evaluator variance on an unchanged artifact

| Field | |
|---|---|
| Value | Major findings ranged by up to 3 across four blind readings (7,7,6,5 and 6,8,5,5; declared tolerance ±3); an optimizer acceptance inside that noise was reversed |
| Definition / denominator | 4 blind readings × 2 artifacts |
| Sample | 8 readings |
| Period | 2026-10-03 |
| Source | Commit `335e8d4`; `docs/measurement-calibration.md` |
| Kind | Repeated measurement |
| System state | Local |
| Limits | n = 4 per artifact. |

<a id="m-27"></a>
### M-27 — Requirement × role top-3 reproduction

| Field | |
|---|---|
| Value | Indexing score reproduced the reference exactly in 21.3% (item recall 55.0%); requirement↔evidence cosine needed depth 27 for lossless top-3; deterministic floor 24 (765 slots vs 1,142) |
| Definition / denominator | 47 contested pairs; a gpt-5-mini top-3 reference (not ground truth) |
| Sample | 1 frozen posting |
| Period | 2026-10-03 |
| Source | `docs/vector-ranking-check.md`, `docs/direct-evidence-similarity.md`, `docs/p99-candidate-reduction.md` |
| Kind | Controlled offline experiments |
| System state | Local |
| Limits | One posting; reference is a model's ranking. |

<a id="m-28"></a>
### M-28 — Hosted reranker vs Jev on the same population

| Field | |
|---|---|
| Value | Voyage reranker: depth 22, rank correlation 0.365 with the dense ordering and 0.359 with the cascade, $0.0028, p50 185 ms; Jev: depth 17 (17–22 over tie orders), p50 146 ms, $0.0223 |
| Definition / denominator | Depth needed to keep all three reference pieces |
| Sample | 47 pairs |
| Period | 2026-10-03 |
| Source | `docs/hosted-reranker-experiment.md`, `docs/jev-reranker-experiment.md` |
| Kind | Controlled offline experiments |
| System state | Local |
| Limits | Experiment questions pre-registered in code; nothing promoted from these documents directly. |

<a id="m-29"></a>
### M-29 — Page load while background work ran

| Field | |
|---|---|
| Value | 4–6 s instead of ~1 s per opportunity page |
| Definition / denominator | Observed on Live while Chart My Course ran in the web process |
| Sample | Observation |
| Period | 2026-10-19 |
| Source | Commit `4c984f8` |
| Kind | Observation |
| System state | Live |
| Limits | No "after" figure recorded. |

<a id="m-30"></a>
### M-30 — Test suite

| Field | |
|---|---|
| Value | 209 files, 3,167 test functions (static); last recorded full run 3,135 passed / 0 failed / 141 skipped |
| Definition / denominator | Static count at `7322289`; run result from the unification session |
| Sample | — |
| Period | 2026-10-21 (run); 2026-10-25 (count) |
| Source | `tests/`; session record |
| Kind | Count + session record |
| System state | Local suite |
| Limits | Functions ≠ collected cases. Most of the 141 skips audit historical data lost on 2026-10-05; the rest need private files or tools not present in the checkout. Dated (to 2026-10-25); today's figures are [M-142](#m-142) and [M-143](#m-143). |

<a id="m-31"></a>
### M-31 — Commits and co-authorship

| Field | |
|---|---|
| Value | 683 non-merge commits from 2026-10-03 to 10-24, 652 (95.5%) with a Claude co-author trailer; busiest days 73, 62, 56 and 50 non-merge commits; by a rough text search about 112 of 621 distinct messages cite a decision or request of the owner |
| Definition / denominator | `git log 7322289` |
| Sample | — |
| Period | 2026-10-03 → 10-24 |
| Source | Git |
| Kind | Count |
| System state | Repository |
| Limits | Size, not quality; trailers record co-authorship, not the split of work. Dated (to 2026-10-24); today's figures are [M-140](#m-140). 39 of the 683 commits are not in Live's history: Live was rebuilt by cherry-pick from 2026-10-28. |

<a id="m-32"></a>
### M-32 — Reservations vs charges

| Field | |
|---|---|
| Value | $113.66 reserved vs $12.39 charged (9.2×) over 14,377 requests |
| Definition / denominator | Worst-case hold before sending vs reconciled charge |
| Sample | 14,377 requests |
| Period | ≈ 2026-09-10 |
| Source | beta4 `inference_budget.py:240-252`; ledger SYS-053 |
| Kind | Telemetry (historical) |
| System state | Earlier build |
| Limits | Not a bill. |

<a id="m-33"></a>
### M-33 — Deterministic validators vs a model validator at judging support

| Field | |
|---|---|
| Value | 5, 5, 6 and 7 of 17 (chance ≈ 6) vs 13/17 |
| Definition / denominator | Agreement with frozen labels |
| Sample | 17 cases |
| Period | 2026-08-11 |
| Source | beta4 commit `6a88ea8`; ledger EAR-060 |
| Kind | Measured experiment |
| System state | Earlier build, local models |
| Limits | Small n. |

<a id="m-34"></a>
### M-34 — Persisting gated findings

| Field | |
|---|---|
| Value | Re-judging every run gave 16, then 2, then 7 established requirements on an unchanged posting; persisting gated findings raised pair agreement 170 → 197 of 248, and an unchanged rerun took ~2 s at $0 with 21/21 identical |
| Definition / denominator | Agreement across runs |
| Sample | 248 pairs |
| Period | 2026-09-17 |
| Source | beta4 commit `3dd55f1`; ledger SYS-018, LAT-055 (sanitized) |
| Kind | Measured runs |
| System state | Earlier build, Live and Beta |
| Limits | Mixed states; quoted as recorded. |

<a id="m-35"></a>
### M-35 — First one-button résumé of the extracted application

| Field | |
|---|---|
| Value | 868 s, $0.2541, 31 calls; grounding alone 493.5 s (two thirds of the generation) |
| Definition / denominator | One run of the then-current pipeline (warm cache) |
| Sample | 1 posting |
| Period | 2026-10-04 |
| Source | Commit `2cd7811`; `app/resume/drafting.py` comment |
| Kind | Measured run |
| System state | Local / earlier flow |
| Limits | Different system state from M-03/M-05; not a trend. |

<a id="m-36"></a>
### M-36 — Chat effort for plain questions

| Field | |
|---|---|
| Value | About 45% less time at low reasoning effort, with answers judged as good on questions (wrong once on a hard correction, which keeps medium effort) |
| Definition / denominator | Replay of real chat turns at low vs medium effort |
| Sample | 13 turns |
| Period | 2026-10-23 |
| Source | Commit `5a8456a` |
| Kind | Replay |
| System state | Live turns replayed |
| Limits | Small sample. |

<a id="m-37"></a>
### M-37 — Jev filter before the costly relationship review

| Field | |
|---|---|
| Value | 16.4% of 122 requirement × role pairs would have lost evidence; projected saving ~$1.03 per $1.11 review |
| Definition / denominator | Requirement × role pairs whose only supporting evidence the filter would have removed |
| Sample | 122 requirement × role pairs |
| Period | 2026-10-04 |
| Source | `docs/review-filter-economics.md`; commit `c8943e1` |
| Kind | Controlled offline experiment |
| System state | Local |
| Limits | Refuted as designed; the review it costed was later replaced outright. |

<a id="m-38"></a>
### M-38 — Frozen baseline + coverage floor for rebuilds

| Field | |
|---|---|
| Value | Regressions 4 → 0; rebuild $0.072 / 154 s → $0.028 / 86 s |
| Definition / denominator | Requirements whose coverage fell on a rebuild |
| Sample | 1 posting, 4 rebuilds |
| Period | 2026-10-07 |
| Source | `docs/unified-resume-review.md`; commits `69bcaae` → `6b6eb1a` |
| Kind | Controlled experiment |
| System state | Beta persona |
| Limits | Adopted for the older writer path, which Live no longer runs. |

<a id="m-39"></a>
### M-39 — Reusing proven bullets across jobs

| Field | |
|---|---|
| Value | 0–1 writer calls saved, 13–60 s added |
| Definition / denominator | Calls and wall clock with vs without reuse |
| Sample | Small set of rebuilds |
| Period | 2026-10-07 |
| Source | `docs/projection-reuse-experiment.md`; commits `60062a9` → `9391b5f` |
| Kind | Controlled experiment |
| System state | Local |
| Limits | Feature removed and its table dropped. |

<a id="m-40"></a>
### M-40 — Named-artifact certainty routing

| Field | |
|---|---|
| Value | Routed result equaled the fallback on 47 of 47 pairs; precision 2/2, recall 2/3 |
| Definition / denominator | Pairs where routing changed the outcome |
| Sample | 47 pairs |
| Period | 2026-10-03 |
| Source | `docs/deterministic-certainty-routing.md`; commit `2561e63` |
| Kind | Controlled offline experiment |
| System state | Local |
| Limits | Not built; kept as reporting (named tools and credentials coverage). |

<a id="m-41"></a>
### M-41 — Repeat-detection thresholds

| Field | |
|---|---|
| Value | Shared facts: 22 within-role sentence pairs at cosine ≥ 0.70, repeats read 0.86–0.94 and different work ≤ 0.84 (threshold 0.85); twin bullets: repeats 0.75–0.81, different ≤ 0.66 (threshold 0.75) |
| Definition / denominator | Jev same-accomplishment / "would a recruiter think the second repeats the first?" |
| Sample | 83 stories, 363 sentences; 897 bullet pairs from the last 10 résumés |
| Period | 2026-10-24 |
| Source | `app/resume/overlap.py`, `app/resume/summary_cover.py`; commit `7322289` |
| Kind | Threshold calibration on Live data |
| System state | Live data |
| Limits | One record; post-deploy effect not yet measured. |

<a id="m-42"></a>
### M-42 — Human-labeled evaluation set (earlier build)

| Field | |
|---|---|
| Value | Eval Set v1: 47 blind human-judged pairs, baseline 37/47 (78.7%) → 38/47 (80.9%); a sealed 56-pair holdout has no recorded result |
| Definition / denominator | Agreement of the obligation gate with human labels |
| Sample | 47 pairs |
| Period | 2026-09-25 |
| Source | beta4 commits `10a7501`, `8f9baa0`; ledger SYS-007, SYS-008, LAT-080 |
| Kind | Human-labeled experiment |
| System state | Earlier build |
| Limits | One-pair difference; v1 later judged to measure the wrong thing; no equivalent for the current pipeline. |

<a id="m-43"></a>
### M-43 — Bullets with phrases copied from the requirement

| Field | |
|---|---|
| Value | 2 of 220 on Live; 52 of 265 on Beta |
| Definition / denominator | Runs of ≥ 2 words copied from the requirement the bullet answered |
| Sample | 485 bullets |
| Period | 2026-10-12 |
| Source | `app/resume/borrowed.py` comment; commit `9dd2354` |
| Kind | Count |
| System state | Live and Beta (older writer, which saw requirement text) |
| Limits | Beta hits concentrated in one test account; the check became unnecessary once the writer stopped seeing requirements. |

<a id="m-44"></a>
### M-44 — Shared-link question cost

| Field | |
|---|---|
| Value | About $0.0047 per question |
| Definition / denominator | `model_execution` cost of one answer |
| Sample | Development runs |
| Period | 2026-10-05 |
| Source | Commit `a072e68` |
| Kind | Measured |
| System state | Earlier version of the share link |
| Limits | Small sample; the conversation link (2026-10-22) uses a similar single call. |

<a id="m-45"></a>
### M-45 — Gap themes

| Field | |
|---|---|
| Value | 13 related compliance requirements → 1 theme; 11 growth requirements → 3; 10 requirements on a third posting → 4 |
| Definition / denominator | Average-link grouping at Jev ≥ 0.5 over cosine-near pairs |
| Sample | 8 jobs, one account |
| Period | 2026-10-24 |
| Source | `app/evidence/themes.py` comment; commit `294d859` |
| Kind | Measured |
| System state | Live data |
| Limits | Few jobs; tests stub Jev. |

<a id="m-46"></a>
### M-46 — One job's gap record reconciled

| Field | |
|---|---|
| Value | 16 gaps: 12 reviewed (7 with new evidence, 5 with no more to add), 1 in progress, 3 still to explore |
| Definition / denominator | Discovery ledger read from the turns |
| Sample | 1 job |
| Period | 2026-10-22 |
| Source | Session record (Live reconciliation) |
| Kind | Session record |
| System state | Live |
| Limits | One job; illustrative, not a rate. |

<a id="m-47"></a>
### M-47 — Paid test of a full gap conversation

| Field | |
|---|---|
| Value | $0.020 for a full run that found four defects (fields not nested, draft holding only the last turn's facts, question appended twice, facts restated on reopen) |
| Definition / denominator | Beta run under an approved budget |
| Sample | 1 run |
| Period | 2026-10-22 |
| Source | Session record; fixes in the evidence-chat policy and `app/evidence/discovery.py` |
| Kind | Session record |
| System state | Beta |
| Limits | Single run. |

<a id="m-48"></a>
### M-48 — Legacy release suite at the end of the earlier build

| Field | |
|---|---|
| Value | 9,453 passed / 27 failed, each failure classified |
| Definition / denominator | Full legacy release suite |
| Sample | One run |
| Period | 2026-09-30 |
| Source | beta4 commit `90cf2d1` |
| Kind | Measured run (commit message) |
| System state | Earlier build |
| Limits | Size and churn evidence, not quality. |

<a id="m-49"></a>
### M-49 — Test suite at extraction vs the earlier build

| Field | |
|---|---|
| Value | 117 contracts in 3.16 s vs 10,541 in the earlier build |
| Definition / denominator | Full suite of the extracted application on day one |
| Sample | One run |
| Period | 2026-10-03 |
| Source | Commit `461a0e7`; `docs/migration-report.md` |
| Kind | Measured run |
| System state | Local |
| Limits | The suite has since grown to 3,167 test functions (M-30); the "under 1,000" goal was not kept. |

<a id="m-50"></a>
### M-50 — Agent-instruction file size in the earlier build

| Field | |
|---|---|
| Value | 130 → 1,030 lines across 55 commits |
| Definition / denominator | Lines in the project's agent instructions |
| Sample | — |
| Period | 2026-08-10 → 09-29 |
| Source | Baseline ledger NUM-060 |
| Kind | Count |
| System state | Earlier build |
| Limits | Size, not quality; the current project rules file is short by design. |

<a id="m-51"></a>
### M-51 — Cost of preparing and assessing a job (Chart My Course, now pressed as Assess my fit)

| Field | |
|---|---|
| Value | mean $0.0198, median $0.0148, mean 53.7 s per preparation run |
| Definition / denominator | `job_preparation_run.cost_usd` (account-wide ledger difference across the run) and seconds |
| Sample | 89 complete runs on 29 jobs, one account |
| Period | 2026-10-21 → 10-24 |
| Source | Live `job_preparation_run`, read-only |
| Kind | Telemetry |
| System state | Live; gpt-5-mini default (before 2026-12-11) for its model steps. Dated history |
| Limits | Upper-bound definition as M-04; Jev reading dominates. Jobs were prepared about 3.1 times each in the window (89 runs on 29 jobs). Not additive with M-03: M-03 excludes the Jev story reading that assessment pays for. |

<a id="m-52"></a>
### M-52 — Evidence count after story composition

| Field | |
|---|---|
| Value | 176 "evidence pieces" → 86 examples on one account |
| Definition / denominator | Distinct non-retired stories with a current document, before vs after fragments were glued |
| Sample | One account |
| Period | 2026-10-13 (observed 2026-10-19) |
| Source | Commit `5db5ab3` |
| Kind | Measured count |
| System state | Live |
| Limits | One record; nothing deleted — merged fragments count once. |

<a id="m-53"></a>
### M-53 — Splitting already-glued stories (experiment)

| Field | |
|---|---|
| Value | 20 strong requirements became light and 3 became stronger, over 63 jobs |
| Definition / denominator | Requirement strength before vs after splitting merged stories, on a rolled-back Beta session |
| Sample | 63 jobs |
| Period | 2026-10-23 |
| Source | Session record |
| Kind | Session record |
| System state | Beta (copy of Live data) |
| Limits | Rejected; not in a commit or document. |

<a id="m-54"></a>
### M-54 — Role agreement before the bullet constraint

| Field | |
|---|---|
| Value | 0 disagreements across 12,440 candidates, 46 selections and 34 bullets |
| Definition / denominator | Rows whose cited evidence belonged to a different role than the bullet |
| Sample | One database |
| Period | 2026-10-07 |
| Source | Migration `c5e1a9d47b20` docstring; commit `9dd1a46` |
| Kind | Database check |
| System state | Local corpus |
| Limits | The constraint codified existing behavior. |

<a id="m-55"></a>
### M-55 — Data-loss incident

| Field | |
|---|---|
| Value | 17,183 rows across 50 tables deleted; suite went from 1,298 passed / 1 failed to 1,182 passed / 84 failed / 19 errors; 215 of 221 retired events would have been re-indexed by the re-import |
| Definition / denominator | Rows removed by a cleanup script connected as the schema owner; suite results before and after |
| Sample | Whole local database |
| Period | 2026-10-05 |
| Source | Commit `fb2caa7`; `docs/historical-provenance.md` |
| Kind | Incident record |
| System state | Local corpus database |
| Limits | Frozen measurement artifacts were lost permanently and are documented as lost. |

<a id="m-56"></a>
### M-56 — Bullets matched to stories by position

| Field | |
|---|---|
| Value | 17 bullets written from 15 stories; every bullet after the first split was stored against the wrong story |
| Definition / denominator | Bullets vs stories in one production run |
| Sample | 1 run |
| Period | 2026-10-24 |
| Source | Commit `7322289` |
| Kind | Defect record |
| System state | Live |
| Limits | Fixed by the story-number schema in the same commit. |

<a id="m-57"></a>
### M-57 — Strong evidence written weakly

| Field | |
|---|---|
| Value | About 1 in 6 requirements assessed strong came out partial or absent on the reviewed résumé |
| Definition / denominator | Assessment strength vs the model reviewers' coverage reading of the written résumé |
| Sample | Reviewed résumés (count not stated) |
| Period | 2026-10-23 |
| Source | Beta commit `4e4f206` (not in Live history) |
| Kind | Replay |
| System state | Live data, Beta commit |
| Limits | The attempted fix was reverted (M-18); the figure is not computed by any Live code. |

<a id="m-58"></a>
### M-58 — Gap list vs reviewer verdicts (before the gap redefinition)

| Field | |
|---|---|
| Value | One job showed 15 gaps while both model reviewers would advance the candidate |
| Definition / denominator | Gaps listed vs the reviewers' advance verdicts |
| Sample | 1 job |
| Period | 2026-10-23 |
| Source | Session record (owner report that prompted the change) |
| Kind | Owner-reported observation |
| System state | Live |
| Limits | Single example; the trigger for "a gap is what a reader would pass on". |

<a id="m-59"></a>
### M-59 — Jev question latency

| Field | |
|---|---|
| Value | p50 0.31–1.10 s depending on the question (e.g. 0.31 s repeat labels, 0.34 s interview evidence, 1.10 s story reading); Jev runs up to 32 questions at a time |
| Definition / denominator | `model_execution.seconds` by Jev stage |
| Sample | Thousands of calls per stage |
| Period | 2026-10-21 → 10-24 |
| Source | Live `model_execution`, read-only |
| Kind | Telemetry |
| System state | Live |
| Limits | Network latency to a hosted service; varies by load. |

<a id="m-60"></a>
### M-60 — Résumé cost and time on Live after the speed route

| Field | |
|---|---|
| Value | 17 complete runs: cost mean $0.160, median $0.128 (min $0.103, max $0.278); time mean 214 s, median 210 s (min 165 s, max 304 s). Per run, by stage: selector $0.0130 (5.1 calls), bullet writer $0.0135 (3.8 calls), summaries (`resume_summary_tool`) $0.0222 (6.5 calls) |
| Definition / denominator | Run figures: `resume_generation_run.cost_usd` (the run ledger, as M-04) and `seconds` of runs in state complete. Stage figures: sum of `model_execution.cost_usd` and count of rows per stage, keyed to each run by `input_artifact->>'selection_run'`, ÷ runs |
| Sample | 17 complete runs (one account); no run ended in another state |
| Period | 2026-10-30 00:58:52 UTC (Live deploy of `77acb9c`, from the host's deploy history) → 2026-10-31 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live `77acb9c` … `00eac95`: bullets written as their finished line, summaries from a positioning brief at low reasoning, started beside the bullets ([A-11](03-claim-index.md#a-11), [A-82](03-claim-index.md#a-82), [A-88](03-claim-index.md#a-88)); gpt-5-mini default (before 2026-12-11). Dated history: "on Live" means Live in this period |
| Limits | A different system state from M-04/M-05 (mean $0.187 / median $0.198; median 207 s): side by side, not a trend (rule 1). The run cost is an upper bound for the same reason as M-04 ([D-21](05-discrepancies.md#d-21)). I asked for half the time and the cost; M-05 and M-60 are different system states, and neither shows the run time halved. Per-call seconds are not recorded for these stages ([P-17](03-claim-index.md#p-17)). |

<a id="m-61"></a>
### M-61 — Summary time at low vs medium reasoning

| Field | |
|---|---|
| Value | 86 s at low reasoning vs 148 s and 174 s at medium. Jev support per sentence of the professional summary .51 / .89 / .69 at low vs .62 / .89 / .48 and .60 / .89 / .48 at medium; every role summary supported, no flag, within the page's cap, with about a third of the reasoning |
| Definition / denominator | Time of the summary steps (planner and writers) in one résumé run; Jev's support reading of each of the professional summary's three sentences |
| Sample | 1 run at low vs 2 runs at medium, one posting |
| Period | 2026-10-29 |
| Source | Commit `85de28a`; `app/resume/main_summary.py` (`EFFORT` comment) |
| Kind | Measured run |
| System state | Beta (data refreshed from Live); gpt-5-mini default (before 2026-12-11) |
| Limits | n = 3, one posting. Summary time only, not a whole-résumé time; Live runs of the days after are in [M-60](#m-60). |

<a id="m-62"></a>
### M-62 — Characters that fit two printed lines

| Field | |
|---|---|
| Value | Every bullet of up to 228 characters printed on two lines; one of 244 printed on three, which the page measure (122 characters a line) counted as two → threshold 220 characters. Earlier, the page measure matched the print for all 56 bullets of three résumés |
| Definition / denominator | Printed lines of each bullet in downloaded PDF résumés against its length in characters |
| Sample | 78 bullets in four downloaded résumés; earlier 56 bullets in three |
| Period | 2026-10-29 |
| Source | Commits `7411d3f`, `77acb9c`; `app/resume/recruiter_flow.py` (`TWO_LINES` comment) |
| Kind | Measured run (downloaded PDFs) |
| System state | Beta |
| Limits | One person's résumé template and font. 220 is the design limit taken from it ([A-91](03-claim-index.md#a-91)). |

<a id="m-63"></a>
### M-63 — Finished-line bullets on fixed inputs

| Field | |
|---|---|
| Value | The same 20 bullets in the same order and the same 40 printed lines; 3 writer calls where there were 6 |
| Definition / denominator | One earlier run's inputs written again with bullets drafted as their finished line and only bullets past two printed lines shortened |
| Sample | One run's inputs |
| Period | 2026-10-29 |
| Source | Commit `7411d3f` |
| Kind | Replay |
| System state | Beta |
| Limits | One résumé. Shows no bullet lost or reordered and fewer calls; says nothing about wording quality. |

<a id="m-64"></a>
### M-64 — Polish experiment: meaning changed

| Field | |
|---|---|
| Value | Meaning changed in 6 of 23 bullets at low reasoning and 8 at medium, different bullets each time; none flagged as unclear. An earlier expanding instruction grew one bullet from 29 to 62 words |
| Definition / denominator | Bullets whose polished copy said something different from the kept text ÷ bullets in the run |
| Sample | One run's 23 bullets, at two reasoning levels |
| Period | 2026-10-29 |
| Source | Commits `61362ff`, `f23ed14` |
| Kind | Replay |
| System state | Beta |
| Limits | One résumé; "meaning changed" was judged in the working session. The experiment was closed ([A-97](03-claim-index.md#a-97)). |

<a id="m-65"></a>
### M-65 — A summary over the page's cap

| Field | |
|---|---|
| Value | 538 characters against a 520-character cap; the page dropped the third sentence |
| Definition / denominator | Length of one professional summary against the writing policy's `executive_summary.max_chars` |
| Sample | One run |
| Period | 2026-10-28 |
| Source | Commit `29754f5` |
| Kind | Measured run |
| System state | Beta |
| Limits | One example; it is why the summary is now written to the page's own cap. |

<a id="m-66"></a>
### M-66 — Citation re-reading before caching

| Field | |
|---|---|
| Value | About 1,100 (requirement, line) Jev pairs per view and 60–130 s per view; 3,276 readings in three views |
| Definition / denominator | Jev readings asked to re-cite reworded lines when a review page was opened, before the readings were cached on their own committed session |
| Sample | One review with every line reworded |
| Period | 2026-10-30 |
| Source | Commit `458864a` |
| Kind | Measured run (a Live observation recorded in a commit) |
| System state | Live, before `458864a` |
| Limits | One review. Fixed at the source: readings are now kept ([A-93](03-claim-index.md#a-93)). |

<a id="m-67"></a>
### M-67 — Requirement division on Live

| Field | |
|---|---|
| Value | 21 `requirement_division` calls: 19 on Claude Haiku 5.5 ($0.0244 in all, median 9.4 s), 2 on gpt-5-mini ($0.0140, median 30.1 s, before the assignment was set). `job_demand.division`: 190 lines read as one ask (`whole`), 145 lines divided (`divided`), 416 asks from divided lines (`part`) |
| Definition / denominator | `model_execution` rows with stage `requirement_division` by model: count, sum of `cost_usd`, median `seconds`. `job_demand` rows by `division` where it is set |
| Sample | All calls and all read lines of one account |
| Period | Since 2026-10-25 (the stage reached Live with `a41a455`, deployed 2026-10-27 19:47 UTC) → 2026-10-31 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live (dated history, period above). The model mix changed on 2026-12-11: calls that fell to gpt-5-mini then fall to Claude Sonnet 5.5 now ([P-40](03-claim-index.md#p-40)) |
| Limits | Single user. The two gpt-5-mini calls are the seed-assignment gap ([D-27](05-discrepancies.md#d-27)). |

<a id="m-68"></a>
### M-68 — Models used on Live by the new stages

| Field | |
|---|---|
| Value | `application_chat` 19 Claude Haiku 5.5 + 1 gpt-5-mini; `application_question` 6 Haiku; `role_understanding` 8 Haiku; `requirement_division` 19 Haiku + 2 gpt-5-mini (M-67); `career_conversation` 71 Haiku; `evidence_chat` (coach turns included) 170 Haiku; `resume_summary_tool` 136 gpt-5-mini; `career_journey` 1 gpt-5-mini; `growth_plan` and `growth_chat`: no Live calls yet |
| Definition / denominator | `model_execution` rows by stage and `model` |
| Sample | All calls of one account |
| Period | 2026-10-25 → 2026-10-31 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live (dated history, period above). The model mix changed on 2026-12-11: calls that fell to gpt-5-mini then fall to Claude Sonnet 5.5 now ([P-40](03-claim-index.md#p-40)) |
| Limits | Single user. Shows the model each stage actually ran on, which the seed alone does not settle ([D-27](05-discrepancies.md#d-27)). The Growth stages' model on Live is unverified until they are called. |

<a id="m-69"></a>
### M-69 — Living-résumé answer cost on Live

| Field | |
|---|---|
| Value | 14 answers through links (not owner previews): mean model-call cost $0.00066, highest $0.0015; with a posting $0.0008–0.0015. Owner previews: 5, highest $0.0018 (with a posting). Mean time 2–8 s per kind of answer. All `career_conversation` calls since 2026-10-25: 71, $0.0434 in all (mean $0.0006), all Claude Haiku |
| Definition / denominator | `shared_conversation_turn` rows joined to their `model_execution` row: count, mean `cost_usd` and mean `seconds`, by preview, basis and whether a posting was sent |
| Sample | 14 visitor answers and 5 owner previews on one account's links |
| Period | 2026-10-30 23:00 UTC, some hours before the rename (`4555460`, authored 2026-10-31 06:29 UTC) → 2026-10-31; stage totals from 2026-10-25 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live (posting answers in a résumé's shape, Claude Haiku) |
| Limits | Visitors are third parties: aggregates only, no text. Small sample. [M-44](#m-44) ($0.0047) was the earlier engine: not a trend. |

<a id="m-70"></a>
### M-70 — Career Chat reads on Live

| Field | |
|---|---|
| Value | 40 chat turns, 1 of which read the account; 336 `chat_reads_route` Jev questions recorded, $0.0071 in all, median 0.2 s each |
| Definition / denominator | `evidence_chat_turn` rows with a `reads` entry ÷ all turns; `model_execution` rows with stage `chat_reads_route` (cache hits write no row) |
| Sample | One account's chat turns |
| Period | Since the Live deploy of `88123b4` (2026-10-28 18:45 UTC) → 2026-10-31 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live |
| Limits | Single user, three days. Routing accuracy is not measured ([A-104](03-claim-index.md#a-104)). |

<a id="m-71"></a>
### M-71 — Application chat on Live

| Field | |
|---|---|
| Value | 20 writer calls (19 Claude Haiku, 1 gpt-5-mini), $0.029 in all, median 9.3 s per call; 6 question readings (Haiku), $0.005 |
| Definition / denominator | `model_execution` rows with stages `application_chat` and `application_question`: count, sum of `cost_usd`, median `seconds` |
| Sample | One account |
| Period | 2026-10-27 (first Live call) → 2026-10-31 |
| Source | Read-only query on the production host, 2026-10-31 |
| Kind | Telemetry |
| System state | Live (dated history, period above). The model mix changed on 2026-12-11: calls that fell to gpt-5-mini then fall to Claude Sonnet 5.5 now ([P-40](03-claim-index.md#p-40)) |
| Limits | Single user. Excludes the Jev readings and embeddings an answer also uses. |

<a id="m-72"></a>
### M-72 — Application chat evaluation

| Field | |
|---|---|
| Value | Five questions on two employers' opportunities, scored by code on ten criteria. Measured spend $0.5036 (nine evaluation runs and calibration) and $0.1311 (second story). In the last run every case drafted from checked evidence or asked one focused question; an answer limited to 600 characters came back at 701, then 441, then 519 characters; a 400–600-word answer went from 151 words to 273 fully supported words. A first turn on a question takes 30–70 s |
| Definition / denominator | Per-criterion pass/fail by a code rubric (`app/apply/rubric.py`); spend is the sum of `cost_usd` of the runs |
| Sample | 5 questions; nine runs plus a second story |
| Period | 2026-10-27 |
| Source | `experiments/application_chat_log.md` (commits `22451ca`, `36d9211`) |
| Kind | Controlled experiment |
| System state | Beta copy of one Live account; the nine evaluation runs on gpt-5-mini (the assignment was not in force), the second story on Claude Haiku |
| Limits | One account's record; a code rubric, not people. The log's own words: "Not yet at the baselines' prose quality". Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-73"></a>
### M-73 — Meaning questions calibration

| Field | |
|---|---|
| Value | Thresholds set against 106 messages; "Let's come back to this" read 0.90 as leaving, a story with "moved on" in it 0.32 |
| Definition / denominator | Jev's probability for each meaning question on each message, against the meaning the message had |
| Sample | 106 messages from one account (its Live messages and varied phrasings) |
| Period | 2026-10-26/27 |
| Source | Commit `0018434`; `tests/journey/test_heard.py` (`BETA` fixed data) |
| Kind | Controlled experiment (calibration) |
| System state | Beta |
| Limits | One account's phrasing. The `heard.py` docstring gives older readings for the same two messages ([D-32](05-discrepancies.md#d-32)). Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-74"></a>
### M-74 — Pasted application questions

| Field | |
|---|---|
| Value | Pasted form questions read 0.41–0.54 as a new question; answers and requests 0.07 or less; a question about a draft 0.21 (Beta). The line moved from 0.45 to 0.35 |
| Definition / denominator | Jev's stored "new question" reading on application-chat messages |
| Sample | Every stored reading of Live application chats (one account) plus one Beta calibration message |
| Period | 2026-10-30 |
| Source | Commit `8d92b75`; `tests/journey/test_heard.py` (`LIVE_QUESTIONS`) |
| Kind | Telemetry recorded in a commit |
| System state | Live (readings), Beta (one calibration) |
| Limits | One account; the margin above the line is thin ([A-76](03-claim-index.md#a-76)). Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-75"></a>
### M-75 — Read-layer calibration

| Field | |
|---|---|
| Value | Routing lines set on 52 asks phrased as people ask them and 11 ordinary messages, each line under its lowest real ask and above what it should not read; note readings set on the 187 gaps of Beta's rejected opportunities |
| Definition / denominator | Jev's probability per read operation's question on each message; per kind question on each reviewer note |
| Sample | 52 + 11 messages; 187 reviewer gaps |
| Period | 2026-10-28 |
| Source | `app/reads/route.py` and `app/reads/analysis.py` comments; commits `eb73d50`, `73416a8`, `c555871` |
| Kind | Controlled experiment (calibration) |
| System state | Beta (one account) |
| Limits | Calibrated once; Jev is stubbed in every test ([A-104](03-claim-index.md#a-104)). Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-76"></a>
### M-76 — Counting gaps for 71 résumés

| Field | |
|---|---|
| Value | 86 s to build every review view for 71 résumés, which is why each job's gap count is kept |
| Definition / denominator | Wall-clock time to build the review views from which the gap counts come |
| Sample | 71 résumés |
| Period | 2026-10-27 |
| Source | Commit `05abced`; `app/journey/standing.py` docstring |
| Kind | Measured run |
| System state | Beta |
| Limits | One account's résumés. Pages can still pay at render on a cache miss ([D-35](05-discrepancies.md#d-35)). Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-77"></a>
### M-77 — An introduction drafted from 35 pieces

| Field | |
|---|---|
| Value | One introduction drafted from 35 pieces of the record, including leftover test text |
| Definition / denominator | Record pieces the coaching call drew on for one draft |
| Sample | One Live coaching conversation |
| Period | 2026-10-25 |
| Source | Commit `291517d` |
| Kind | Measured run (a Live observation recorded in a commit) |
| System state | Live, before claims-only answers |
| Limits | One case; it motivated [A-63](03-claim-index.md#a-63). Dated history (period above); the default model behind these calls changed on 2026-12-11 ([P-40](03-claim-index.md#p-40)). |

<a id="m-78"></a>
### M-78 — Page said 4 gaps, chat said 2

| Field | |
|---|---|
| Value | The opportunity page said 4 gaps while the chat said "2 gaps to go": two of the four were one theme, and a just-saved story still read light |
| Definition / denominator | Gap count on the page vs the chat for one opportunity |
| Sample | One opportunity |
| Period | 2026-10-30 |
| Source | Commit `798fbf9` |
| Kind | Measured run (a Live observation recorded in a commit) |
| System state | Live, before `798fbf9` |
| Limits | One case; it motivated [A-78](03-claim-index.md#a-78). |

<a id="m-79"></a>
### M-79 — Test suite at the described commit

| Field | |
|---|---|
| Value | Full suite on the Live code `00eac95`: 3,926 passed, 142 skipped, 0 failed in 652 s (the runs before, on `821b151`: 3,920 passed; on `79658ad`: 3,919 passed; each 142 skipped, 0 failed). Static count: 3,548 test functions in 230 files at `00eac95` (3,541 at `79658ad`; 3,167 in 209 at `7322289`) |
| Definition / denominator | The suite's own pass/skip/fail result; static count of `def test_` under `tests/`, parametrization not expanded |
| Sample | — |
| Period | 2026-10-31, before the deploy of `00eac95` |
| Source | Session record (run); `tests/` (count) |
| Kind | Session record + count |
| System state | Local suite on the exact Live code |
| Limits | Counts are size, not quality (rule 3). Functions ≠ collected cases. Many tests stand in for the model and Jev; some test summary code no Live path calls ([D-26](05-discrepancies.md#d-26)). Skip reasons not re-audited since [M-30](#m-30). 3,548 is right; the "3,542" that [P-15](03-claim-index.md#p-15) and [D-04](05-discrepancies.md#d-04) gave was the error, corrected in this release ([D-60](05-discrepancies.md#d-60)). The current figures are [M-142](#m-142) and [M-143](#m-143). |

<a id="m-80"></a>
### M-80 — Same-work outcome completion

| Field | |
|---|---|
| Value | Adding a story's outcome from other pieces of the same work gave borderline readings at about +1 s and +60% tokens; not adopted |
| Definition / denominator | Time and tokens of one living-résumé answer with and without the completion step |
| Sample | One Live answer, reproduced exactly |
| Period | 2026-10-31 |
| Source | Commit `b8d8cf2` |
| Kind | Replay |
| System state | One Live answer's inputs, replayed (the commit does not say on which system) |
| Limits | One answer ([A-119](03-claim-index.md#a-119)). |

<a id="m-81"></a>
### M-81 — Growth suggestions on Beta

| Field | |
|---|---|
| Value | One Suggest action plans call for 15 Growth items, $0.0027 (Claude Haiku) |
| Definition / denominator | `model_execution.cost_usd` of the one `growth_plan` call |
| Sample | One call |
| Period | 2026-10-30 |
| Source | Session record |
| Kind | Session record |
| System state | Beta |
| Limits | One call. No Live call yet ([M-68](#m-68)). |

<a id="m-82"></a>
### M-82 — Portfolio documents a visitor asks about

| Field | |
|---|---|
| Value | **Calibration:** for "Can you summerize case study 1?" its document ranked 18th of 55 by content and 2nd by name; Jev read it 0.90, and 0.92 for the follow-up "I want you to summerize it."; every case study read 0.56–0.76 for "the case studies"; no document read above 0.04 for a question about what I built at a past employer; documents outside both short lists read 0.51–0.68 at worst. **Replay:** of four requests for a portfolio document, before the change none was answered from the document (the answers said they couldn't show or summarize it); after it, 4 of 4 were ("the case studies" summarized all six), and the control question drew no portfolio. $0.0011–0.0017 a model answer; $0.022 for the whole validation, Jev and embeddings included |
| Definition / denominator | Ranks by cosine of the message (with the one before it) to each document's name, and to its sections' stored vectors; Jev's probability for `portfolio.ASKS_ABOUT`; an answer counts as from the document when its cited portfolio artifacts are that document's parts |
| Sample | One portfolio (55 public documents); six messages for calibration; a seven-message Live conversation replayed twice |
| Period | 2026-10-31 |
| Source | Commits `d6e7c36`, `00eac95` (`app/portfolio.py` comment); session record of the Beta runs |
| Kind | Calibration and replay |
| System state | Beta, with the owner's portfolio |
| Limits | One portfolio and one conversation. The thresholds are set on these readings, not tested on another portfolio. |

<a id="m-83"></a>
### M-83 — Where British spellings in the evidence came from

| Field | |
|---|---|
| Value | 59 of 175 sources of the earlier build's second import held a British spelling; the first import had none, and nothing saved since had any. On Beta, 0 of 161 of the person's chat messages used one, while 2 of 33 drafted stories did (one saved) |
| Definition / denominator | Sources (and chat messages, drafted stories) holding at least one British spelling from the editor's list |
| Sample | One account's corpus copy; Beta's chat history |
| Period | 2026-10-31 |
| Source | commits `f909ddb`, `b4fda8d`; `app/evidence/respell.py` (docstring) |
| Kind | Measured run |
| System state | A copy of Live's corpus; Beta (chat) |
| Limits | One account |

<a id="m-84"></a>
### M-84 — The US-spelling change on Live

| Field | |
|---|---|
| Value | 63 sources, 293 claims and 28 live stories written again; 0 British spellings left in 93 live stories; 0 model calls |
| Definition / denominator | What the RESPELL change wrote when applied |
| Sample | One account |
| Period | 2026-11-02 |
| Source | session record `british-spelling-respell` |
| Kind | Session record |
| System state | Live |
| Limits | Agent's report at the time; not re-queried |

<a id="m-85"></a>
### M-85 — Pieces that name no project

| Field | |
|---|---|
| Value | 89 of 111 pieces read as naming no project (product names read 0.65–0.98); $0.0023 |
| Definition / denominator | Jev's reading of whether a piece names its project, product, system or initiative (cut 0.5) |
| Sample | One account's record |
| Period | 2026-12-16 |
| Source | session record `piece-project-context` |
| Kind | Session record |
| System state | Beta |
| Limits | One account; the calibration of the 0.5 cut |

<a id="m-86"></a>
### M-86 — First use of assistant submissions

| Field | |
|---|---|
| Value | After the owner reauthorized with Allow reading and submitting, ChatGPT made 113 read calls; its first submission (2 statements) was approved and filed the same day; 16 approved by the next day |
| Definition / denominator | Statements approved from a connected assistant |
| Sample | One account |
| Period | 2026-11-17 → 11-18 |
| Source | session record `agent-evidence-approval` |
| Kind | Session record |
| System state | Live |
| Limits | One person's use; read-only checks at the time, not re-queried |

<a id="m-87"></a>
### M-87 — Time to save an imported résumé

| Field | |
|---|---|
| Value | 12.3 s a piece one at a time (2026-12-10); 203 s for 34 pieces → 17.4 s after the import fixes (concept vectors read once per process, a faster shortlist, every piece written first and indexed together; 0.51 s a piece, the page's estimate since `63fe3d7`) |
| Definition / denominator | Seconds from Approve to every piece saved and indexed |
| Sample | One 34-piece import |
| Period | 2026-12-10 → 2026-12-14 |
| Source | commits `ebeecfb`, `d991849`, `275f256`, `63fe3d7`, `842404f`; session record `import-speed-trace` |
| Kind | Measured run |
| System state | Throwaway copies of Live (the new-user walk and the import trace) |
| Limits | One import |

<a id="m-88"></a>
### M-88 — A new person's wait from Save to first fit, before and after the import fixes

| Field | |
|---|---|
| Value | Save → first fit 245 s → 51 s; the save bar 205 s → 31 s (approval's own clock 17.4 s, indexing 14.2 s); first fit shown 2 s after arriving on the job (was 34 s, its bar showing one step for all 27 s) |
| Definition / denominator | Timed walks of the same 34-piece invented résumé |
| Sample | One run per arm |
| Period | 2026-12-14 |
| Source | session record `import-speed-trace` |
| Kind | Session record |
| System state | Before: a copy of Live's code at `319ea21`; after: a throwaway copy of Live with the fixes (later Live `e057e28`); Claude Sonnet 5.5 default |
| Limits | One run per arm; invented person; not Live telemetry; about 10 s of the save operation outside the approval's clock, about 5 s of it a fresh runner starting; the rest unexplained |

<a id="m-89"></a>
### M-89 — Time spent on the O*NET concept vectors

| Field | |
|---|---|
| Value | Before the fix each saved piece spent 3.1–4.3 s of about 6 s re-reading the 3,046 concept vectors; a concept shortlist took 1.2 s on the host and 0.46 s locally, and about 0.065 s locally after (same concepts, order and scores) |
| Definition / denominator | Per-piece and per-shortlist time |
| Sample | 34 pieces; one measure each |
| Period | 2026-12-14 |
| Source | commits `ebeecfb`, `d991849` |
| Kind | Measured run |
| System state | Before: production host and local; after: local only |
| Limits | No host figure after the fix |

<a id="m-90"></a>
### M-90 — Charges of new-user walks

| Field | |
|---|---|
| Value | The after-measurement (34-piece import plus its first fit): $0.104, 380 calls, none unanswered; the Beta walk of Navi's looking-for questions: rail opened 2 s after Save, four answers by 26 s, $0.102 and 283 calls for the whole walk; the full new-user trace (two walks and a video take: import, first fit, résumé): $0.581, 1,912 calls, all answered |
| Definition / denominator | Measured charges |
| Sample | One run each |
| Period | 2026-12-14 |
| Source | session records `import-speed-trace`, `navi-looking-for`, `overnight-2026-12-14` |
| Kind | Session record |
| System state | Throwaway copies of Live; Beta |
| Limits | Invented person; whole walks, not per-import prices; the questions themselves call nothing |

<a id="m-91"></a>
### M-91 — A gap answer written onto the piece its question asked about

| Field | |
|---|---|
| Value | 3 of 3 in each of 4 probes ($0.049); the Jev alternative failed its own rule twice (about $0.025) |
| Definition / denominator | Replays of a real gap answer and three variants |
| Sample | 4 probes × 3 repetitions |
| Period | 2026-12-14 |
| Source | session record `gap-answer-not-enriched` |
| Kind | Session record |
| System state | Copy of Live |
| Limits | Small sample |

<a id="m-92"></a>
### M-92 — Requirement ranking accuracy

| Field | |
|---|---|
| Value | 86.6% of the employer's Required items in one Claude Haiku reading's top places on 9 tuning postings, 80% on 6 held back (best ensemble 88.5% / 78.3%; two 3-reading averages differed by 8.4%) |
| Definition / denominator | Share of Required items ranked in the top X with the posting's own split hidden |
| Sample | 15 real postings |
| Period | 2026-11-11 |
| Source | commit `ab49a99`; session record `requirement-ranking-accuracy` |
| Kind | Controlled experiment |
| System state | Real postings outside the app |
| Limits | Order inside a group not measured; applies to postings without their own split (the estimate). The commit gives 80% on the held-back postings for one reading; the session record gives 80% for six Haiku readings averaged |

<a id="m-93"></a>
### M-93 — Ranking end to end

| Field | |
|---|---|
| Value | 3 of 3 postings passed the owner's pre-set criteria (every non-years Required item on the page, headings in order, summary points cite Required, two pages), at about $0.085 a résumé including about $0.003 for the reading |
| Definition / denominator | Pass or fail against criteria set before the run |
| Sample | 3 postings |
| Period | 2026-11-11 |
| Source | session records `requirement-ranking-accuracy`, `job-about-summary` |
| Kind | Session record |
| System state | Beta (gpt-5-mini default) |
| Limits | Three postings; criteria checked by the agent that ran them |

<a id="m-94"></a>
### M-94 — The estimate's call against the readers' own calls

| Field | |
|---|---|
| Value | 32 of 43 résumés for each reader; none of 30 stricter rules matched more often |
| Definition / denominator | Résumés on which the estimate's call matched the reader's call |
| Sample | 43 résumés both readers read |
| Period | 2026-12-14 |
| Source | `app/pipeline/assessment.py` (`seats` docstring); session record `resume-review-navi` |
| Kind | Measured run |
| System state | Beta |
| Limits | Model personas, not people; one account |

<a id="m-95"></a>
### M-95 — The import filter's edited question

| Field | |
|---|---|
| Value | 3 catch-all lines scored 0.04–0.17; 5 lines near 0.5 moved; nothing else crossed |
| Definition / denominator | Jev scores, old vs edited question |
| Sample | 400 saved lines |
| Period | 2026-12-16 |
| Source | commit `ed2fe52` |
| Kind | Measured run |
| System state | Beta |
| Limits | — |

<a id="m-96"></a>
### M-96 — Jobs read again when the priority rule changed

| Field | |
|---|---|
| Value | 11 of 193 opportunities |
| Definition / denominator | Jobs whose priority group was recomputed when the basis took in the count of saved turns |
| Sample | 193 opportunities |
| Period | 2026-12-09 |
| Source | session record `navi-view-accepted-gap-resume-status` |
| Kind | Session record |
| System state | Live, one account |
| Limits | — |

<a id="m-97"></a>
### M-97 — Merged lines that held a direct-evidence story

| Field | |
|---|---|
| Value | Old instructions: 29 of 38 merges made, 20 dropping the direct story. With the rule: 5 of 38 made, none dropping it (22 left because nothing from the other story fit, 11 because a direct story would be dropped) |
| Definition / denominator | Grouping-step merges holding a direct-evidence story, each set written twice |
| Sample | 19 merges on six résumés, written twice |
| Period | 2026-12-11 |
| Source | commit `8b1036d` |
| Kind | Controlled experiment |
| System state | Offline, on one account's résumés |
| Limits | Jev margins were thin; in 2 of the 5 kept lines detail was attached in a way neither story states (session record `merge-direct-evidence-rule`) |

<a id="m-98"></a>
### M-98 — Edited bullets linked to the right story

| Field | |
|---|---|
| Value | 23 of 29 by Jev's reading vs 15 of 29 for the link as it stood (9 gains, 1 loss); about $0.003 of Jev readings |
| Definition / denominator | Real person edits, each judged against the story its words describe |
| Sample | 29 edits |
| Period | 2026-12-13 |
| Source | commit `a4709a0` |
| Kind | Measured run |
| System state | Beta |
| Limits | The agent's own pre-set target (27) was not met; the owner's bar was "better than Live" |

<a id="m-99"></a>
### M-99 — Retired stories given to the writer through the alternates fill

| Field | |
|---|---|
| Value | 8 of 24 stories for one job |
| Definition / denominator | Stories in the writer's input that the person had retired |
| Sample | One job |
| Period | found 2026-11-09 |
| Source | commit `195a4be` |
| Kind | Measured run |
| System state | Live data, read when found |
| Limits | One job; the defect is [D-44](05-discrepancies.md#d-44) |

<a id="m-100"></a>
### M-100 — The editor on Claude Sonnet 5.5

| Field | |
|---|---|
| Value | 9 of the first 24 Sonnet editor readings failed as unreadable JSON (0 of 54 on gpt-5-mini, a different system state); fixed by giving its two calls a schema. Listing what it considered first: false flags on 7 known-correct lines 8 of 21 → 0 of 21; certain errors caught 12 of 12 both ways; real errors caught 15 of 18 → 14 of 18; about 0.4 cents and 3 seconds more a reading |
| Definition / denominator | Editor readings on Beta, and paid replays of recorded readings (20.6 cents) |
| Sample | 24 readings; 3 readings each of recorded lines |
| Period | 2026-12-11 → 2026-12-14 |
| Source | commits `02dd89a`, `4409d43`; `app/resume/editor_review.py` (comment) |
| Kind | Measured run |
| System state | Beta |
| Limits | Small samples |

<a id="m-101"></a>
### M-101 — Bullets written and wasted

| Field | |
|---|---|
| Value | Live: 198 résumés, 4,118 bullets written, 438 wasted (10.6%), no related bullets yet. Beta the same day: 203 résumés, 4,293 written, 469 wasted (10.9%): chosen 3,247 / 366 (11.3%), related 34 / 24 (70.6%), spare room 1,012 / 79 (7.8%) |
| Definition / denominator | Wasted = cut for the page or refused by checks, from stored rows |
| Sample | All stored résumés |
| Period | to 2026-12-12 |
| Source | session record `bullets-written-wasted`; `app/resume/bullet_use.py` |
| Kind | Session record |
| System state | Live and Beta |
| Limits | One account (Beta is its clone); the person's own removals not counted; never add the two lines together |

<a id="m-102"></a>
### M-102 — Coverage before and after the coverage rules

| Field | |
|---|---|
| Value | Before: step 1 left out 6 of one long role's 21 winning stories, and the keep step cut two requirements' only bullets. After `cc788d9`: 49 requirements answered vs 44, 24 bullets vs 21, against the Live run on the same job |
| Definition / denominator | Requirements answered and bullets printed |
| Sample | One test run each |
| Period | 2026-11-05 |
| Source | commit `cc788d9`; session record `better-resume-overnight` |
| Kind | Measured run |
| System state | Copy of Live's database with candidate code vs Live |
| Limits | One run; the losses are listed in the record |

<a id="m-103"></a>
### M-103 — Ten-step subheadings on one written résumé

| Field | |
|---|---|
| Value | 7 headings, 4 pairs combined (a fifth refused at 28 words), 2 printed pages; Claude Haiku $0.0066, 327 Jev readings, 45 s |
| Definition / denominator | One run of the ten steps |
| Sample | One run |
| Period | 2026-11-10 |
| Source | commit `5059157` |
| Kind | Measured run |
| System state | Live run with the new code |
| Limits | One run |

<a id="m-104"></a>
### M-104 — Chosen stories cut while fill-ins printed

| Field | |
|---|---|
| Value | 15 chosen stories cut while 53 fill-ins printed, 12 of the 15 by the grouped fit |
| Definition / denominator | Chosen stories lost to fill-ins before `161817a` and `16876e2` |
| Sample | 10 postings |
| Period | 2026-12-11 |
| Source | commits `161817a`, `16876e2` |
| Kind | Measured run |
| System state | Live's code before the fix |
| Limits | No after-figure published |

<a id="m-105"></a>
### M-105 — The first-person check over stored lines

| Field | |
|---|---|
| Value | Found every real first-person line (10 bullets, 9 professional summaries, 2 role summaries) and none of 13 lines it would otherwise flag wrongly |
| Definition / denominator | Lines flagged by the code check |
| Sample | 4,976 written lines |
| Period | 2026-12-13 |
| Source | commit `5d56438` |
| Kind | Replay |
| System state | Beta records |
| Limits | Calibrated and measured on the same lines |

<a id="m-106"></a>
### M-106 — Summary voice changes

| Field | |
|---|---|
| Value | Briefs referring to the candidate: 2 of 3 → 0 of 15; role summaries in the first person: 5 of 18 → 0 of 15; grammar slips 0 → 0; sentence length 16.4 → 16.9 words |
| Definition / denominator | Recorded requests written again with the new lines |
| Sample | Recorded requests of 3 jobs, one long role |
| Period | 2026-12-14 |
| Source | commits `4a8e126`, `c4660d1` |
| Kind | Controlled experiment |
| System state | Recorded Beta requests, Claude Sonnet 5.5 |
| Limits | One role; 15 words asked, both over |

<a id="m-107"></a>
### M-107 — Professional summaries opening in lowercase

| Field | |
|---|---|
| Value | 7 of the last 17 opened with a lowercase fragment; the editor's correction was refused for 3 |
| Definition / denominator | Summary openers |
| Sample | 17 summaries |
| Period | to 2026-10-31 |
| Source | commit `c53c62a` |
| Kind | Telemetry (from the commit) |
| System state | Live `00eac95` era, gpt-5-mini |
| Limits | Before the pattern; no after-count published |

<a id="m-108"></a>
### M-108 — Summary length with earlier work

| Field | |
|---|---|
| Value | An earlier-work phrase of 34 words took one summary to 76 words against 70, the only one of Beta's last 77 over; fixed by `0c126a5` |
| Definition / denominator | Summary words |
| Sample | 1 run vs 77 summaries |
| Period | 2026-12-15 |
| Source | commit `0c126a5` |
| Kind | Measured run |
| System state | Beta |
| Limits | No after-run published |

<a id="m-109"></a>
### M-109 — Page count after moving the fit behind the editor

| Field | |
|---|---|
| Value | 3 of 3 résumés printed 2 pages (fit cut 5, 5 and 3); on Live's code one job printed 2 pages where the earlier order printed 3, with 1 real correction and 10 checks passing |
| Definition / denominator | Printed pages |
| Sample | 3 + 1 runs |
| Period | 2026-12-14 |
| Source | session records `faster-runs-beta`, `quality-fixes-live` |
| Kind | Session record |
| System state | Throwaway copies (Beta code) and Live's code |
| Limits | Small sample |

<a id="m-110"></a>
### M-110 — The parked writer candidate

| Field | |
|---|---|
| Value | The candidate (Claude Haiku 5.5, medium effort, requirements in view) improved five bullets in all three runs but regressed against Live in two of three; nothing shipped and Live kept its writer |
| Definition / denominator | Candidate bullets compared with Live's on one role's saved stories, by the owner's better-than-Live rule |
| Sample | 3 runs on one role |
| Period | 2026-11-10 |
| Source | session record `writer-work-parked` |
| Kind | Session record |
| System state | Copy of Live; the writer at the time (gpt-5-mini) |
| Limits | One role; the candidate let the writer see requirements, which the shipped flow forbids. Earlier experiment numbers are in a private record and are not published |

<a id="m-111"></a>
### M-111 — Size and basis of the readers' needs and checklists

| Field | |
|---|---|
| Value | Before `6af8fc8`, 98 of 199 readers' needs read "not on your record" for requirements Job Fit reads as partly shown (44 reviews with a no). A reader's decision turned on 1–5 requirements per no-verdict, against up to 19 on the older "Fix before you submit" list (68 no-verdicts, 2 named none). Each reader's checklist held 3–9 must-haves (mostly 5; 6 for both readers together), with about 20 optional requirements, 19 of them on the résumé (136 reviews both readers decided) |
| Definition / denominator | Counts from stored readings |
| Sample | 44, 68 and 136 reviews |
| Period | 2026-12-14 |
| Source | commit `6af8fc8`; `app/resume/review_work.py` (docstrings) |
| Kind | Measured run |
| System state | Beta |
| Limits | One account; readers are model personas, not people |

<a id="m-112"></a>
### M-112 — Must-have lists that changed between readings

| Field | |
|---|---|
| Value | 51 of 52 back-to-back readings of one job named a different must-have list (for example the recruiter swapped 2 of 6, the hiring manager 3 of 6) |
| Definition / denominator | Readings whose must-have list differed from the one before |
| Sample | 52 readings, one job |
| Period | 2026-12-15 |
| Source | `app/resume/coverage_review.py` (`first_must_haves` docstring) |
| Kind | Measured run |
| System state | Live, one account |
| Limits | One job; the basis for freezing the first reading |

<a id="m-113"></a>
### M-113 — Time and cost moved out of the build by readers on press

| Field | |
|---|---|
| Value | Readers and What's Next took 83–155 s of each 164–304 s run (6 runs), and about $0.031–0.033 and 50–110 s of each build (12 runs) |
| Definition / denominator | Phase seconds and ledger cost before the change |
| Sample | 6 runs; 12 runs |
| Period | 2026-10-31 → 11-02 |
| Source | session record `readers-on-press` |
| Kind | Session record |
| System state | Live before `173274d` (gpt-5-mini) |
| Limits | Not re-measured after; a saving only when the person does not press |

<a id="m-114"></a>
### M-114 — Cost and time of related evidence

| Field | |
|---|---|
| Value | 372–558 more Jev calls (1–1.5 cents) a run; selection about 1 s → 15–21 s; run 152–170 s vs 119–131 s; on one job 12 related bullets were written and all cut by the page fit |
| Definition / denominator | First press after the change |
| Sample | 3 Beta runs and 1 run of Live's code on a scratch copy |
| Period | 2026-12-12 |
| Source | session record `related-evidence`; commit `7d70eb2` |
| Kind | Session record |
| System state | Beta, and Live's code on a scratch copy |
| Limits | First press only (answers are kept after) |

<a id="m-115"></a>
### M-115 — First Live résumé on Claude Sonnet 5.5

| Field | |
|---|---|
| Value | 149 s and $0.331 in all ($0.298 Sonnet over 12 calls, $0.0066 Haiku subheadings, the rest Jev), 0 failed calls; the five parallel summary calls were $0.18 of it |
| Definition / denominator | `model_execution` rows of one résumé run |
| Sample | One run |
| Period | 2026-12-11 |
| Source | session record `default-model-claude-sonnet` |
| Kind | Session record |
| System state | Live, Sonnet default |
| Limits | One run; not a trend. The record's gpt-5-mini average (sample not stated) is a different system state and is not set beside it |

<a id="m-116"></a>
### M-116 — Live's last 30 days on gpt-5-mini

| Field | |
|---|---|
| Value | 61 résumés, $3.60 on gpt-5-mini, 3.7M input and 1.3M output tokens |
| Definition / denominator | gpt-5-mini calls in the ledger |
| Sample | 30 days |
| Period | to 2026-12-11 |
| Source | session record `default-model-claude-sonnet` |
| Kind | Session record |
| System state | Live, gpt-5-mini default |
| Limits | gpt-5-mini calls only; mostly one account |

<a id="m-117"></a>
### M-117 — One résumé after the quality fixes

| Field | |
|---|---|
| Value | $0.290, two printed pages, all 10 written checks passing |
| Definition / denominator | One run |
| Sample | One run |
| Period | 2026-12-14 |
| Source | session record `quality-fixes-live` |
| Kind | Session record |
| System state | Throwaway copy of Beta's data on Live code `b2b1a5e` |
| Limits | One run |

<a id="m-118"></a>
### M-118 — Routing reading for the application-form line

| Field | |
|---|---|
| Value | Job-chat messages that ask nothing about a form read 0.67–0.70; 10 asks about a form's questions or answers read 0.79–0.96 |
| Definition / denominator | Jev's routing reading |
| Sample | 10 asks plus the ordinary messages read |
| Period | 2026-12-16 |
| Source | commit `1988317`; `app/reads/route.py` (comment) |
| Kind | Measured run |
| System state | Live messages, one account |
| Limits | Small sample |

<a id="m-119"></a>
### M-119 — Cost of single Navi uses

| Field | |
|---|---|
| Value | A 5-turn test of Navi's view on the odds: $0.0233. Assessing a 10-requirement posting against 9 pieces (Jev plus one job-summary call): about $0.006. One Navi review turn: about $0.003–0.004 plus about 14 Jev calls. Search my record for this: about $0.0003 a press |
| Definition / denominator | Measured charges of single runs |
| Sample | Single runs |
| Period | 2026-12-09 → 2026-12-15 |
| Source | session records `navi-view-accepted-gap-resume-status` ($0.0233), `opportunities-workspace` ($0.006; the review turn), `checklist-risk-and-ask-first` ($0.0003) |
| Kind | Session record |
| System state | Beta |
| Limits | Single runs; not a distribution |

<a id="m-120"></a>
### M-120 — Quick read against the full read

| Field | |
|---|---|
| Value | The same strong-or-not answer on 94.5% of requirements (23 lost, 23 gained) with about a tenth of the Jev questions; reading every nominated story: 94.8%; six: 93%; three: 88% |
| Definition / denominator | Quick read replayed from Jev's stored answers of full assessments |
| Sample | 16 assessments, 830 requirements |
| Period | 2026-12-10 |
| Source | commit `f5b01b6`; `app/pipeline/stories.py` (comment) |
| Kind | Replay |
| System state | Beta data, full-way assessments |
| Limits | One account's record; stored answers, not fresh calls |

<a id="m-121"></a>
### M-121 — Fit labels from the quick read

| Field | |
|---|---|
| Value | The fit label unchanged on 14 of 16 roles (2 Strong → Partial, none the other way); weighted fit 2.9 points apart on average; 784 of 830 requirement answers the same |
| Definition / denominator | Quick vs full on the same roles, from stored answers |
| Sample | 16 roles |
| Period | 2026-12-10 |
| Source | session record `discover-site-search-shortlist` |
| Kind | Session record |
| System state | Beta |
| Limits | Free check from stored answers; one account |

<a id="m-122"></a>
### M-122 — Cost of the quick read

| Field | |
|---|---|
| Value | $0.0176 a role on average ($0.0107–$0.0247), 251 story questions a role vs 3,214 in full; a full assessment about $0.06–$0.14; run total $0.41 |
| Definition / denominator | Measured charges of one shortlisting run |
| Sample | 21 quick reads, one run |
| Period | 2026-12-10 |
| Source | session record `discover-site-search-shortlist` |
| Kind | Session record |
| System state | Beta |
| Limits | One run |

<a id="m-123"></a>
### M-123 — First real site search

| Field | |
|---|---|
| Value | 30 results (25 open, 5 closed); two full assessments at $0.059 (26 requirements) and $0.141 (68); the search took 223 s for three pages |
| Definition / denominator | One search and its shortlist |
| Sample | One run |
| Period | 2026-12-10 |
| Source | commit `9eacdd8` |
| Kind | Measured run |
| System state | Beta |
| Limits | One run; led to the per-requirement cost estimate |

<a id="m-124"></a>
### M-124 — Discover use before the one-page redesign

| Field | |
|---|---|
| Value | Compare opened 0 times; suggestions from feedback used 0 times; apply kits started from Discover 0 (all 28 kits for Discover jobs started from the job page) |
| Definition / denominator | The owner's own requests |
| Sample | One account |
| Period | 2026-10-20 → 12-14 |
| Source | session record `discover-one-search-mockup` |
| Kind | Session record |
| System state | Live |
| Limits | One person; informed removing Compare and the kit buttons |

<a id="m-125"></a>
### M-125 — Openings with no employer name

| Field | |
|---|---|
| Value | 135 |
| Definition / denominator | Openings whose board API gave no employer, before the fix |
| Sample | One account's openings |
| Period | 2026-12-21 |
| Source | commit `94bd7bd` |
| Kind | Measured run (read-only count) |
| System state | Live |
| Limits | Count before the fix; existing jobs change only when read again |

<a id="m-126"></a>
### M-126 — Job Fit Performance coverage

| Field | |
|---|---|
| Value | 79 applications, 24 listed (20 rejected, 4 interviewing), 4 with a fit; an earlier check: 78 applications, 31 with a fit (all retrospective), 6 reached interviewing |
| Definition / denominator | Rolled-back checks of the page's data |
| Sample | One account |
| Period | 2026-11-13 |
| Source | session record `job-fit-performance` |
| Kind | Session record |
| System state | Live |
| Limits | Too few fits for any band comparison (the page's own 5+ rule) |

<a id="m-127"></a>
### M-127 — Cost of the example walkthrough

| Field | |
|---|---|
| Value | $0.0387 for the paid run; recording one piece about $0.0013 (nine $0.012) |
| Definition / denominator | Measured charges |
| Sample | One walkthrough |
| Period | 2026-12-08 |
| Source | `app/journey/example_walkthrough.py` (docstring; per piece); session record `opportunities-workspace` ($0.0387) |
| Kind | Measured run (per piece); session record (paid run) |
| System state | Beta |
| Limits | One run |

<a id="m-128"></a>
### M-128 — Time to open the row menu

| Field | |
|---|---|
| Value | About 450 ms on an assessed job |
| Definition / denominator | Timed on Beta |
| Sample | A few openings |
| Period | 2026-12-09 |
| Source | session record `opportunities-workspace` |
| Kind | Session record |
| System state | Beta |
| Limits | A few samples |

<a id="m-129"></a>
### M-129 — Time to write a reminder's prep

| Field | |
|---|---|
| Value | 12–14 s for a 24-hour email (budget 45 s) |
| Definition / denominator | One rolled-back check |
| Sample | One reminder |
| Period | 2026-11-13 |
| Source | session record `interview-reminders` |
| Kind | Session record |
| System state | Live |
| Limits | One sample |

<a id="m-130"></a>
### M-130 — Introductions before and after `7db5086`

| Field | |
|---|---|
| Value | Unsupported lines 16 → 3; ready 8 → 17 of 24; untold reasons said as a feeling or mission 11 of 12 → 0 of 17; unsourced figures, revoked words and overstated ownership 0 → 0; current role said 0 → 22 of 22; lines of four or more items 17 → 15; writer cost $0.00246 → $0.00239 a call |
| Definition / denominator | Same inputs, two runs each, before and after |
| Sample | 12 cases × 2 runs ($0.152) |
| Period | 2026-11-02 |
| Source | commit `7db5086`; session record `intro-evidence-selection` |
| Kind | Controlled experiment |
| System state | Beta |
| Limits | Small; 3 of 12 cases real, one account; lists not solved |

<a id="m-131"></a>
### M-131 — Calibration of the coach's and application chat's Jev readings

| Field | |
|---|---|
| Value | Concrete sentences 0.66–0.97 vs labels 0.07–0.44; interest-to-explore reasons 0.83–0.85 vs feeling or mission lines 0.11–0.50. Pieces holding a named work 0.74–0.99, other nearby pieces ≤ 0.65, no-work messages ≤ 0.20 (14 messages); "names" 0.45+ vs ≤ 0.15 (24); "missed" 0.82–0.96 vs real disputes ≤ 0.18 (14). Work told ≥ 0.59 vs feedback, approval or moving on ≤ 0.42 (52 messages, 78 sentences; 117 + 143 readings, $0.0042). The introduction lead's best piece ranked 19th of 60, beyond the 8 read, so the lead reads 24. "Another example": requests 0.69–0.98, other messages 0.03–0.33 (34 messages; paid check $0.0513, every request left the earlier work) |
| Definition / denominator | Jev readings behind the thresholds |
| Sample | Small message sets |
| Period | 2026-11-02 → 2026-12-13 |
| Source | commits `7db5086`, `b11ad64`, `4176e43`, `bb384d4`, `2c6770f`, `664d63a`, `b2eec32`; `app/journey/heard.py`, `app/journey/answer.py` (comments); session record `application-chat` (the paid check) |
| Kind | Replay |
| System state | Beta, or a copy of Live |
| Limits | One account's messages; calibrated and checked on the same sets |

<a id="m-132"></a>
### M-132 — Paid replays of coach and application-chat fixes

| Field | |
|---|---|
| Value | Coach-tool replays about $0.045–$0.054 each, one replayed turn 86 s (over the coach's own 75 s mark); the application-chat record-card fix proven on 5 Beta replays, $0.115 |
| Definition / denominator | Measured charges of replays of real sessions |
| Sample | 7 and 5 replays |
| Period | 2026-11-12 → 11-15 |
| Source | session records `coach-evidence-tools`, `application-chat` |
| Kind | Session record |
| System state | Copy of Live; Beta |
| Limits | Small samples |

<a id="m-133"></a>
### M-133 — The provider retirement on Live

| Field | |
|---|---|
| Value | Résumé runs failed on Live from 17:28 UTC (the first "deprecated" answer) to the schema fix's deploy at 17:56 UTC on 2026-12-11; the default was switched at 17:44, and the first Claude Sonnet 5.5 run failed at its first calls, at $0, on the schema |
| Definition / denominator | Timestamps of failed runs |
| Sample | One incident |
| Period | 2026-12-11 |
| Source | session record `default-model-claude-sonnet` |
| Kind | Session record |
| System state | Live |
| Limits | OpenAI's notice was six months earlier, on its deprecation page only |

<a id="m-134"></a>
### M-134 — Structured-output schemas accepted by Claude Sonnet 5.5

| Field | |
|---|---|
| Value | 25 of 25 résumé and shared schemas accepted; 5 needed rewording |
| Definition / denominator | Acceptance on the token-counting endpoint, which costs nothing |
| Sample | 25 schemas |
| Period | 2026-12-11 |
| Source | commit `1b859ae` |
| Kind | Measured run (free check) |
| System state | Code at the fix |
| Limits | Acceptance only, not the quality of the answers |

<a id="m-135"></a>
### M-135 — Runner throughput by work at once

| Field | |
|---|---|
| Value | 2 at once: about 1,110 model and Jev calls a minute; 3: 1,000–1,300; 16: 150–650, with the runner at 100% of one CPU (rolled back after 6 minutes). Each assessment took 128–588 s and about $0.08 (about 2,200 Jev readings), over 27 assessments |
| Definition / denominator | Calls a minute from the ledger while the owner's queued assessments ran |
| Sample | 27 assessments, one account |
| Period | 2026-12-09 |
| Source | commits `03d0a5d`, `cf7f4e1`; session record `unlimited-jobs-account` |
| Kind | Measured run |
| System state | Live |
| Limits | One account's assessments; the basis of the two-at-a-time decision |

<a id="m-136"></a>
### M-136 — Runner stall

| Field | |
|---|---|
| Value | No work claimed for about 12 hours (2026-12-08 06:26 → 18:42 UTC) on Live and Beta while the service reported itself running; slots were lost one per failed claim |
| Definition / denominator | Time with queued work and no claim |
| Sample | One incident |
| Period | 2026-12-02 → 2026-12-08 |
| Source | commit `ec27aee`; session record `background-runner-process` |
| Kind | Session record |
| System state | Live and Beta |
| Limits | Restarted by hand with the owner's OK; fixed at the source the same day |

<a id="m-137"></a>
### M-137 — Backup clean-up

| Field | |
|---|---|
| Value | 636 old backups removed (47 GB); disk use 88% → 30%; every kept dump passed `pg_restore --list`. 22 Live pre-deploy backups are named in the session records for 2026-12-14 → 12-18 |
| Definition / denominator | Backups removed by the retention rule; dumps named in records |
| Sample | Host |
| Period | 2026-12-12; 2026-12-14 → 12-18 |
| Source | session records (backup-retention note, 2026-12-12), `beta-live-unified` |
| Kind | Session record |
| System state | Host |
| Limits | The retention script is outside the repository; records may be incomplete |

<a id="m-138"></a>
### M-138 — Registry, seeds and exemptions

| Field | |
|---|---|
| Value | 72 capabilities (rules 23, language model 21, Jev 20, embeddings 4, outside service 4) in 10 flows (67 in 9 at `00eac95`); 54 governed document seeds (49); 37 declared ungoverned stages (33); the model-assignment seed names 26 tasks (17 on Claude Haiku 5.5, 9 recommendation only); 39 background-work kinds (32) |
| Definition / denominator | Static counts |
| Sample | Code |
| Period | at `e900315` |
| Source | `app/capabilities.py`; `app/documents/seeds/`; `app/governance/execution.py`; `app/operations.py` |
| Kind | Measured run (static count) |
| System state | Code at `e900315` |
| Limits | Seeds are not the documents in force on Live ([D-27](05-discrepancies.md#d-27)) |

<a id="m-139"></a>
### M-139 — Jev credits used up

| Field | |
|---|---|
| Value | Every Jev call was refused for about 11 hours until the owner added credits; a Beta run completed with 604 refused readings |
| Definition / denominator | Refused Jev readings |
| Sample | One incident |
| Period | 2026-12-12 → 12-13 |
| Source | session record `jev-credits-refusals` |
| Kind | Session record |
| System state | Live and Beta (one shared credential) |
| Limits | Basis of [D-54](05-discrepancies.md#d-54) |

<a id="m-140"></a>
### M-140 — Commits since the last release and since extraction

| Field | |
|---|---|
| Value | `00eac95..e900315`: 208 non-merge commits, all 208 with a Claude co-author trailer (149 Claude Opus 5.5, 59 Claude Fable 5.2), 1 merge; about 94 messages cite a decision or request of the owner (84 say "product owner"); busiest days 2026-12-14 (50), 11-13 (15), 12-09 (15); `git diff --shortstat`: 316 files, +45,064 / −2,904 lines. Since extraction (`0a83529`, 2026-10-03 → `e900315`): 1,064 non-merge commits, 1,017 with a Claude trailer, 130 merges |
| Definition / denominator | `git log --no-merges` over the ranges; trailer count by `Co-Authored-By: Claude`; owner citations by a rough text search |
| Sample | Commits reachable from `e900315` |
| Period | 2026-10-03 → 2026-12-21 |
| Source | Git |
| Kind | Measured run (repository count) |
| System state | Repository at `e900315` |
| Limits | Counts are size, not quality; trailers record co-authorship, not the split of work; the owner-citation count is rough. Live's history only: commits on Beta-only and unreleased branches are excluded, and from 10-28 to 12-14 Live was rebuilt by cherry-pick |

<a id="m-141"></a>
### M-141 — Commits per ISO week since the last release

| Field | |
|---|---|
| Value | W44 17 · W45 10 · W46 38 · W47 13 · W48 0 · W49 0 · W50 55 · W51 72 · W52 3 |
| Definition / denominator | Non-merge commits by author date, `00eac95..e900315` |
| Sample | 208 commits |
| Period | 2026-10-26 → 2026-12-21 |
| Source | Git |
| Kind | Measured run (repository count) |
| System state | Repository at `e900315` |
| Limits | No commit on any branch from 2026-11-19 to 12-07 |

<a id="m-142"></a>
### M-142 — Test functions

| Field | |
|---|---|
| Value | 4,244 test functions in 272 files at `e900315` (4,235 at `3bb67d8`; 3,548 in 230 at `00eac95`) |
| Definition / denominator | Static `def test_` count under `tests/` |
| Sample | Whole test tree |
| Period | at `e900315` |
| Source | `tests/` |
| Kind | Measured run (static count) |
| System state | Code at `e900315` |
| Limits | Functions are not collected cases (parametrization not expanded); many tests stand in for Jev and embeddings |

<a id="m-143"></a>
### M-143 — Last recorded full-suite runs on Live code

| Field | |
|---|---|
| Value | 4,704 passed and 5 failed on `af84408` (2026-12-18, the parent of `3bb67d8`, Live before `e900315`); earlier 4,476 and 4,545 (12-14), 4,604 and 4,672 (12-15), each with the same 5 failures; 4,260 passed and 3 failed on `ec27aee` (12-08). Before the `e900315` deploy: only the 5 known failures, pass count not recorded |
| Definition / denominator | The suite's own result |
| Sample | Full local runs |
| Period | 2026-12-08 → 2026-12-21 |
| Source | session records `beta-live-unified`, `quality-fixes-live`, `background-runner-process`, `discover-employer-names` |
| Kind | Session record |
| System state | Full suite on the Live code (local run) |
| Limits | Skips not recorded; the five failures' cause not recorded; one full run takes about 11 minutes |

<a id="m-144"></a>
### M-144 — Test functions in sharing, the connector and onboarding

| Field | |
|---|---|
| Value | `tests/sharing` 62 → 65; `tests/mcp_beta` 16 → 80 (64 for the submission flow); `test_resume_import.py` 21 → 33; `tests/web/test_first_five.py` 43 → 46; new: `test_looking_for.py` 12, `test_concept_vectors.py` 4, `test_posting_read_early.py` 4, `test_consent_choice.py` 6 |
| Definition / denominator | `def test_` count per file |
| Sample | Files listed |
| Period | `00eac95` vs `3bb67d8` |
| Source | `tests/` (static count) |
| Kind | Measured run (static count) |
| System state | Code at `00eac95` and `3bb67d8`; the files are unchanged at `e900315` |
| Limits | Functions, not parametrized cases |
