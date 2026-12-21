# Product 04 — Model routing, cost and latency

*Product 5.0 · describes Live `e900315` (2026-12-21) · every figure is in the [metric ledger](../evidence/04-metric-ledger.md)*

## How a call gets its model

Every model call goes through one governed boundary ([P-01](../evidence/03-claim-index.md#p-01)):
1. **The stage must be governed.** It needs a promoted policy-document version, or a declared
   exemption with a written reason. There are 37 exemptions ([M-138](../evidence/04-metric-ledger.md#m-138)): Jev questions,
   embeddings, and outside searches and scraping. Added since Product 4.1: three Jev questions
   (whether a piece names its project, the record search on a save card, and the résumé's bullet
   choice) and one outside search, the job-board site search through Apify.
2. **The model is chosen in a fixed order:** the caller's explicit model (tests and experiments) →
   the task's entry in the governed `model_assignments` document → the policy's own model → the
   application default. The default is a host setting (`CE_MODEL_DEFAULT`): Claude Sonnet 5.5 on
   Live and Beta since 2026-12-11 ([P-02](../evidence/03-claim-index.md#p-02), [P-40](../evidence/03-claim-index.md#p-40)). When the setting is missing, the
   code's built-in default is still gpt-5-mini, which OpenAI retired that day ([D-49](../evidence/05-discrepancies.md#d-49)).
3. **Unpriced models are refused** before anything is sent. There is no automatic failover to
   another model. The summary path repeats the *same* call, up to three tries, when the provider
   fails on its side; that is a retry, not a failover ([A-89](../evidence/03-claim-index.md#a-89)). Nor is there failover to another provider: a
   Claude refusal or a provider outage fails the run. I asked for a failover model for every task on
   2026-12-11 and put it on hold the same day ([DEC-113](07-decision-log.md#dec-113), [D-53](../evidence/05-discrepancies.md#d-53)).
4. **Claude is sent a schema it accepts.** Claude's structured output refuses some schema limits
   (item counts, uniqueness, number bounds). Those limits are moved into the schema's description in
   words; everything else is sent as written. Code then checks the answer against the stage's full
   schema, and an answer that breaks a limit is refused whole, never trimmed or padded
   ([P-42](../evidence/03-claim-index.md#p-42)). Before the fix went in, 25 of 25 schemas were checked on the provider's free
   token-counting endpoint, and 5 needed rewording ([M-134](../evidence/04-metric-ledger.md#m-134)).
5. **Every call writes a row** recording stage, policy version, model, tokens (cached and reasoning
   separately), cost, seconds, outcome and context hash. Failures are written on their own
   transaction, so they survive the caller's rollback. Prompts are not stored, only their hash and
   sizes. Since 2026-12-13 an answer that was billed but could not be used (refused, empty, cut off,
   unreadable, or outside the stage's shape) is recorded with what it cost; before, it was recorded
   at $0 ([P-03](../evidence/03-claim-index.md#p-03)).

Changing a task's model on **Admin › Models** writes a new version of the assignments document,
recording who changed it and why. The recommended model is starred with the evidence for it. Two
limits: the default model is not on that page's history, because it is a host setting, so changing
it records no who or why ([D-52](../evidence/05-discrepancies.md#d-52)); and the page still offers the retired gpt-5 and gpt-5-mini
as choices and stars gpt-5-mini for 9 tasks ([D-49](../evidence/05-discrepancies.md#d-49)).

**A seed assignment does not reach an existing database.** The assignments document is created from
the seed file only where none exists; after that Admin › Models owns it. The seed names 26 tasks: 17
on Claude Haiku 5.5 and 9 with only a recommendation ([M-138](../evidence/04-metric-ledger.md#m-138)). The two Haiku tasks added
since Product 4.1, the job summary and the résumé subheadings, were set by hand on each server. The
coach's work parse, the reminders' preparation and Optimize my search have no entry at all and run on
the default ([D-27](../evidence/05-discrepancies.md#d-27)).

## The switch from gpt-5-mini to Claude Sonnet 5.5 (2026-12-11)

Until 2026-12-11 the default model was gpt-5-mini, so every task without an assignment ran on it:
the whole résumé flow, its readers and editor, concept indexing and the older relationship review.
In October a budget-capped trial had kept gpt-5-mini for résumé work: Claude Haiku cost about half as
much, but the reviewers counted fewer relevant accomplishments on 4 of 6 postings, and Claude Sonnet
cost about three times as much ([M-20](../evidence/04-metric-ledger.md#m-20), [DEC-25](07-decision-log.md#dec-25)).

On 2026-12-11 OpenAI retired gpt-5-mini and gpt-5. Its notice had been on its deprecation page six
months earlier. Résumé runs on Live failed from the first "deprecated" answer until the code fix was
deployed, 28 minutes later ([M-133](../evidence/04-metric-ledger.md#m-133)). I chose Claude Sonnet 5.5 for Live at once: "lets get
live on anthropic model without doing full tests too since this is just a model change and not code
change." ([DEC-112](07-decision-log.md#dec-112)). The default was changed on both servers as a host setting. The first
Sonnet run then failed at its first calls, at $0, because Claude refused some of the stages' schemas;
the fix described above went to Live with targeted tests only ([P-42](../evidence/03-claim-index.md#p-42)).

What followed on Beta in the next days, each fixed in the stage that produced it:
- **The editor's answers.** 9 of the first 24 Sonnet editor readings could not be read as JSON (0 of
  54 had failed on gpt-5-mini, a different system state). Its two calls were given a schema
  ([M-100](../evidence/04-metric-ledger.md#m-100), [P-42](../evidence/03-claim-index.md#p-42)).
- **Paid answers recorded at $0.** Sonnet's unusable editor answers showed that a billed answer the
  app could not use was recorded as free. It now keeps its bill ([P-03](../evidence/03-claim-index.md#p-03)).
- **A cached prompt read run together.** The cache mark dropped the blank line between a prompt's
  parts, and Claude read two parts as one. The blank line is now kept ([P-04](../evidence/03-claim-index.md#p-04)).

What the switch did not go through ([D-52](../evidence/05-discrepancies.md#d-52)): no new version of the assignments document,
no model check, no Beta check and no full suite. That was my choice under a provider retirement. Two
consequences are still open. The recruiter and hiring-manager readers now run on a different model
from the one the assessment's thresholds were calibrated against, and no re-calibration is recorded
([D-51](../evidence/05-discrepancies.md#d-51)). The code's built-in default, the example settings file and the starred recommendations still name
gpt-5-mini, and the dormant evaluator still names gpt-5 ([D-49](../evidence/05-discrepancies.md#d-49), [D-50](../evidence/05-discrepancies.md#d-50)).

## Which model does what, and why

| Work | Model | Evidence for the choice |
|---|---|---|
| Résumé selector, writer, summaries (planner, plain words, brief, writers), recruiter and hiring-manager readers, editor, competencies, next actions; the career journey | Claude Sonnet 5.5, the default (host setting) since 2026-12-11 ([P-40](../evidence/03-claim-index.md#p-40)) | No assignment names these stages. They ran on gpt-5-mini, chosen in the October trial ([M-20](../evidence/04-metric-ledger.md#m-20)), until OpenAI retired it. Sonnet was chosen on the day without a new trial ([DEC-112](07-decision-log.md#dec-112)). One measured Live résumé on Sonnet: [M-115](../evidence/04-metric-ledger.md#m-115) |
| Evidence chat, interview stages, research brief, expectation checks, claim extraction | Claude Haiku 5.5 | Replay of real calls against gpt-5-mini. Chat 8 s vs 13 s at about half the cost; evidence answers 4 s vs 7 s at about a quarter; claim extraction about a tenth of the cost with every claim kept ([M-19](../evidence/04-metric-ledger.md#m-19)) |
| Role reading, application question and chat, requirement division, Growth plan and Navi on Growth; interview coach turns and the living résumé (both use the evidence chat's assignment) | Claude Haiku 5.5 | Assigned in the seed as short reading tasks like those above, or by my instruction for Growth ("Use haiku for it", `1ea9a97`). Only the application chat's choice cites a measurement, an evaluation on one account ([M-72](../evidence/04-metric-ledger.md#m-72)). Which model each ran on Live to 2026-10-31: [M-68](../evidence/04-metric-ledger.md#m-68) |
| The job summary read at assessment; the résumé subheadings (added 2026-11) | Claude Haiku 5.5 | My choice: "lets do the 1 haiku run and thats it" and "I want the model to be haiku" ([P-41](../evidence/03-claim-index.md#p-41), [DEC-91](07-decision-log.md#dec-91), [DEC-87](07-decision-log.md#dec-87)). Set by hand on each server ([D-27](../evidence/05-discrepancies.md#d-27)) |
| Concept indexing | Claude Sonnet 5.5, the default | In October Haiku tagged 2 of the 21 concepts gpt-5-mini tagged: far too strict ([M-19](../evidence/04-metric-ledger.md#m-19)). Not measured on Sonnet |
| Relationship review / demand reading (older flow) | Claude Sonnet 5.5, the default | In October Haiku was stricter than gpt-5-mini (55% / 62% agreement); switching would change match counts everywhere ([M-19](../evidence/04-metric-ledger.md#m-19)). Not measured on Sonnet |
| The coach's work parse, the reminders' preparation, Optimize my search (new stages, no assignment) | Claude Sonnet 5.5, the default | No measurement; they take the default because no entry names them ([D-27](../evidence/05-discrepancies.md#d-27)) |
| Ranking, selection, state | Jev | Cheaper and more stable than a model judge. Kept more directly relevant evidence than cosine on 309 logged readings ([M-23](../evidence/04-metric-ledger.md#m-23)). Since Product 4.1 Jev also reads whether a piece names its project, searches the record from a save card, links an edited bullet to its story and reads Discover's quick shortlist ([K-35](../evidence/03-claim-index.md#k-35), [K-42](../evidence/03-claim-index.md#k-42), [K-45](../evidence/03-claim-index.md#k-45), [M-120](../evidence/04-metric-ledger.md#m-120)) |
| Independent quality evaluator | gpt-5 (setting) | Used only in measurement. Its model was retired on 2026-12-11, so it cannot run until the setting changes ([P-16](../evidence/03-claim-index.md#p-16), [D-50](../evidence/05-discrepancies.md#d-50)) |

**Model check** turns a swap into a repeatable process ([P-07](../evidence/03-claim-index.md#p-07)):
1. Replay real recent prompts through candidate models under a spending cap.
2. Score deterministically against the current model's own noise floor.
3. Recommend the cheapest model within 0.10.
4. Switch nothing until a person presses "Use this".

Its limits: it has not been run on Live; the 2026-12-11 switch did not go through it; résumé stages
cannot be replayed, so the résumé's model rests on the October trial and one Sonnet run; and none of
the stages governed since 2026-10-25 can be replayed either.

## What things cost (Live telemetry)

**The first two tables describe the gpt-5-mini system** (before 2026-12-11). They are dated history,
not today's cost. The one measured Live résumé on Claude Sonnet 5.5 is in its own table below.

| What | Cost | Basis |
|---|---|---|
| Writing and reviewing one résumé (language-model calls) | **≈ $0.11** | 32 résumés, 2026-10-21 → 10-24 ([M-03](../evidence/04-metric-ledger.md#m-03)) |
| — the selector's and writer's share | ≈ $0.06 | Same ([M-03](../evidence/04-metric-ledger.md#m-03) breakdown) |
| — the two-seat review's share | ≈ $0.03 | Same; since 2026-11-01 (`173274d`; decided 2026-10-31, [DEC-79](07-decision-log.md#dec-79)) the readers run only on the person's press ([A-136](../evidence/03-claim-index.md#a-136)) |
| Recorded run total (upper bound) | mean $0.19 | Includes concurrent account spend; not a per-résumé cost ([M-04](../evidence/04-metric-ledger.md#m-04)) |
| Preparing and assessing a job (Chart My Course, now Assess my fit) | mean $0.02, median $0.015; mean 54 s | 89 runs on 29 jobs; same upper-bound caveat ([M-51](../evidence/04-metric-ledger.md#m-51)) |
| One evidence-chat call (Haiku, cached) | mean $0.0033 | 108 calls ([M-21](../evidence/04-metric-ledger.md#m-21)) |
| One ordinary discovery run | $0.016–0.064 | 18 runs ([M-10](../evidence/04-metric-ledger.md#m-10)) |
| Company research | ≤ 4 searches + one Haiku brief | Code bound |
| Live's last 30 days on gpt-5-mini | 61 résumés; $3.60 on gpt-5-mini, 3.7M input and 1.3M output tokens | Read on 2026-12-11; gpt-5-mini calls only, mostly one account ([M-116](../evidence/04-metric-ledger.md#m-116)) |
| One assessment, with the owner's 27 queued and two running at a time | about $0.08 each (about 2,200 Jev readings) | Live, 2026-12-09 ([M-135](../evidence/04-metric-ledger.md#m-135)) |

**From Product 4.1 (Live telemetry, read 2026-10-31; gpt-5-mini default).** Each row is its own
system state; none continues a row above as a trend.

| What | Cost | Basis |
|---|---|---|
| Résumé run after the speed route (recorded run total, upper bound) | mean $0.160, median $0.128 | 17 runs from the Live deploy of `77acb9c` to 2026-10-31 ([M-60](../evidence/04-metric-ledger.md#m-60)). Compare with [M-04](../evidence/04-metric-ledger.md#m-04) side by side only: the flow changed |
| — selector, bullet writer and summaries per run | about $0.013, $0.0135 and $0.022 | Same runs, by stage ([M-60](../evidence/04-metric-ledger.md#m-60)) |
| Reading lines that list several asks (at assessment) | $0.0244 for 19 Haiku calls | Since its Live deploy ([M-67](../evidence/04-metric-ledger.md#m-67)) |
| Application chat | $0.029 for 20 writer calls; $0.005 for 6 question readings | Since 2026-10-27 ([M-71](../evidence/04-metric-ledger.md#m-71)) |
| One living-résumé answer | mean $0.00066 per model call | 14 answers through links, not my previews ([M-69](../evidence/04-metric-ledger.md#m-69)) |
| Career Chat's read routing | $0.0071 for 336 Jev questions | Since its Live deploy; cache hits write no row ([M-70](../evidence/04-metric-ledger.md#m-70)) |
| Suggesting Growth plans (Beta) | $0.0027 for one call covering 15 items | Session record ([M-81](../evidence/04-metric-ledger.md#m-81)) |

**Since the switch to Claude Sonnet 5.5 (session records).** A different system state again. Single
runs, not a trend, and not comparable with the gpt-5-mini rows above.

| What | Cost and time | Basis |
|---|---|---|
| The first Live résumé on Sonnet | $0.331 in all ($0.298 Sonnet over 12 calls, $0.0066 Haiku subheadings, the rest Jev); 149 s; 0 failed calls | One run, 2026-12-11 ([M-115](../evidence/04-metric-ledger.md#m-115)) |
| — the five summary calls of that run | $0.18 of the $0.331 | They ran in parallel with the same prompt start, so each paid the cache write and none read the cache ([D-59](../evidence/05-discrepancies.md#d-59)) |
| One résumé on Live's code after the quality fixes | $0.290, two printed pages, all 10 written checks passing | One run on a throwaway copy, 2026-12-14 ([M-117](../evidence/04-metric-ledger.md#m-117)) |

**Earlier figures (different system states).** The first one-button résumé of the extracted application (2026-10-04)
cost $0.25 and took 868 s, of which grounding was 493.5 s. Exhaustive per-piece model review of a
posting cost $0.45 and 267 s. Reading six pieces per requirement once cut that to $0.04 and 46 s
([M-22](../evidence/04-metric-ledger.md#m-22)). Jev and stories then replaced the model reading
entirely. **These figures belong to different system states and are not one trend.**

## Latency

Rows dated before 2026-12-11 describe the gpt-5-mini system.

| Path | Time | Note |
|---|---|---|
| Résumé run | median 207 s | The writing phase averages 86.5 s; the two-seat review 66.5 s ([M-05](../evidence/04-metric-ledger.md#m-05)). Before the summary rebuild |
| Résumé run after the speed route | mean 214 s, median 210 s | 17 Live runs ([M-60](../evidence/04-metric-ledger.md#m-60)). I asked for half the time and cost ([DEC-55](07-decision-log.md#dec-55)); M-60 does not show the run time halved; M-05 is a different system state |
| Readers and What's Next inside the build | 83–155 s of each 164–304 s run | 6 Live runs before they moved onto the person's press on 2026-11-01 (`173274d`; decided 2026-10-31, [DEC-79](07-decision-log.md#dec-79)); a saving only when the person does not press ([M-113](../evidence/04-metric-ledger.md#m-113)) |
| Summaries at low vs medium reasoning | 86 s vs 148 s and 174 s, comparable support per sentence | One Beta comparison on one posting ([M-61](../evidence/04-metric-ledger.md#m-61)) |
| Reading a line that lists several asks | median 9.4 s per call | Haiku, on Live ([M-67](../evidence/04-metric-ledger.md#m-67)) |
| Application-chat writer call | median 9.3 s | On Live ([M-71](../evidence/04-metric-ledger.md#m-71)) |
| Evidence chat call | p50 11.5 s | Haiku; replies stream, but the model thinks before writing |
| Jev question | p50 0.31–1.10 s | Depends on the question; run 32 at a time ([M-59](../evidence/04-metric-ledger.md#m-59)) |
| Opportunity page while background work ran | 4–6 s → separate runner | ~1 s expected; no measured "after" figure ([M-29](../evidence/04-metric-ledger.md#m-29)) |
| The first Live résumé on Claude Sonnet 5.5 | 149 s | One run, without the readers (they run on the press); a different system state ([M-115](../evidence/04-metric-ledger.md#m-115)) |
| One assessment, with 27 queued and two running at a time | 128–588 s each | The owner's 27 queued assessments on Live, 2026-12-09 ([M-135](../evidence/04-metric-ledger.md#m-135)) |

**Waiting for a turn.** Work that calls a model runs two at a time for everybody together, never more
than two for one person, and people take turns for a free slot ([P-43](../evidence/03-claim-index.md#p-43)). I set that limit from a
measurement on Live: the runner is one Python process on a two-core host, and more work at once was
not faster. Two at once made about 1,110 model and Jev calls a minute, three 1,000–1,300, and sixteen
150–650 with the runner at 100% of one CPU ([M-135](../evidence/04-metric-ledger.md#m-135), [DEC-107](07-decision-log.md#dec-107)). So a person's
work can wait behind someone else's; the page header says so.

**Things done for latency:**
- résumé sections are written in parallel;
- Jev questions run 32 at a time;
- background work moved into its own lower-priority process;
- prompt caching on Claude calls;
- low reasoning effort for plain chat questions (about 45% less time across 13 replayed turns);
- the summaries' Jev matching and plain words start beside the bullets, and the summary planner and
  writers run at low reasoning ([A-88](../evidence/03-claim-index.md#a-88), [M-61](../evidence/04-metric-ledger.md#m-61));
- plain words are kept and never asked for again ([A-87](../evidence/03-claim-index.md#a-87));
- only a bullet past two printed lines gets a second call; on one replayed résumé that meant 3 writer
  calls where there had been 6, with the same bullets ([A-91](../evidence/03-claim-index.md#a-91), [M-63](../evidence/04-metric-ledger.md#m-63));
- the readers run only when the person presses for them, so a written résumé opens at once
  ([A-136](../evidence/03-claim-index.md#a-136), [M-113](../evidence/04-metric-ledger.md#m-113));
- opportunity pages read only the Jev answers they ask for;
- the opportunities list's counts are computed once and kept, because counting 71 résumés' review
  views took 86 s ([M-76](../evidence/04-metric-ledger.md#m-76)); the labels of that time were replaced by the priority list
  ([A-79](../evidence/03-claim-index.md#a-79), superseded; [A-148](../evidence/03-claim-index.md#a-148)).

## Cost controls, and their honest limits

- **Paid surfaces have their own caps.** Each share link has a spend cap, each discovery source a
  monthly cap (the job-board site search fits inside the month's room), and each model check an
  admin cap, all checked before the call. Since 2026-12-13 a billed answer the app could not use
  counts toward them ([P-08](../evidence/03-claim-index.md#p-08)).
- **The global ceiling only binds on declared estimates.** Most stages declare none, so the real
  bounds are the per-surface caps above plus a daily alert ([P-08](../evidence/03-claim-index.md#p-08),
  [D-16](../evidence/05-discrepancies.md#d-16)).
- **Jev's prepaid credits are an outer bound, and running out is silent.** When they ran out on
  2026-12-12, every Jev reading was refused for about 11 hours until I added credits. Runs carried on
  and read each refusal as "no answer"; a Beta preparation run completed on 604 refused readings
  ([M-139](../evidence/04-metric-ledger.md#m-139), [D-54](../evidence/05-discrepancies.md#d-54)).
- **Exact limits are deliberately not published**, so they can't be used to maximize someone
  else's cost.

## Known measurement gaps

- **Per-call seconds** are not recorded for the writer, the selector, the readers or the summary
  calls. Latency for those stages exists only per phase; the summary steps keep theirs in the run's
  phases. The editor records its seconds, and concept indexing has since 2026-12-10
  ([P-17](../evidence/03-claim-index.md#p-17)). An interview-coach turn stores no time on the turn either ([D-21](../evidence/05-discrepancies.md#d-21)).
- **The run total** is an account-wide ledger difference, so it is inflated by concurrent work. The
  queue of two narrows that but does not remove it: chat, Jev and embeddings run outside it
  ([D-21](../evidence/05-discrepancies.md#d-21), [P-32](../evidence/03-claim-index.md#p-32)).
- **Apify-backed searches record an estimate**, not the bill: pages or jobs returned times the plan's
  list price, labeled as estimated. The bill is reconciled only onto the discovery run's summary
  ([D-56](../evidence/05-discrepancies.md#d-56)).
- **Parallel Claude calls pay for the cache without using it.** Calls that start together with the
  same prompt start each pay the cache write ([D-59](../evidence/05-discrepancies.md#d-59)).
- **GitHub reads are not recorded.** They are free and need no credential, but they go around the
  governed call boundary ([D-28](../evidence/05-discrepancies.md#d-28)).
- **Career Chat's routing** asks up to 14 Jev questions in turn on a message; what that adds to a
  chat turn's time is not measured ([A-104](../evidence/03-claim-index.md#a-104)).
