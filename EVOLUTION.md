# Evolution — from the layer documents to the current application

This is the story from the July 2026 documents, through the earlier build that the 2026-09-30
retrospective described (the **baseline**), to Live `e900315` (2026-12-21). Every dated claim links
to the [claim index](evidence/03-claim-index.md) or [metric ledger](evidence/04-metric-ledger.md).
The diagrammatic version is [Architecture 07](architecture/07-historical-and-planned.md).

> **The premise never changed:** the bottleneck isn't generating a career artifact; it's building a
> durable understanding of the person that the artifact can be grounded in. The implementation
> changed almost completely, roughly four times.

## At a glance

| Period | System | What it believed | What it learned |
|---|---|---|---|
| 2026-07-08 | Three layer documents | Discovery before representation; verified knowledge; human validation | — (no software yet) |
| 07-17 → 08-06 | Predecessor: Markdown libraries in git, an Open WebUI front end | Truth lives in files a person edits | Slow (~183 s per run), single-user, never deployed ([H-02](evidence/03-claim-index.md#h-02)) |
| 08-06 → 09-29 | Earlier build ("beta4"): web app, then hosted multi-user Live | A model may propose; only a person may approve | Measurement kept contradicting the product; evidence was being manufactured across roles; rules in prose kept being undone |
| **09-29** | **Baseline** (`38f4bbf`) | Bounded Fit, capability addresses, one-press "Express" résumé | — |
| 10-03 → 12-21 | Current application (extracted) | Authority in the schema; Jev selects, models write; fix at the source; assess before writing; a gap is what a reader would act on | This portfolio |

## 1. Before software: the layer documents (2026-07-08)

Three layers, each with its own version ([H-01](evidence/03-claim-index.md#h-01)):

| Layer | Version | Question | Contents |
|---|---|---|---|
| Knowledge ("CareerOS") | 2.2 | What is true? | Markdown libraries of one career: profile, timeline, 14 project write-ups, metrics, stories, bullets |
| Product | 3.0 | How should the system think? | 18 documents: vision, principles, five engines (Discovery, Knowledge, Learning, Reasoning, Navigation), a PRFAQ, roadmap, ADRs |
| Application | 3.0 | How should the user experience it? | 14 artifact standards, from résumés to promotion packets |

Two ideas from these documents survive today: **"Most AI career products optimize generation.
Career Navigator optimizes discovery"**, and every artifact must be "interview-defensible and
traceable to verified evidence". Most of the Application layer was never built: no executive
biography, promotion packet, performance-review support, Learning engine or Persona system
([D-24](evidence/05-discrepancies.md#d-24)).

## 2. The predecessor (2026-07-17 → 08-06)

A single-user "career operating system" ([H-02](evidence/03-claim-index.md#h-02)):
- Markdown libraries in git were the source of truth.
- A FastAPI service posed as a chat backend behind Open WebUI.
- Approving a change wrote Markdown and made a git commit.
- Generation ran on a local model.

It was never deployed. Semantic runs took about 183 s. The knowledge model was reshaped about five
times in six days. The new build started on 2026-08-06 while the predecessor was still being
committed to, and no code was carried across.

## 3. The earlier build, up to the baseline (2026-08-06 → 09-29)

Condensed from the baseline's architecture generations G1–G11. Each step is approach → failure →
response.

1. **Proposals as the only intake** (08-06). Truthfulness was enforced "in code, not only in
   prompts", and chat could only create pending proposals. The rule "a model may propose; only a
   person may approve" entered the agent instructions and never left
   ([H-03](evidence/03-claim-index.md#h-03)).
2. **Measurement started contradicting the product** (08-11 → 08-17):
   - Four deterministic validators judging support scored at chance (5–7 of 17); a model validator
     scored 13/17 ([M-33](evidence/04-metric-ledger.md#m-33)).
   - Coverage displayed as 22 of 22 re-scored to 10 covered and 12 partial (72% weighted), and three runs of one job read 78, 64 and 70%
     because failures were shown as verdicts ([H-06](evidence/03-claim-index.md#h-06)).
   - **QC-1:** the canonicalization step was citing context the system had put into its own prompt.
     The fix cut prompt-sourced citations from **49.47% to 3.62%** and raised admission yield from
     **19.65% to 45.65%** ([M-01](evidence/04-metric-ledger.md#m-01), [M-02](evidence/04-metric-ledger.md#m-02)).
   - Rules followed: no paid calls in tests; a failed judgment is never a verdict.
3. **The architecture was discovered, not designed** (08-10). It was reconstructed from code about
   100 commits in. The agent instructions grew to 1,030 lines, which is size, not quality ([M-50](evidence/04-metric-ledger.md#m-50)).
4. **Retrieval went through seven generations.** One failure kept recurring: evidence with no index
   entry became invisible.
5. **Hosted, multi-user Live** arrived on 2026-09-06, with sign-in and PostgreSQL. Real users were
   recorded from 09-21 ([H-10](evidence/03-claim-index.md#h-10)). Where inference ran oscillated six
   times ([H-13](evidence/03-claim-index.md#h-13)).
6. **The human acceptance gate was retired** (09-10). I decided it assigned to a person work the
   system is supposed to do ([H-09](evidence/03-claim-index.md#h-09)).
7. **Repeatability came from persistence** (09-17). Re-judging every run gave 16, 2 and 7 ([M-34](evidence/04-metric-ledger.md#m-34)) established
   requirements on an unchanged posting. Persisting gated findings made an unchanged rerun identical
   (21/21) at $0 ([M-34](evidence/04-metric-ledger.md#m-34)).
8. **The judged unit changed five times**, each move for cost, reproducibility or stability. None was
   recorded as an accuracy gain ([H-14](evidence/03-claim-index.md#h-14)).
9. **Bounded Fit** (09-24 → 09-29). Requirements were being "established" by combining unrelated
   roles, so answers were forced to come from one coherent body of work. It "became the product
   through use" ([H-07](evidence/03-claim-index.md#h-07)).
10. **Release discipline was learned the hard way.**
    - A deploy override shipped untested code and was removed after 26 hours
      ([H-11](evidence/03-claim-index.md#h-11)).
    - Agents revived rules I had retired: one I retired twice, another only on "the third time of
      asking"
      ([H-12](evidence/03-claim-index.md#h-12)).

## 4. The baseline (2026-09-29, `38f4bbf`)

At the baseline, a job opened on the Bounded Fit page. One "Express" press grouped evidence, re-ran
fit, drafted bullets and wrote a résumé. Retrieval routed through embedded capability statements to
at most three bodies of work. All inference was hosted. The retrospective found 11 open
contradictions between documents and code. The most important was that a derived "capability" was
in places used as evidence ([H-18](evidence/03-claim-index.md#h-18)).

## 5. The last three days of the earlier build (09-30 → 10-02)

Twenty-three commits, all on the résumé path. Each change tripped the 10,000-test legacy suite: one
commit reported 9,453 passed and 27 failed ([M-48](evidence/04-metric-ledger.md#m-48)), and five commits existed only to classify failures caused
by the commit before. On 10-02 I had the Staged Planner's page-fitting stages deleted, "rather than
parked", and page rationing turned off on Beta. The experiments that defined the next architecture
(V2-1033…1061) were never committed.

## 6. The extraction (2026-10-03)

The governing rule: **"Migrate only capabilities and data whose authority and purpose are
understood. Do not copy the application and then try to remove the slop."**
([P-30](evidence/03-claim-index.md#p-30))

- **Why:**
  - an authority defect: retrieval accepted a job id and ignored it, so six jobs returned one
    identical set of relationships;
  - velocity: about 10,000 contract tests against a target of under 1,000.
- **How:**
  - a new repository and PostgreSQL from day one;
  - two authority boundaries in the schema (a job owns its requirements; a role owns what may
    compose);
  - one governed boundary for model calls with no fallbacks.
- **What was kept:**

  | Disposition | Count |
  |---|---:|
  | Capabilities re-implemented | 5 |
  | Data sets imported as data only | 6 |
  | Kept as reference only | 5 |
  | Rejected | 7 |

- **Proof:**
  - four verification jobs reproduced exactly on independently written routing;
  - 117 contracts ran in 3.16 s, against 10,541 before ([M-49](evidence/04-metric-ledger.md#m-49));
  - a clean-room test boots the application with the old system's imports made to fail.
- **Measured the same day:** an optimizer's "improvement" turned out to be inside evaluator noise (readings of an unchanged résumé ranged by up to 3 major findings), and was
  reversed ([M-26](evidence/04-metric-ledger.md#m-26)).

## 7. Since the extraction (2026-10-03 → 10-31)

| Phase | Dates | What changed |
|---|---|---|
| Product from pipeline | 10-04 → 10-05 | One-button résumé; Change Documents as the only evidence writer ([K-10](evidence/03-claim-index.md#k-10)); accounts; **forced row-level security, built the same day an agent's script running as schema owner deleted 17,183 rows** ([H-17](evidence/03-claim-index.md#h-17)); exhaustive review replaced by six pieces read once ([M-22](evidence/04-metric-ledger.md#m-22)); deploy by named commit |
| Review-centered job flow | 10-06 → 10-07 | Résumé review against a posting; What's Next; "relevance is not sufficiency"; Chart My Course |
| Journey, world, connections | 10-08 → 10-10 | My Journey; durable background work ([P-09](evidence/03-claim-index.md#p-09)); career world; LinkedIn import; Change Course with zero model calls ([A-58](evidence/03-claim-index.md#a-58)) |
| New users; Jev over model calls | 10-10 → 10-12 | First five minutes; "Jev selects" ([M-23](evidence/04-metric-ledger.md#m-23)); requirement sift; prevention without extra calls |
| **Stories + recruiter-selects** | 10-13 → 10-14 | Fragments glued into stories ([K-06](evidence/03-claim-index.md#k-06)); the project rules (fix at the source; Jev selects; one writer, one editor); the recruiter-selects résumé flow ([A-11](evidence/03-claim-index.md#a-11)); flagged evidence excluded |
| **Beta before Live** | 10-14 | Live deploys only from approved commits ([P-11](evidence/03-claim-index.md#p-11)); every call recorded and priced ([P-03](evidence/03-claim-index.md#p-03)) |
| Evidence chat | 10-14 → 10-16 | "Tell your record": propose, then Save ([K-13](evidence/03-claim-index.md#k-13)) |
| Interview, research, runner, routing | 10-19 → 10-20 | Own questions; Jev-chosen interview evidence; company research; separate runner; eligibility never screened ([A-04](evidence/03-claim-index.md#a-04)); per-task models ([M-19](evidence/04-metric-ledger.md#m-19)) |
| **Discovery to apply** | 10-20 → 10-21 | Discover Jobs ([A-30](evidence/03-claim-index.md#a-30)); apply kits and extension ([A-38](evidence/03-claim-index.md#a-38)); career-site index pilot |
| Beta and Live unified | 10-21 | One code base, schema and set of documents; only the labs differ (until 10-28, below) |
| Tune and gap chat | 10-21 → 10-22 | Tune my evidence (retired 10-30, below); guided gap discovery with code-decided stops ([A-08](evidence/03-claim-index.md#a-08)); prompt caching |
| **Assess first** | 10-22 → 10-24 | Nothing writes a résumé without the Write press ([A-37](evidence/03-claim-index.md#a-37)); gap = what a reader would pass on ([A-06](evidence/03-claim-index.md#a-06)); a real reading overrides the estimate; themes; bullets bound to stories by schema ([A-13](evidence/03-claim-index.md#a-13)); the chat in a rail beside every page ([A-106](evidence/03-claim-index.md#a-106)) |
| **Interview coach** | 10-25 → 10-26 | The role read from the posting alone first ([A-62](evidence/03-claim-index.md#a-62)); answers only from verified claims, every line footnoted ([A-63](evidence/03-claim-index.md#a-63), [A-64](evidence/03-claim-index.md#a-64)); the coach leads Interview Prep and the old preparation card goes ([A-71](evidence/03-claim-index.md#a-71), [D-39](evidence/05-discrepancies.md#d-39)); what a message means read by Jev, not phrase lists ([A-66](evidence/03-claim-index.md#a-66), [DEC-43](product/07-decision-log.md#dec-43)); one contract for every interview stage ([A-67](evidence/03-claim-index.md#a-67)); the Upcoming card ([A-72](evidence/03-claim-index.md#a-72)) |
| Application chat; gaps go to the job | 10-27 | The application chat ([A-73](evidence/03-claim-index.md#a-73)); one stated model exception at Chart My Course, a line that lists several asks ([A-05](evidence/03-claim-index.md#a-05), [DEC-47](product/07-decision-log.md#dec-47)); a gap's saved story applied to the job at Save ([A-81](evidence/03-claim-index.md#a-81)); opportunity labels ([A-79](evidence/03-claim-index.md#a-79)) |
| **Read layer; Live its own line; summaries rebuilt** | 10-28 | Career Chat reads the account through governed read-only operations ([A-102](evidence/03-claim-index.md#a-102), [DEC-49](product/07-decision-log.md#dec-49)); Live deployed from its own cherry-picked branch, without the evidence timeline, career themes and major outcomes ([P-37](evidence/03-claim-index.md#p-37), [DEC-50](product/07-decision-log.md#dec-50)); the professional and role summaries written from a supported positioning ([A-82](evidence/03-claim-index.md#a-82), [A-85](evidence/03-claim-index.md#a-85), [DEC-51](product/07-decision-log.md#dec-51)) |
| Summaries placed as written; finished-line bullets | 10-29 | Summaries never replaced by a backup ([A-84](evidence/03-claim-index.md#a-84), [DEC-53](product/07-decision-log.md#dec-53)); a red button writes just a missing summary ([A-90](evidence/03-claim-index.md#a-90)); the speed route ([A-88](evidence/03-claim-index.md#a-88), [M-60](evidence/04-metric-ledger.md#m-60)); bullets drafted as their finished line, shortened only past two printed lines ([A-91](evidence/03-claim-index.md#a-91), [DEC-59](product/07-decision-log.md#dec-59)); citations follow a line's words ([A-93](evidence/03-claim-index.md#a-93)); the polish experiment closed ([A-97](evidence/03-claim-index.md#a-97)); Growth offered on the turn, once ([A-108](evidence/03-claim-index.md#a-108)) |
| **Navi** | 10-30 | A tab on every page opens that page's chat; Your Career becomes four pages; *Tune my evidence* retired ([A-105](evidence/03-claim-index.md#a-105), [A-107](evidence/03-claim-index.md#a-107), [DEC-68](product/07-decision-log.md#dec-68)); Growth action plans ([A-109](evidence/03-claim-index.md#a-109)); a theme is one gap on every page ([A-78](evidence/03-claim-index.md#a-78)); a reason drafted from the record ([A-68](evidence/03-claim-index.md#a-68)); told work offered as an addition ([A-75](evidence/03-claim-index.md#a-75)) |
| **Living résumé and GitHub portfolio** | 10-31 | The share link renamed the living résumé; a posting answered as a résumé laid out by code ([A-112](evidence/03-claim-index.md#a-112), [DEC-70](product/07-decision-log.md#dec-70)); situational questions as labeled interpretations ([A-114](evidence/03-claim-index.md#a-114)); a GitHub portfolio behind it, with "Make all public" ([A-120](evidence/03-claim-index.md#a-120), [DEC-74](product/07-decision-log.md#dec-74)) |

## 8. November and December (2026-10-31 → 12-21)

Two working stretches with a pause between them. In November the work went into the interview coach,
the posting's own reading and evidence from connected assistants. From 2026-12-08 it went into the
opportunity workspace, reviewing gaps with Navi, Discover and a new person's first steps, and on
2026-12-11 into a model switch forced by the provider. The week-by-week commit counts are in
[M-141](evidence/04-metric-ledger.md#m-141).

| Phase | Dates | What changed |
|---|---|---|
| **US spelling; readers on press** | 10-31 → 11-02 | The record's British spellings, which I never wrote, were written again in US spelling as one change, on my written approval instead of a press ([K-37](evidence/03-claim-index.md#k-37), [DEC-76](product/07-decision-log.md#dec-76), [M-84](evidence/04-metric-ledger.md#m-84)); a résumé opens as soon as it is written, and the two readers read it only when the person presses ([A-136](evidence/03-claim-index.md#a-136), [DEC-79](product/07-decision-log.md#dec-79)); no analysis of Live data unless I say so ([DEC-78](product/07-decision-log.md#dec-78)) |
| The coach reads named work | 11-01 → 11-05 | The coach reads the work a person names on their record as their example ([A-152](evidence/03-claim-index.md#a-152), [DEC-80](product/07-decision-log.md#dec-80)); introductions built from evidence a listener follows ([DEC-81](product/07-decision-log.md#dec-81), [M-130](evidence/04-metric-ledger.md#m-130)); coaching feedback never becomes evidence, only statements of career work ([K-41](evidence/03-claim-index.md#k-41), [DEC-83](product/07-decision-log.md#dec-83)) |
| Coverage; how a change is judged | 11-04 → 11-05 | Subheadings on Live as an opt-in over a written résumé ([A-99](evidence/03-claim-index.md#a-99)); a story that won a requirement is always written, and only the page fit cuts ([DEC-85](product/07-decision-log.md#dec-85), [M-102](evidence/04-metric-ledger.md#m-102)); a change is judged by whether it is better than Live, gains and losses listed ([DEC-84](product/07-decision-log.md#dec-84)); the work shown on a page after every paid run ([DEC-82](product/07-decision-log.md#dec-82)) |
| Ten-step subheadings; the writer parked | 11-10 → 11-11 | Subheadings named for what the posting asks, in ten steps on Claude Haiku, a stated exception to "Jev selects" ([DEC-87](product/07-decision-log.md#dec-87), [D-10](evidence/05-discrepancies.md#d-10)); the bullet standard ([DEC-88](product/07-decision-log.md#dec-88)); writer experiments parked, and Live keeps its writer ([DEC-89](product/07-decision-log.md#dec-89), [M-110](evidence/04-metric-ledger.md#m-110)); the full suite once on the Live code before a Live deploy ([DEC-90](product/07-decision-log.md#dec-90)) |
| **What the job is about** | 11-11 | One reading of the posting alone says what the job is about and orders its qualifications inside the posting's own Required / Nice-to-have split, and the order feeds the résumé ([A-124](evidence/03-claim-index.md#a-124), [A-125](evidence/03-claim-index.md#a-125), [DEC-91](product/07-decision-log.md#dec-91), [DEC-92](product/07-decision-log.md#dec-92), [M-92](evidence/04-metric-ledger.md#m-92)) |
| Applications, reminders, coach tools | 11-12 → 11-15 | Job Fit Performance ([A-150](evidence/03-claim-index.md#a-150), [DEC-94](product/07-decision-log.md#dec-94)); the application chat offers told work once ([DEC-93](product/07-decision-log.md#dec-93)); interview times and reminder emails with prep ([A-151](evidence/03-claim-index.md#a-151), [DEC-96](product/07-decision-log.md#dec-96)); one résumé draft service for every caller ([A-161](evidence/03-claim-index.md#a-161), [DEC-95](product/07-decision-log.md#dec-95)); the coach's evidence tools: reuse, amend or add ([A-65](evidence/03-claim-index.md#a-65), [DEC-97](product/07-decision-log.md#dec-97)) |
| **Evidence from connected assistants** | 11-16 → 11-18 | An assistant the person connects may submit evidence, and only the person's approval adds it ([K-36](evidence/03-claim-index.md#k-36), [DEC-98](product/07-decision-log.md#dec-98)); the consent page decides what a connection may do, and Live names itself Career Navigator ([A-56](evidence/03-claim-index.md#a-56), [DEC-99](product/07-decision-log.md#dec-99)); first use ([M-86](evidence/04-metric-ledger.md#m-86)); a submission may update records already there, only at the person's press ([DEC-100](product/07-decision-log.md#dec-100)); a quote in Navi's reply becomes a citation ([A-160](evidence/03-claim-index.md#a-160)) |
| A pause | 11-19 → 12-07 | Nothing was committed ([M-141](evidence/04-metric-ledger.md#m-141)) |
| **The opportunity workspace** | 12-08 → 12-09 | Opportunities grouped by priority, and an opportunity as two tabs, Job Fit and Apply ([A-126](evidence/03-claim-index.md#a-126), [A-148](evidence/03-claim-index.md#a-148), [DEC-103](product/07-decision-log.md#dec-103)); a proposed piece editable before Save ([DEC-102](product/07-decision-log.md#dec-102)); the example walkthrough in its own preview account ([A-149](evidence/03-claim-index.md#a-149), [DEC-101](product/07-decision-log.md#dec-101)); Navi's view on the odds, never a percentage ([A-134](evidence/03-claim-index.md#a-134), [DEC-104](product/07-decision-log.md#dec-104)); an accepted gap reads Ready to apply without changing the fit ([DEC-105](product/07-decision-log.md#dec-105)); the résumé previewed on Apply, and subheadings on every run ([A-140](evidence/03-claim-index.md#a-140), [DEC-106](product/07-decision-log.md#dec-106)); the runner stalled for about 12 hours and now gives a slot back when a claim fails ([M-136](evidence/04-metric-ledger.md#m-136)) |
| One queue; site search | 12-10 | Two pieces of model work at a time for everybody together, with turns ([P-43](evidence/03-claim-index.md#p-43), [DEC-107](product/07-decision-log.md#dec-107)); Discover's site search and quick-read shortlist ([A-142](evidence/03-claim-index.md#a-142), [A-143](evidence/03-claim-index.md#a-143), [DEC-108](product/07-decision-log.md#dec-108), [M-120](evidence/04-metric-ledger.md#m-120)); a new person's first walk fixed where it broke ([A-157](evidence/03-claim-index.md#a-157), [DEC-109](product/07-decision-log.md#dec-109)) |
| **The model switch** | 12-11 | OpenAI retired gpt-5-mini; Live's default became Claude Sonnet 5.5 the same day, by host setting, without a Beta check or the full suite ([P-40](evidence/03-claim-index.md#p-40), [DEC-112](product/07-decision-log.md#dec-112), [M-133](evidence/04-metric-ledger.md#m-133)); Claude is sent the limits it refuses in words, and code holds each answer to the full schema ([P-42](evidence/03-claim-index.md#p-42)); failover put on hold the same day ([DEC-113](product/07-decision-log.md#dec-113), [D-53](evidence/05-discrepancies.md#d-53)); direct evidence dominates a merge ([K-43](evidence/03-claim-index.md#k-43), [DEC-110](product/07-decision-log.md#dec-110)); related evidence decided, shipped the next day ([K-44](evidence/03-claim-index.md#k-44), [DEC-111](product/07-decision-log.md#dec-111)); one named defect, one change ([DEC-114](product/07-decision-log.md#dec-114)) |
| Measuring waste; records of money | 12-12 → 12-13 | Bullets written and wasted ([P-13](evidence/03-claim-index.md#p-13), [DEC-115](product/07-decision-log.md#dec-115), [M-101](evidence/04-metric-ledger.md#m-101)); backups kept by a retention rule ([P-45](evidence/03-claim-index.md#p-45), [DEC-116](product/07-decision-log.md#dec-116)); Jev credits ran out and every Jev call was refused for about 11 hours ([M-139](evidence/04-metric-ledger.md#m-139), [D-54](evidence/05-discrepancies.md#d-54)); a paid answer the app cannot use is recorded with its cost ([P-03](evidence/03-claim-index.md#p-03)); three written checks ([A-137](evidence/03-claim-index.md#a-137)); a reworded bullet's story follows its words ([K-45](evidence/03-claim-index.md#k-45)) |
| **Beta and Live one line; reviewing with Navi** | 12-14 | Beta put on Live's code and the Beta-only labs dropped ([P-39](evidence/03-claim-index.md#p-39), [DEC-121](product/07-decision-log.md#dec-121)); once a reader has read the résumé, its own call replaces the estimate, and Navi drafts bullets the person can use ([A-07](evidence/03-claim-index.md#a-07), [A-133](evidence/03-claim-index.md#a-133), [DEC-123](product/07-decision-log.md#dec-123)); each reader's likelihood and must-have checklist ([A-129](evidence/03-claim-index.md#a-129), [DEC-124](product/07-decision-log.md#dec-124)); every reply ends with what is needed ([A-135](evidence/03-claim-index.md#a-135), [DEC-125](product/07-decision-log.md#dec-125)); a correction as tracked changes ([K-15](evidence/03-claim-index.md#k-15), [DEC-117](product/07-decision-log.md#dec-117)); whole-role years ([K-26](evidence/03-claim-index.md#k-26), [DEC-118](product/07-decision-log.md#dec-118)); one piece per piece of work, and merge cards ([K-38](evidence/03-claim-index.md#k-38), [K-39](evidence/03-claim-index.md#k-39), [DEC-119](product/07-decision-log.md#dec-119)); the page fitted after the editor ([DEC-127](product/07-decision-log.md#dec-127)); a new résumé carries the person's bullets and the must-haves ([A-138](evidence/03-claim-index.md#a-138), [DEC-128](product/07-decision-log.md#dec-128)); a retired story never an alternate ([D-44](evidence/05-discrepancies.md#d-44)) |
| **First steps; Discover on one page; Sharing** | 12-14 | An import written, then indexed together ([A-154](evidence/03-claim-index.md#a-154), [DEC-131](product/07-decision-log.md#dec-131), [M-87](evidence/04-metric-ledger.md#m-87), [M-88](evidence/04-metric-ledger.md#m-88)); projects imported ([K-12](evidence/03-claim-index.md#k-12)); Navi's looking-for questions ([A-156](evidence/03-claim-index.md#a-156), [DEC-132](product/07-decision-log.md#dec-132)); a full new-user trace ([DEC-133](product/07-decision-log.md#dec-133)); Discover as one search page ([DEC-129](product/07-decision-log.md#dec-129)); the Share your living résumé screen ([A-153](evidence/03-claim-index.md#a-153), [DEC-130](product/07-decision-log.md#dec-130)) |
| The ten-year rule; searching the record | 12-15 → 12-16 | Roles that ended more than ten years ago never count toward a requirement ([K-47](evidence/03-claim-index.md#k-47), [DEC-134](product/07-decision-log.md#dec-134)); Search my record for this ([K-42](evidence/03-claim-index.md#k-42), [DEC-135](product/07-decision-log.md#dec-135)); checklist risk in words, one gap at a time ([A-130](evidence/03-claim-index.md#a-130), [DEC-136](product/07-decision-log.md#dec-136), [DEC-137](product/07-decision-log.md#dec-137)); a piece's project asked and kept beside it ([K-35](evidence/03-claim-index.md#k-35), [DEC-138](product/07-decision-log.md#dec-138)); Growth on its own card ([DEC-139](product/07-decision-log.md#dec-139)); the import filter's question and the application routing line ([DEC-140](product/07-decision-log.md#dec-140)) |
| **Discover redesigned** | 12-18 → 12-21 | Seen before, dials and a reason for Not interested ([A-145](evidence/03-claim-index.md#a-145), [DEC-141](product/07-decision-log.md#dec-141)); Optimize my search ([A-146](evidence/03-claim-index.md#a-146), [DEC-142](product/07-decision-log.md#dec-142)); a refused press says why ([A-128](evidence/03-claim-index.md#a-128)); employer names read from the boards, Live `e900315` ([A-147](evidence/03-claim-index.md#a-147), [DEC-143](product/07-decision-log.md#dec-143)) |

Four working rules I had set earlier (ask before every paid run, no controls nobody asked for, no
invented rules, no deploy while a job runs) were first logged in this release
([DEC-144](product/07-decision-log.md#dec-144)–[DEC-147](product/07-decision-log.md#dec-147)).

<a id="8-what-changed-most-since-the-baseline"></a>

## 9. What changed most since the baseline

| Area | Baseline (2026-09-29) | Now (2026-12-21) |
|---|---|---|
| **Where rules live** | Mostly prose in a 1,030-line instruction file; enforcement uneven | Schema constraints, contract tests, a governed call boundary, release scripts; three short project rules. My other working rules for the agents live only in their instructions ([P-38](evidence/03-claim-index.md#p-38)) |
| **Unit of evidence** | Bodies of work routed through capability addresses | Stories (glued fragments) within one role, enforced by foreign keys; new detail written onto the piece of the same work ([K-38](evidence/03-claim-index.md#k-38)) |
| **Who judges evidence** | Model judges, persisted for repeatability | Jev for ranks and states, with nine named places where a language model still selects or decides ([D-10](evidence/05-discrepancies.md#d-10)); in assessment, two stated model steps ([A-05](evidence/03-claim-index.md#a-05)) |
| **Résumé writing** | Express: one press from analysis to an admitted résumé, with repair | Assess first; Write is its own press; recruiter selects by number; the bullet writer never sees requirements; bullets bound to stories; subheadings before the editor's one pass, the page fitted after it; summaries from a supported positioning, placed as written; the readers read on the person's press |
| **Gaps** | Coverage findings | Only what a reader would pass on, tracked per requirement by code; once a reader has read the résumé, its own call and its must-have checklist; reviewed with Navi one at a time |
| **Beyond the résumé** | Discovery and Growth pages inside the fit flow | Job discovery across ATSs, apply kits and an application chat, browser fill, status tracking, company research, an interview coach, Navi on every page reading the account, Growth action plans, a living résumé with a GitHub portfolio, a ChatGPT connector that can queue evidence for the person's approval, interview reminders |
| **Operations** | Hosted Live with a release suite and a removed override | Beta before Live on one branch line since 2026-12-14; one queue of model work for everybody; durable work, separate runner, backups kept by a retention rule, document snapshots, automatic rollback |
| **Measurement** | Ledger reservations vs charges; persisted findings | Every call recorded and priced, a paid answer the app cannot use included; capability registry; assessment vs review; bullets written and wasted; measured costs only |

<a id="9-what-stayed-constant"></a>

## 10. What stayed constant

- A model may propose; only a person may approve. Since 2026-11-16 that covers an assistant the
  person connects: what it sends waits for their approval ([K-36](evidence/03-claim-index.md#k-36)).
  The exceptions are named ([Knowledge 02](knowledge/02-admission-and-acceptance.md#every-way-in)).
- Unknown is never "no"; nothing is invented to fill a gap.
- Discovery before representation: the résumé is a test of the record, not the product.
- The working method: I decide and test; implementation agents build. The agents keep needing
  guardrails because they are fast in both directions ([Case study 06](case-studies/06-operating-the-human-agent-loop.md)).
