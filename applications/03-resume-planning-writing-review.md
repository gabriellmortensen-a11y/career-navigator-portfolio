# Applications 03 — Résumé planning, writing and review

*Applications 6.0 · describes Live `e900315` (2026-12-21) · diagram: [Architecture 04](../architecture/04-resume-flow.md) · case study: [02](../case-studies/02-preventing-unsupported-claims.md)*

**The question this answers:** how does the system turn selected evidence into a résumé, and what
keeps the writing from claiming more than the evidence shows?

## The design in one paragraph

A résumé holds two kinds of writing, and they are made two ways.

**Bullets.** Selection decides *which evidence* goes on the page. Every story selection chose for a
requirement is written, and so is the related evidence chosen for a requirement that has no story
of its own ([K-44](../evidence/03-claim-index.md#k-44)). A selector (a model playing a recruiter)
picks only among the remaining stories, by **number**, and then orders the drafts without cutting
any. Code copies the stories, verbatim, into the writer's prompt. **The bullet writer never sees the
requirements, the posting or anything the selector wrote.** Each bullet is drafted as the line that
will print, tagged with the story it was written from through a schema. Only a bullet longer than
two printed lines is shortened. This is the "recruiter-selects" flow, live since 2026-10-14
([A-11](../evidence/03-claim-index.md#a-11), [A-91](../evidence/03-claim-index.md#a-91)).

**Summaries.** The professional summary and each role's summary are written from a supported
positioning ([A-82](../evidence/03-claim-index.md#a-82),
[A-85](../evidence/03-claim-index.md#a-85)). A planner model reads the posting into a few needs. Jev
classes the person's stories against those needs. The planner writes a brief whose assertions can
cite only the matched stories (a citation is not required). The summary writers read the brief,
never the posting. Jev reads each sentence against the original stories and code checks the
wording. The summary is placed as written, with what they found shown beside it. Nothing replaces
it ([A-84](../evidence/03-claim-index.md#a-84)).

**After the writing.** Every long role is grouped under subheadings named for what the posting
asks; that step can also write two to four similar bullets as one line
([A-99](../evidence/03-claim-index.md#a-99), [K-43](../evidence/03-claim-index.md#k-43)). One editor
pass then corrects wording through a code gate ([A-16](../evidence/03-claim-index.md#a-16)), and the
page is fitted to two printed pages after it, on the words the person gets
([A-18](../evidence/03-claim-index.md#a-18)). The résumé opens as soon as it is written. The
recruiter and hiring-manager readers read it only when the person presses for them, and they
**report**; they don't rewrite it ([A-136](../evidence/03-claim-index.md#a-136)).

**Models.** Since 2026-12-11 the selector, the writers, the summary planner, the editor and the
readers run on Claude Sonnet 5.5, the host's default model; the grouping step runs on Claude Haiku
5.5 by assignment ([P-40](../evidence/03-claim-index.md#p-40), [P-41](../evidence/03-claim-index.md#p-41)). Before that they ran on gpt-5-mini,
which OpenAI retired that day.

## Who decides what

| Role | Kind | Decides |
|---|---|---|
| **Selection** | Code + Jev | Each requirement's chosen story and alternates; related evidence for a requirement with no chosen story ([K-44](../evidence/03-claim-index.md#k-44)); the pieces for each of the readers' must-haves on a new résumé ([A-138](../evidence/03-claim-index.md#a-138)); never a retired story ([A-94](../evidence/03-claim-index.md#a-94)) |
| **Selector** ("recruiter") | Language model | Which of the remaining alternates and other stories become bullets, and the order of the drafts, by number. It cannot drop a chosen story and cuts no draft |
| **Bullet writer** | Language model | The wording of each bullet, from the stories it was handed |
| **Summary planner** | Language model | What the posting needs; the positioning brief; which of the Jev-matched stories each assertion cites |
| **Jev** | Probability model | Whether each story is direct or transferable evidence for each need; whether each brief assertion and summary sentence is supported by the stories it cites; related evidence; the importance of each bullet to the posting; whether a merged line still states the direct-evidence bullet it replaces |
| **Summary writers** (professional, one per role) | Language model | The wording of each summary, from the brief |
| **Grouping step** | Claude Haiku + Jev | Subheadings in long roles; which similar bullets are written as one line ([A-99](../evidence/03-claim-index.md#a-99)) |
| **Editor** | Language model + code gate | Spelling, grammar and mechanical corrections only, as an overlay |
| **Page fit** | Code | Which bullets come off to fit two printed pages ([A-18](../evidence/03-claim-index.md#a-18)) |
| **Readers** (recruiter, hiring manager) | Language model ×2, on the person's press | Report coverage, importance and impact per requirement; each reader's call and must-have checklist ([A-15](../evidence/03-claim-index.md#a-15), [A-130](../evidence/03-claim-index.md#a-130)) |
| **Person** | Human | Press Write; reword, remove, reorder lines; press for the readers; press Fix on a line; press the red button for a missing summary; press Group on an older résumé; use or refuse a bullet Navi drafts; mark an optional requirement OK to cut; download |

## Stage by stage: what each stage receives

The summaries run in a lane of their own, started beside the bullets
([Summaries](#summaries-from-a-supported-positioning) below has their steps). The requirement list
comes from [Applications 01](01-job-analysis-and-assessment.md); its order is the ranking frozen
with the assessment ([A-125](../evidence/03-claim-index.md#a-125)). A posting sentence opening with
"Or" stays with the requirement it offers another way to meet
([A-95](../evidence/03-claim-index.md#a-95)).

| # | Stage | Kind | Receives | Sees requirement or posting text? | Produces |
|---|---|---|---|---|---|
| 1 | Write press | Human → code | — | — | One run for the opportunity, under a lock on its row, so two presses cannot open two; refused without an assessment ([A-37](../evidence/03-claim-index.md#a-37), [A-161](../evidence/03-claim-index.md#a-161)) |
| 2 | Evidence documents | Code | Stories | No | Canonical, hashed text per story |
| 3 | Selection | Code (+ Jev on ties) | The frozen assessment reading | Jev only, on ties | Chosen story per requirement, alternates. A retired story is never chosen or an alternate ([A-94](../evidence/03-claim-index.md#a-94)). Roles that ended more than ten years ago give nothing |
| 4 | Related evidence | Jev | Each requirement the main selection chose no story for, without the job title it names; every printable story | Jev only | Up to 8 stories a hiring manager would count as transferable experience (0.5 or over), marked related and never counted as covering it ([K-44](../evidence/03-claim-index.md#k-44)) |
| 5 | Must-haves and the person's bullets | Code | The readers' must-haves from the job's newest reading; the bullets the person added with Use it | No | Each must-have's pieces in the writer's material; each of the person's bullets carried in their own words ([A-138](../evidence/03-claim-index.md#a-138)) |
| 6 | Flag filter | Code + person's flags | Stories | No | Flagged stories removed, for bullets, summaries and related evidence alike ([K-17](../evidence/03-claim-index.md#k-17)) |
| 7 | Shared facts | Embeddings + Jev | One role's story sentences | No | Sentences two stories share, given to one of them ([A-14](../evidence/03-claim-index.md#a-14)) |
| 8 | Summaries' preparation, **beside stages 9–13** | **Model** (planner) → Jev → **model** | The posting; the stories of every role that may get bullets | **The planner reads the raw posting** | The posting's needs; each story classed against each need; stories in plain words ([A-82](../evidence/03-claim-index.md#a-82), [A-87](../evidence/03-claim-index.md#a-87)); the career journey, when none is saved ([A-86](../evidence/03-claim-index.md#a-86)) |
| 9 | Selector: pick stories (every role at once) | **Model** | Job title; the requirements grouped Required, Nice to have, Also in the posting, most important first; the role's alternates and other stories, numbered | **Yes** | Numbers only. Chosen and related stories are written without asking |
| 10 | Bullet writer: draft | **Model** | The stories, copied by code; the writing rule | **No.** A runtime guard refuses the call if the requirements block appears | Each bullet as its finished line: story number (enum), what was done, at most two results, the line ([A-91](../evidence/03-claim-index.md#a-91), [A-13](../evidence/03-claim-index.md#a-13)) |
| 11 | Selector: order the drafts | **Model** | Requirements + numbered draft bullets | **Yes** | Numbers only: an order. A draft it leaves out follows in written order; none is cut |
| 12 | Bullet writer: shorten, **only when needed** | **Model** | Only the bullets longer than 220 characters, never the person's own | **No** | Shorter text, each back in its own place ([A-91](../evidence/03-claim-index.md#a-91)) |
| 13 | Store | Code | — | — | Bullets with their story's event id, stored `UNGROUNDED`, chosen first, then related, then fill-ins, each in ranking order; the database refuses a cross-role citation ([K-02](../evidence/03-claim-index.md#k-02)) |
| 14 | Summaries' finish, **beside stage 15** | **Model** → Jev → **model** → Jev + code | The needs, Jev's classes, the stories in plain words, earlier work for a must-have, the journey, the bullets | Writers: **no** (a tested guard). The brief they read was written by a planner that read the posting. Code compares the summary with the posting for copied wording | The positioning brief; the professional summary and each role's summary, with findings ([A-82](../evidence/03-claim-index.md#a-82)–[A-85](../evidence/03-claim-index.md#a-85)) |
| 15 | Competencies | **Model** | Bullets only (the posting is a forbidden input, checked) | **No** | Competencies with citations; uncited ones dropped |
| 16 | Enrichment | Code | The summaries, when they arrive; the person's carried bullets | — | Summaries stored as written, `UNGROUNDED` ([A-84](../evidence/03-claim-index.md#a-84)); the person's bullets kept as their edits |
| 17 | Review phase: order and page estimate | Code | The stored order; the page budget | No | A first cut by page estimate that never takes a job's last bullet or a must-have's last |
| 18 | Subheadings (every role of five or more bullets) | **Claude Haiku** + Jev + code | The role's bullets and their stories; the posting's requirement lines (Jev only) | Jev only | Subheadings; flagged sets of similar bullets written as one line, kept only past code and Jev checks ([A-99](../evidence/03-claim-index.md#a-99), [K-43](../evidence/03-claim-index.md#k-43)) |
| 19 | Editor | **Model** → code gate → **model** verify | Résumé lines only | **No** | Corrections as an overlay: no new figure or name, no negation change, ≤ 6 words ([A-16](../evidence/03-claim-index.md#a-16)). Jev's "repeats" labels are read beside it; nothing removed |
| 20 | Page fit | Code (+ Jev importance) | The corrected résumé, laid out as the exported PDF | Jev only | Cuts until it prints on two pages ([A-18](../evidence/03-claim-index.md#a-18)); the editor's page count measured after it |
| 21 | Must-have receipt | Code | The finished page | No | Each must-have left with no bullet, **reported only** ([A-138](../evidence/03-claim-index.md#a-138)) |
| 22 | Written résumé | Code + Jev | The stored run and the person's edits | Jev only | Numbered lines ([A-96](../evidence/03-claim-index.md#a-96)); what it was written for ([A-139](../evidence/03-claim-index.md#a-139)); the three written checks ([A-137](../evidence/03-claim-index.md#a-137)); the summaries' findings as labels; citations that follow each line's words ([A-93](../evidence/03-claim-index.md#a-93)); a red button where a summary is missing ([A-90](../evidence/03-claim-index.md#a-90)); the button for the readers |
| 23 | Readers, **only on the person's press** | **Model ×2** | Requirements (no eligibility lines; education labeled a risk), the finished lines with the person's edits, readability measures counted by code | **Yes** (never the career record) | One row per requirement per seat; each reader's call and must-have checklist; **report only** ([A-15](../evidence/03-claim-index.md#a-15), [A-136](../evidence/03-claim-index.md#a-136)) |
| 24 | What's next, after the readers | **Model** | The review and the nearest evidence | Yes | Actions, e.g. "this story states no result: add one" |
| 25 | Person edits | Human | — | — | Reword, remove, reorder. **Saving starts no review.** A reworded line is cited only for what Jev reads its new words as showing, and linked to the story its words describe ([A-19](../evidence/03-claim-index.md#a-19), [K-45](../evidence/03-claim-index.md#k-45)) |
| 26 | Fix (optional) | Human → **model** → code gate → re-review | One line, its findings and its own evidence | **No** | A repaired line, at most two attempts, then both readers and a fresh editor reading ([A-17](../evidence/03-claim-index.md#a-17), [D-70](../evidence/05-discrepancies.md#d-70)) |
| 27 | Red button (optional) | Human → **model** → Jev + code | The build's own brief, or, when it kept none, needs and a brief written now from the posting; the stories cited | Writer: **no**; the planner reads the posting only when no brief was kept | Only the missing summary, with its findings; nothing else changes ([A-90](../evidence/03-claim-index.md#a-90)) |
| 28 | Group (optional, older résumés) | Human → stage 18 | A résumé written before every run grouped | As stage 18 | Subheadings on that résumé |
| 29 | A bullet from Navi (optional) | Human → **model** → code | A piece of the record for something a reader needs | Navi reads the review | One drafted bullet; Use it makes it the person's edit, outside the writer and editor ([A-133](../evidence/03-claim-index.md#a-133), [D-64](../evidence/05-discrepancies.md#d-64)) |
| 30 | Download | Code | The page with the person's edits and the editor's overlay | — | The same PDF export the page fit measured; previewed on Apply's card ([A-140](../evidence/03-claim-index.md#a-140)) |

A bullet has one writing call unless it is too long, or the grouping step writes it together with
similar bullets as one line (stage 18). How the "one writer pass, one editor pass" rule is read is
recorded in [D-09](../evidence/05-discrepancies.md#d-09).

## Bullets: each written as its finished line

- **The draft's shape** ([A-91](../evidence/03-claim-index.md#a-91)). For each bullet the answer
  must give the story number (an enum of the stories handed over), what the person did in the
  story's own verb, at most two results in the story's own words, and then the line. The line is
  asked for at about 25 words and never more than 27. Only the line is stored. On Claude the "at
  most two results" limit is said in the schema's description and held by code: an answer with
  more is refused whole, never trimmed ([P-42](../evidence/03-claim-index.md#p-42)).
- **Shortened only past two printed lines.** Only a bullet longer than 220 characters is sent to be
  shortened, to at most 25 words. Each answer replaces its own bullet. The person's own bullets are
  never shortened.
- **Count, identity and order.** Every chosen and related story gets a bullet; the selector picks
  among the rest. Its "keep" step only sets the order and cuts nothing; only the page fit cuts
  ([DEC-85](../product/07-decision-log.md#dec-85)).
- **Why 220 characters.** The limit was read off downloaded PDFs. Every bullet up to 228 characters
  printed on two lines. One of 244 printed on three, though the page measure counted it as two
  ([M-62](../evidence/04-metric-ledger.md#m-62)). The printed-page fit is still the backstop: it
  cuts bullets and never rewrites them ([A-18](../evidence/03-claim-index.md#a-18)).
- **One writing rule in both steps** ([A-92](../evidence/03-claim-index.md#a-92)). Keep the kind of
  work and whose it was. Keep each result as stated: achieved, intended, forecast or found in a
  test; never turn an aim into a result. Keep what each detail belongs to and caused, and each
  figure with what it measured. Write a change in words, never with arrows or symbols. This is a
  prompt instruction. No code checks it. The grouping step's merge passes the same rule to its
  writer.
- **On one Beta run's inputs**, the finished-line draft gave the same 20 bullets in the same order
  on the same 40 printed lines, with 3 writer calls where there had been 6
  ([M-63](../evidence/04-metric-ledger.md#m-63)).

**Owner:** *"Improve résumé writing to match the manually edited review …"*; *"figure it out ... can
not exceed the current time ... can not cost any more"* (my words, commit `7411d3f`;
[DEC-59](../product/07-decision-log.md#dec-59)). The standard was my own hand-edited résumé, used as
a writing standard and never as evidence. It replaced a second call that squeezed every bullet to
25 words; the commit records that the squeeze produced the shorthand and most of the meaning errors
I had fixed by hand. A constraint on any writing change: *"Neither accepting fewer bullets nor
changing their order is acceptable"* (my words, commit `ef6ef6c`;
[DEC-57](../product/07-decision-log.md#dec-57)).

**Writer work is parked.** On 2026-11-10 I set a bullet standard: four checks (what the person
owned, what it enabled, evidence for both, at most 25 words in US English) and a concrete reason for
a recruiter to call ([DEC-88](../product/07-decision-log.md#dec-88)). A writer candidate built
against it improved some bullets but regressed against Live in two of three runs, so nothing
shipped and Live kept its writer ([M-110](../evidence/04-metric-ledger.md#m-110),
[DEC-89](../product/07-decision-log.md#dec-89)). The standard is used in the grouping step's merge
prompt.

## Coverage: what reaches the page

These rules came from reading real résumés that left out stories the selection had chosen.

- **A chosen story is always written** ([A-11](../evidence/03-claim-index.md#a-11)). The selector
  used to pick among every story, and on a test run it left out 6 of one long role's 21 winning
  stories; its keep step cut two requirements' only bullets. Since 2026-11-05 it is asked only about
  the rest, and the keep step only orders. On the same job the next run answered 49 requirements
  against Live's 44, with 24 bullets against 21 ([M-102](../evidence/04-metric-ledger.md#m-102)).
  **Owner:** *"step 1 can't drop a story that won a requirement"*; *"Preserve coverage when cutting.
  Keep the two-page limit."* ([DEC-85](../product/07-decision-log.md#dec-85)).
- **The ranking orders the page** ([A-125](../evidence/03-claim-index.md#a-125)). The selector reads
  the requirements most important first, in the posting's own Required and Nice-to-have groups.
  Bullets are stored chosen first, then related, then the fill-ins that use spare room, each in the
  order of the requirement they answer. Before 2026-12-11 a fill-in carried the rank of the
  requirement it was second choice for and could stand above a chosen story: on ten postings, 15
  chosen stories were cut while 53 fill-ins printed ([M-104](../evidence/04-metric-ledger.md#m-104)).
  Years-of-experience lines no longer order anything; the role dates show them
  ([DEC-92](../product/07-decision-log.md#dec-92)).
- **Related evidence** ([K-44](../evidence/03-claim-index.md#k-44),
  [DEC-111](../product/07-decision-log.md#dec-111)). For a requirement the main selection chose no
  story for, a separate broad selection asks Jev whether a hiring manager would count each printable
  story as transferable experience. The top 8 at 0.5 or over are written, marked related, and never
  counted as answering the requirement. The main selection is untouched. On the first press it
  added 372–558 Jev readings and took selection from about 1 s to 15–21 s; on one job all 12
  related bullets written were cut for the page ([M-114](../evidence/04-metric-ledger.md#m-114)).
  The page fit takes related bullets after the fill-ins and before chosen ones.
- **A new résumé keeps the readers' must-haves and the person's bullets**
  ([A-138](../evidence/03-claim-index.md#a-138), [DEC-128](../product/07-decision-log.md#dec-128)).
  Write a new résumé puts the pieces for each must-have of the job's newest reading into the
  writer's material, and carries each bullet the person added with Use it, in their own words.
  After the run a receipt lists each must-have left with no bullet; it only reports. **Limit:** the
  plain page fit cuts a must-have's last bullet and a carried bullet last, but the grouped fit, which
  every résumé with a long role uses, does not know about them
  ([D-69](../evidence/05-discrepancies.md#d-69)). Status Limited.
- **Retired stories stay out** ([A-94](../evidence/03-claim-index.md#a-94)). Selection never chose a
  retired story, but until 2026-12-14 the alternates that fill spare room were not checked: for one
  job, 8 of the 24 stories given to the writer were retired
  ([M-99](../evidence/04-metric-ledger.md#m-99), [D-44](../evidence/05-discrepancies.md#d-44)).
- **Old roles.** Roles that ended more than ten years ago give nothing to the body of the résumé. A
  story from one that shows a reader's must-have can be named briefly in the professional summary
  ([K-47](../evidence/03-claim-index.md#k-47), [DEC-134](../product/07-decision-log.md#dec-134)).

## Summaries from a supported positioning

The professional summary says who the person is professionally, their strongest relevant scope, and
how their current work connects to it. It is positioned for the posting and written only from what
their stories support ([A-82](../evidence/03-claim-index.md#a-82),
[DEC-51](../product/07-decision-log.md#dec-51)).

| Step | When | Kind | Sees | Never sees | Output |
|---|---|---|---|---|---|
| 1. Needs | Started before the bullets | **Model** (planner), low reasoning | Job title, the posting text | The career record | Purpose, 3–5 central needs, the leader, the environment, the problems (schema) |
| 2. Classes | Beside the bullets | **Jev** | Each need × each unflagged, unretired story of every role that may get bullets | — | *Direct* (establishes ≥ 0.5), else *transferable* (related ≥ 0.5) |
| 3. Earlier work | Beside the bullets | **Jev** | Stories of roles that ended more than ten years ago × the readers' must-haves | — | Those it reads as establishing a must-have (≥ 0.5) ([K-47](../evidence/03-claim-index.md#k-47)) |
| 4. Plain words | Beside the bullets; after them for stories behind bullets not yet restated | **Model**, low, ten stories a call | Story text; the saved journey and role summaries | The posting, the needs, the requirements | Restatements, every fact kept, stored for reuse ([A-87](../evidence/03-claim-index.md#a-87)) |
| 5. Brief | After the bullets | **Model** (planner), low | Its own reading of the needs; the matched stories in plain words, with their roles and Jev classes; earlier work; needs with no evidence; the journey; the bullets already written | The raw posting, the requirement list | Identity, the employer's problem, pillars, operating style, throughline, current-work connection, earlier experience, planned bullet topics, areas to avoid. An assertion can cite only the matched ids (an enum); a citation is not required, and the throughline names roles. Told never to refer to the candidate by a pronoun |
| 6. Brief checks | After 5 | **Jev** | Each assertion against the original stories it cites | — | A probability per assertion, **reported only** |
| 7. Writer | After 6, beside the role writers | **Model**, low | The brief without its employer's-problem field; the word and character budget; the plain text of the cited stories; the journey and role summaries; the planned bullet topics | The posting, the requirements, the employer's problem. A runtime guard refuses the call otherwise | Three required fields: who the person is and the problems they solve; scope or capability; current work. Each opens with a capital letter (a schema pattern). Earlier work, when there is any, is woven into one sentence as a short phrase within its word limit. Each clause names the brief field and the stories it rests on |
| 8. Verify | After 7 | **Jev** + code | Each sentence against the original stories its clauses cite; also the journey, for the throughline or a clause that cites nothing | — | Supported or not, per sentence; code flags |
| 9. Place | After 8 | Code | — | — | Placed whenever there is text, whatever was found; stored `UNGROUNDED` |

Jev is asked whether the stories state or directly show what the sentence claims about the person's
work, with no more scope, ownership or result than the stories give. Code flags, and only reports: an
opening "led", "built", "created" or "deployed"; more than one sentence carrying a figure; a list of
three or more tools; job logistics; any six-word run copied from the posting; a paragraph over the
page's character cap; more than 70 words.

**The capital letter.** Told to open with the person's identity, the writer had begun with a
lowercase fragment in 7 of Live's last 17 summaries, and the editor's correction was refused for 3
of them ([M-107](../evidence/04-metric-ledger.md#m-107)). Since 2026-11-04 the answer's shape
requires the capital, so the writer cannot produce that opening.

**Earlier work.** An earlier-work phrase of 34 words once took a summary to 76 words against 70, the
only one of Beta's last 77 over ([M-108](../evidence/04-metric-ledger.md#m-108)). The brief now asks
for a short phrase, and the sentence it joins keeps its word limit.

### Placed as written, never a backup

**Owner:** *"I dont ever want the default summaries to be a backup"* (my words, commit `62d4327`;
[DEC-53](../product/07-decision-log.md#dec-53)). For thirteen minutes on Beta (`ba6f332` →
`62d4327`, 2026-10-28; both reached Live together) the positioning summary was placed only when
Jev supported every sentence and code flagged nothing; otherwise the older summary stayed. `62d4327` removed that fallback.

The review page shows labels on the summary: "not supported by your stories" (Jev below 0.5),
"not read by Jev" (Jev gave no answer), and each code flag. They show only while the text reads
exactly as written ([A-84](../evidence/03-claim-index.md#a-84)). Nothing is rewritten. The status is
Limited because placement is tested by source inspection only.

### What the summary writers see

The writers get the brief without its employer's-problem field, since 2026-10-29
([DEC-60](../product/07-decision-log.md#dec-60)). Offered as a field to rest a clause on, the
employer's need had come back as the candidate's own work. A runtime guard refuses a writer's
message that holds the first 60 characters of any requirement or posting line longer than 40
characters, and a test exercises it ([A-83](../evidence/03-claim-index.md#a-83)).

That isolation is **Limited**. The planner writes the identity "in this employer's vocabulary where
it fits", and its avoid list names what the posting asks for that the person can't show. Both reach
the writers **by design**. Short requirements are never compared by the guard. Copied wording is
flagged, not blocked.

### Role summaries

Each role with bullets gets a short summary under its title: what the person owned, what it did for
the people it served, and how far their ownership reached. It does not repeat the bullets' results
([A-85](../evidence/03-claim-index.md#a-85), [DEC-52](../product/07-decision-log.md#dec-52)).

- **Inputs.** The role's title and employer (no dates), its saved summary, the brief's pillars that
  rest on its stories, the stories behind its bullets in plain words, and its bullets (so it does
  not repeat them). Never the posting (same guard), the needs or other roles' stories.
- **Shape.** Code sets the sentence count from the bullet count: one for 1–2 bullets, two for 3–9,
  three for 10 or more. Each sentence cites the role's stories by enum. On Claude the count is said
  in the schema's description and held by code: an answer with the wrong count is refused, and that
  role is left for the red button ([P-42](../evidence/03-claim-index.md#p-42)). Each sentence is
  asked for at most 15 words; they run longer ([D-71](../evidence/05-discrepancies.md#d-71)).
- **Voice.** The role writer is told "Do not write in the first person.", the bullet writer's own
  line, and the brief is told never to refer to the candidate by a pronoun. On recorded requests
  of one long role, role summaries in the first person went from 5 of 18 to 0 of 15, while
  sentences grew from 16.4 to 16.9 words ([M-106](../evidence/04-metric-ledger.md#m-106)). These are
  prompt instructions; the first-person check reports any slip
  ([A-137](../evidence/03-claim-index.md#a-137)).
- **Checks.** Jev reads each sentence against the stories it cites and the role's saved summary.
  Code flags a wrong count, more than 15 words, figures not in its stories, and tool lists.
- **Failure.** Every role writer runs at once, beside the professional writer, each reading a copy of
  its policy that no other thread's database session can take down. One that fails leaves the others
  untouched; that role gets no summary, and the red button appears.

### The career journey

The planner and writers read a career journey: one paragraph for the whole career and one for each
role. No page produces it, so the first résumé build that finds none saved writes it once, beside
the bullets. One model call writes it from the person's stories, never seeing the job, and it is
saved ([A-86](../evidence/03-claim-index.md#a-86)). **Owner:** *"Write it when missing"* (my words,
commit `fd6fd3a`; [DEC-54](../product/07-decision-log.md#dec-54)). It is derived context, never
evidence.

Its limits: nothing rewrites it once it exists. It leaves out only the stories the person flagged,
not those the deterministic reading flags ([D-37](../evidence/05-discrepancies.md#d-37)). Because Jev
reads a throughline clause against it, a summary sentence can be supported by text a model wrote.

### Plain words

Before the planner and writers read the stories, a model restates them in words a hiring manager
outside the company would understand. Every fact, figure and name is kept, nothing is added, and
internal mechanism names are replaced by what the work does. Ten stories go to a call, and all calls
run at once. Jev always reads the originals. Restatements are stored, keyed by a hash of the words
and a hash of the instruction, so a later résumé reuses them; changed words or a changed instruction
make a new key ([A-87](../evidence/03-claim-index.md#a-87)). They are not shown to the person, and
an error in one reaches the planner and the writers.

### Speed route, reasoning and retries

- **Beside the bullets** ([A-88](../evidence/03-claim-index.md#a-88),
  [DEC-55](../product/07-decision-log.md#dec-55)). The needs call, the career journey when missing,
  Jev's classes and the plain words start in their own threads while every role's bullets are
  written. After the bullets come the remaining plain words, the brief, the brief checks, the
  professional writer and every role writer at once, then verification. Competencies are written
  while the summaries finish, and enrichment waits for them. Each thread is handed its inputs when
  it starts: a name re-bound later had once left a Beta résumé with no summary at all.
- **Low reasoning** for the summary planner and writers. Picks, bullets, competencies, the editor
  and the readers keep theirs. On one Beta posting, on gpt-5-mini, the summaries took 86 s at low
  reasoning, against 148 s and 174 s at medium, with about the same Jev support
  ([M-61](../evidence/04-metric-ledger.md#m-61)).
- **Model.** The summary stages and the career journey have no row in the governed model
  assignments, so they run on the application's default model: Claude Sonnet 5.5 since 2026-12-11,
  a host setting ([P-40](../evidence/03-claim-index.md#p-40)). On the first Live résumé on Sonnet,
  the five summary calls ran in parallel with no prompt-cache reads and were more than half the
  run's cost ([M-115](../evidence/04-metric-ledger.md#m-115),
  [D-59](../evidence/05-discrepancies.md#d-59)).
- **What it did not deliver.** I asked for résumés in half the time and at half the cost. On Live
  the time per résumé did not halve ([Measured behavior](#measured-behavior)).
- **Retries** ([A-89](../evidence/03-claim-index.md#a-89)). A summary call that failed on the
  provider's side (a dropped connection, a time-out, a rate limit, or a 500, 502, 503 or 504 server
  error) is made again, up to three tries in all. An answer that did not fit or did not parse is not
  asked again. A failed Jev read is also made again, up to three tries; a rate limit is left to the
  Jev client, which waits. A sentence Jev could not read is labeled "not read by Jev",
  never "unsupported".
- **The page's character cap.** The professional summary is written to the page's own character
  cap (the writing policy's executive-summary limit), as characters and words, so the page never
  has to cut a sentence from it. Before this, a summary of 538 characters met a 520-character cap
  and the page dropped its third sentence ([M-65](../evidence/04-metric-ledger.md#m-65)). Code flags
  a paragraph over the cap ([A-84](../evidence/03-claim-index.md#a-84)).

### The red button for a missing summary

If a résumé came out without its professional summary, or without a role's, its newest review shows
a **red** button in the résumé, where that summary belongs
([A-90](../evidence/03-claim-index.md#a-90), [DEC-56](../product/07-decision-log.md#dec-56)).
**Owner:** *"rewrite just the missing summary for the resume"*; *"the button to be in the resume
where the missing summary is at. And for the button to be RED"* (my words, commit `caa6460`).

- Pressing it starts background work. It reuses the build's own brief when the build reached one;
  otherwise the needs and a brief are written now. Only the cited stories not yet in plain words
  are restated. One writer call writes the summary, followed by the same Jev and code checks. A
  bullet the person reworded is read with the story its new words describe
  ([K-45](../evidence/03-claim-index.md#k-45)).
- Nothing else changes, and the résumé is not read again.
- It is a person-pressed retry of a stage that produced nothing, on the same inputs. It is not a
  quality repair, it does not follow a review, and it makes no writer → reviewer loop.
- The same test of what is missing feeds the "a summary under every role" check
  ([A-137](../evidence/03-claim-index.md#a-137)).
- The status is Limited: the button, its route and the change to Fix are tested by template or
  source inspection, and there is no route test.

## Subheadings in long roles

Every résumé run since 2026-12-09 groups each role of five or more bullets under subheadings named
for what the posting asks ([A-99](../evidence/03-claim-index.md#a-99),
[DEC-87](../product/07-decision-log.md#dec-87), [DEC-106](../product/07-decision-log.md#dec-106)).
It runs after the bullets and summaries are written and before the editor, in ten steps:

1. Claude Haiku labels each bullet's type of action.
2. Jev reads every pair of a role's labels ("same type of action?"); the most alike join until five
   groups are left.
3. Haiku writes a three-to-four-word subheading per group from all of its labels.
4. Haiku splits a section of more than four bullets when its subheading is too broad.
5. Haiku combines sections that truly fit together by theme, never just to make fewer.
6. Haiku flags bullets in a section that would read as one if condensed.
7. Jev reads every bullet and subheading against the posting's requirement lines, as the recruiter
   and as the hiring manager would, and they are ordered by importance; the frozen requirement ranking leads
   ([A-125](../evidence/03-claim-index.md#a-125)).
8. Haiku writes each flagged set as one bullet, from its stories, under the bullet writer's rule and
   my four-check standard. Code keeps it only when every figure is in the stories and it has at most
   27 words; otherwise the bullets stay.
9. Jev reads each new bullet's importance.
10. The page fit, after the editor, takes the least important bullets off until the downloaded PDF
    fits ([below](#the-printed-page-after-the-editor)).

Before the fit, a last Haiku pass regroups any role with a section outside three or four bullets;
code keeps its answer only when every bullet is placed once. A role that ends with fewer than five
bullets carries no subheadings.

**Direct evidence dominates a merge** ([K-43](../evidence/03-claim-index.md#k-43),
[DEC-110](../product/07-decision-log.md#dec-110)). When a set holds a story selection chose as
direct evidence, that story leads, the combined line takes its bullet's place, and the line is kept
only where Jev reads it as still stating that bullet (0.5) and as adding something from the others.
On 19 such merges written twice, the old instructions made 29 of 38 and 20 of those dropped the
direct story; with the rule, 5 of 38 were made and none dropped it
([M-97](../evidence/04-metric-ledger.md#m-97)). Jev's margins were thin, and in 2 of the 5 kept lines
detail was attached in a way neither story states. The person's own bullets are never merged.

**What the person sees.** There is no opt-in and no Remove. A résumé written before 2026-12-09
without subheadings has a "Group long roles under subheadings" button, which runs the same steps
over it. On one written résumé the ten steps made 7 headings and combined 4 pairs (a fifth was
refused at 28 words), and it printed on two pages ([M-103](../evidence/04-metric-ledger.md#m-103)).

**How it got here.** Subheadings began on 2026-10-30 as an opt-in box on Write, one model call per
role, then a button on a written résumé, and a Remove button. On 2026-11-10 I asked for headings
named for what a recruiter looks for, a page cut by lowest value to two real pages that never takes
the headings off, and the ten steps on Live, on Haiku: *"I want this to be the mechanism on live
following the grouping rule as is today"*; *"it should never take the headings off, it should take
the lowest bullets off"* ([DEC-87](../product/07-decision-log.md#dec-87)). On 2026-12-09 every run
began grouping, and the box and Remove went
([DEC-106](../product/07-decision-log.md#dec-106)).

**Two standing rules set aside, knowingly.** Haiku decides groupings, splits, combinations and
merges, where the project rule gives ranking and deciding to Jev
([D-10](../evidence/05-discrepancies.md#d-10)). Step 8 writes after the writer, a second writing
stage the "one writer pass, one editor pass" rule does not allow
([D-09](../evidence/05-discrepancies.md#d-09)). I set both against the rules on 2026-11-10; the
module records it. Merged lines get no relation or agency check
([D-08](../evidence/05-discrepancies.md#d-08)), and a merge with no direct story is checked only
for figures and length. The step's own description in background work and its context declaration
still describe the one-call design ([D-48](../evidence/05-discrepancies.md#d-48)).

## The editor, the printed page and the checks

### One editor pass

The editor reads every line of the written résumé once, as its last writing step
([A-16](../evidence/03-claim-index.md#a-16)). Before it reports an error, it lists each phrase it
considered and how that phrase could read as correct. Both of its readings (the read and the verify)
answer in a fixed shape. Every correction passes a code gate (no new figure or name, no negation
change, at most 6 words) and a verify read, and is kept as an overlay on the written text.

When the default model changed to Claude Sonnet 5.5, 9 of the first 24 editor readings on Beta came
back as JSON the app could not read, and those résumés went without an editor; the two calls now
have a schema. Listing what it considered first took false flags on seven known-correct lines from
8 of 21 to 0 of 21, while real errors caught went from 15 of 18 to 14 of 18
([M-100](../evidence/04-metric-ledger.md#m-100)). Jev's "repeats" labels (a bullet that repeats a
summary sentence, weaker or stronger) are read beside the editor, so a written résumé carries them.

### The printed page, after the editor

The page is fitted in its own phase, after the editor, on the corrected words the person downloads,
laid out as the exported PDF ([A-18](../evidence/03-claim-index.md#a-18),
[DEC-127](../product/07-decision-log.md#dec-127)). Until 2026-12-14 the fit ran first, and one
correction that lengthened a line on a full page pushed the education section onto a third page,
which the editor only reported. **Owner:** *"Page count is a requirement"*. After the change, three
of three test résumés printed on two pages ([M-109](../evidence/04-metric-ledger.md#m-109)).

- **A résumé with subheadings** is cut by importance to the job: bullets that only fill spare room
  first, then related evidence, then chosen bullets by Jev's importance. It never takes a job's last
  bullet or the headings, and takes the last bullet for a posting's Required item only when nothing
  else can go. A role left with fewer than five bullets loses its headings, and the page is fitted
  again.
- **A résumé without subheadings** is cut by the older rule: a repeat before a requirement's last
  bullet, the readers' must-haves and the person's carried bullets last, at most 8 cuts.
- **Limit:** carried-bullet protection exists only in the second path. The grouped fit protects
  neither must-haves nor carried bullets, though the review phase's earlier estimate cut keeps a
  must-have's last bullet ([D-69](../evidence/05-discrepancies.md#d-69)).

### Checks code reads in the finished lines

Beside the page length, code reads three checks and shows them on the résumé
([A-137](../evidence/03-claim-index.md#a-137), [DEC-122](../product/07-decision-log.md#dec-122)):

- no first person (I, me, my, we, our) in a line Career Navigator wrote; a "My" or "me" inside a
  name is not counted, and "us" is not read;
- a summary under every role, when the positioning tool writes them;
- the editor's reading finished.

Each only reports; nothing is changed. Over 4,976 stored lines on Beta, the first-person check found
every real one and none of 13 lines it would otherwise have flagged wrongly; it was calibrated on
those same lines ([M-105](../evidence/04-metric-ledger.md#m-105)).

## Readers on press

A written résumé opens at once ([A-136](../evidence/03-claim-index.md#a-136),
[DEC-79](../product/07-decision-log.md#dec-79)). **Owner:** *"show the resume as soon as its
written"*; *"… its a button you press after the resume is done being written"*.

- **The press.** "Get the recruiter and hiring manager assessment" opens a new review row, so the
  readers read the person's edits, and the editor's reading from the build is carried onto it,
  never made again. What's Next follows the readers.
- **Until then** the résumé is "written": it counts as written everywhere, its gaps are the
  assessment's, and the Prepare and review pages say the assessment hasn't been done and offer the
  button. They never read an unread résumé as a no.
- **The readers** ([A-15](../evidence/03-claim-index.md#a-15)) are two model seats, recruiter and
  hiring manager. They read the finished page against the requirements, never the career record or
  each other, one row per requirement, and report. Each makes a call worded as a likelihood, with a
  checklist of its must-haves ([A-130](../evidence/03-claim-index.md#a-130)); a reader's must-haves
  are fixed at its first decided reading of the job ([A-131](../evidence/03-claim-index.md#a-131)).
- **What it saved.** Before the change the readers and What's Next took 83–155 s of each 164–304 s
  run ([M-113](../evidence/04-metric-ledger.md#m-113)); a run now ends without them.
- **Limits.** Since 2026-12-11 the readers run on Claude Sonnet 5.5, so their verdicts before and
  after that date come from different models ([D-51](../evidence/05-discrepancies.md#d-51)). Fix's
  re-review still runs both readers and a fresh editor reading, whether or not the person asked for
  the readers ([D-70](../evidence/05-discrepancies.md#d-70)).

## On the review page

- **Line numbers.** Every résumé line shows its number. A finding's "Line N" link scrolls to the
  line and marks the words it quotes ([A-96](../evidence/03-claim-index.md#a-96); template-string
  tests only).
- **What it was written for** ([A-139](../evidence/03-claim-index.md#a-139),
  [DEC-92](../product/07-decision-log.md#dec-92)). Beside the résumé: the job summary read at
  assessment, then the posting's requirements in their groups and order, each with the résumé lines
  chosen to answer it or "Not answered on the résumé". Related evidence is listed apart and not
  counted.
- **Citations follow a line's words** ([A-93](../evidence/03-claim-index.md#a-93),
  [DEC-61](../product/07-decision-log.md#dec-61)):
  - an unchanged line keeps its citations, wherever it moved;
  - a removed line is cited for nothing;
  - a reworded line, or one the review never read, is cited only for the requirements Jev reads its
    new words as showing (establishes or related ≥ 0.5);
  - a "repeats" label goes when either of its two lines changes.

  Jev's readings are cached on a session of their own that commits, so a page that only reads
  still keeps them. Before that, one review with every line reworded asked Jev about 1,100
  (requirement, line) pairs on every view and took 60–130 s per view
  ([M-66](../evidence/04-metric-ledger.md#m-66)). A reworded line is credited on one Jev bar
  (establishes or related); the readers never re-read it.
- **Person edits** ([A-19](../evidence/03-claim-index.md#a-19)). The person can reword, remove and
  reorder lines. Their edits are applied first, in the one place every view reads. **Saving starts
  no review:** manual edits are the person's decision. A reworded bullet stays linked to its story
  while Jev reads its words as that story's work, and follows another of the role's stories whose
  words were moved in ([K-45](../evidence/03-claim-index.md#k-45)). On 29 real edits on Beta, Jev's
  link was right for 23 against 15 for the old link ([M-98](../evidence/04-metric-ledger.md#m-98)).
- **Fix, narrower** ([A-17](../evidence/03-claim-index.md#a-17)). On a résumé whose summaries the
  positioning tool wrote, Fix repairs flagged lines only; a missing summary comes from the red
  button. On a résumé built before 2026-10-28, Fix still rewrites a refused summary with the older
  summary writer. Fix is catch-and-repair by design: a model rewrite, a code gate (numbers, new
  words, relation, agency), then the readers and the editor again, at most twice.
- **A bullet from Navi** ([A-133](../evidence/03-claim-index.md#a-133),
  [DEC-123](../product/07-decision-log.md#dec-123)). In the job's chat Navi can draft one bullet from
  a piece of the record for something a reader needs. Use it saves it as the person's own edit; a
  replacement is offered only when the bullet would run the résumé past its page limit. These
  bullets pass through neither the writer nor the editor; code reports an unstated figure or a
  length over 220 characters beside the draft ([D-64](../evidence/05-discrepancies.md#d-64)). An
  optional requirement marked "OK to cut" only lets its bullets give way to such a bullet
  ([A-130](../evidence/03-claim-index.md#a-130)).
- **On Apply** ([A-140](../evidence/03-claim-index.md#a-140)). The résumé is a small preview of the
  formatted document on the Apply tab's card, opened full screen to edit, review, print or export,
  with Write a new résumé beside it. It stays on the card while a new one is written or read.
- **One draft service** ([A-161](../evidence/03-claim-index.md#a-161),
  [DEC-95](../product/07-decision-log.md#dec-95)). The Write press and two tool functions start a
  draft the same way; the ChatGPT connection serves no draft tool.

## Exactly how requirement text is withheld

**From the bullet writer** ([A-12](../evidence/03-claim-index.md#a-12)):
1. Code builds every bullet-writer prompt from story text, the writer's own draft and policy text.
   Must-have pieces and related stories arrive as stories, not as requirement text.
2. The selector's reply is parsed into integers, so nothing it writes reaches the writer.
3. A unit test asserts that no writer prompt contains the requirements.

**From the summary writers** ([A-83](../evidence/03-claim-index.md#a-83)):
1. Code builds their prompts from the brief without its employer's-problem field, the stories in
   plain words, the journey and the role summaries.
2. A runtime guard refuses a prompt holding the opening of any requirement or long posting line,
   and a test exercises it.
3. Code flags any six-word run copied from the posting.

**From the grouping step's writer:** its merge prompt holds the stories and their current bullets,
with a direct-evidence story marked; never the requirements or the posting. Only Jev reads the
requirement lines in that step, to rank importance.

**The limits of that enforcement:**
- The bullet writer's runtime guard is a **substring check**. It catches the requirements heading or
  the whole block, not one requirement's wording, and no test exercises the guard itself.
- The bullet writer's declared "forbidden inputs" (requirements, posting) are documentation in this
  flow. The check that would enforce them is not called
  ([D-07](../evidence/05-discrepancies.md#d-07)).
- The summary guard compares only the first 60 characters of lines longer than 40 characters.
- **The posting reaches the summaries through the brief, by design.** The planner read the posting
  and writes in its vocabulary where it fits.
- Requirement wording can still enter **through the evidence**. The gap chat drafts stories with the
  requirement in view, and the person saves them; Navi's bullets are drafted in that chat. The chat
  policy tells the model not to borrow the posting's words; that is a prompt rule, not a code check.

**Where the posting's words reach:**

| Text | Reaches | Never reaches |
|---|---|---|
| The raw posting | The summary planner (needs); code's check for copied wording | Any writer, the editor, Fix |
| The requirement list | The selector (pick and order); the readers, on press; Jev at selection ties, for related evidence and for importance in the grouping step; the must-have pins (by id) | Any writer, the grouping step's Haiku calls, the editor, Fix |
| The planner's needs | Jev's classes; the brief | Any writer directly |
| The brief (without the employer's problem) | The summary writers | The bullet writer, the grouping step, the editor, Fix |

## Why this design

| Alternative | What happened |
|---|---|
| Writer sees requirements, checks catch overreach (older flow) | Copied posting phrases had to be detected and dropped: 52 of 265 bullets on Beta, nearly all one test account, and 2 of 220 on Live ([M-43](../evidence/04-metric-ledger.md#m-43)). Relation and agency checks refused lines after the fact. Grounding took two thirds of a 14-minute run ([A-20](../evidence/03-claim-index.md#a-20), [M-35](../evidence/04-metric-ledger.md#m-35)) |
| Automatic repair after review | Shipped and removed the same day: it was catch-and-repair ([Product 02 §3](../product/02-principles.md#3-defects-are-fixed-at-their-source-never-papered-over)) |
| Content-plan branch: labeled story parts, evidence-isolated writing | Built on a branch (12 commits), superseded before deployment |
| **Recruiter-selects (chosen, for bullets)** | I did by hand what I wanted the system to do, and it beat every engineered variant. My instruction: do exactly that, and never pass the writer the recruiter's text about what to write |
| A selector free to drop chosen stories, and a keep step that cut drafts (to 2026-11-05) | Left out winning stories and cut requirements' only bullets. Chosen stories are now written without asking and the keep step only orders ([DEC-85](../product/07-decision-log.md#dec-85), [M-102](../evidence/04-metric-ledger.md#m-102)) |
| A second call squeezing every bullet to 25 words (to 2026-10-29) | The squeeze produced shorthand and most of the meaning errors I fixed by hand. Replaced by drafting the finished line ([DEC-59](../product/07-decision-log.md#dec-59)) |
| Polish: each bullet returned tightened and polished (Beta, 2026-10-29) | Changed the meaning of 6 of 23 bullets at low reasoning and 8 at medium, different ones each time, and flagged none. Closed the same day ([A-97](../evidence/03-claim-index.md#a-97), [M-64](../evidence/04-metric-ledger.md#m-64), [DEC-58](../product/07-decision-log.md#dec-58)) |
| A writer that sees the requirements, on Claude Haiku at medium effort (2026-11-10) | Better on some bullets, worse than Live in two of three runs; parked ([M-110](../evidence/04-metric-ledger.md#m-110), [DEC-89](../product/07-decision-log.md#dec-89)) |
| Subheadings as an opt-in, one call per role (2026-10-30 → 11-10) | Replaced by the ten steps on every run ([DEC-87](../product/07-decision-log.md#dec-87), [DEC-106](../product/07-decision-log.md#dec-106)) |
| Merges written from any flagged set (to 2026-12-11) | Merged lines dropped the direct-evidence story; direct evidence now dominates ([DEC-110](../product/07-decision-log.md#dec-110), [M-97](../evidence/04-metric-ledger.md#m-97)) |
| The page fitted before the editor (to 2026-12-14) | A correction could push the page onto a third sheet; fitted after it ([DEC-127](../product/07-decision-log.md#dec-127)) |
| Readers in every build (to 2026-11-01) | Most of a run's time went to a reading the person might not want; on press ([DEC-79](../product/07-decision-log.md#dec-79)) |
| Summaries by the selector and writer in the same four steps as bullets (Live to 2026-10-28) | Replaced by the positioning summaries ([A-101](../evidence/03-claim-index.md#a-101)) |
| A summary tool: Jev selects each role's stories, two seats pick by number, one sentence per story (2026-10-28) | Replaced the same day by the positioning summaries ([A-101](../evidence/03-claim-index.md#a-101)) |
| Positioning summary placed only when every check passed, else the older summary (2026-10-28) | **Owner:** never a backup. What Jev and code find is shown instead ([DEC-53](../product/07-decision-log.md#dec-53)) |
| The employer's problem offered to the summary writer as a field to cite | It came back as the candidate's own work. Withheld from the writer since 2026-10-29 ([DEC-60](../product/07-decision-log.md#dec-60)) |

## Measured behavior

Each block below is one period. The two October Live blocks are each one system state; in the
other blocks each row comes from its own runs, named in the metric ledger. Figures from different
blocks or rows sit side by side; they are never a trend. Changes are judged against what Live did
before, gains and losses listed ([DEC-84](../product/07-decision-log.md#dec-84)).

### On Claude Sonnet 5.5 (since 2026-12-11)

| Measure | Value |
|---|---|
| The first Live résumé on Sonnet (one run) | 149 s and $0.331 in all, 0 failed calls; the five parallel summary calls were $0.18 of it ([M-115](../evidence/04-metric-ledger.md#m-115)) |
| Editor readings that could not be read, before the schema | 9 of the first 24 on Beta ([M-100](../evidence/04-metric-ledger.md#m-100)) |
| Page count after moving the fit behind the editor | 3 of 3 test résumés on two pages ([M-109](../evidence/04-metric-ledger.md#m-109)) |
| Structured-output schemas Claude accepted after the fix | 25 of 25, 5 reworded ([M-134](../evidence/04-metric-ledger.md#m-134)) |

One run is not a cost per résumé. No Live telemetry was queried for this release.

### Measured while building the November and December changes

| Measure | Value |
|---|---|
| Coverage after the coverage rules (one job) | 49 requirements answered vs 44; 24 bullets vs 21 ([M-102](../evidence/04-metric-ledger.md#m-102)) |
| Chosen stories cut while fill-ins printed (ten postings, before the fix) | 15 cut, 53 fill-ins printed ([M-104](../evidence/04-metric-ledger.md#m-104)) |
| Ten-step subheadings on one written résumé | 7 headings, 4 pairs combined, 2 pages ([M-103](../evidence/04-metric-ledger.md#m-103)) |
| Merges holding a direct-evidence story (19 merges written twice) | old instructions: 29 of 38 made, 20 dropping the direct story; with the rule: 5 of 38 made, none dropping it ([M-97](../evidence/04-metric-ledger.md#m-97)) |
| Related evidence on the first press | 372–558 more Jev readings; selection about 1 s → 15–21 s; on one job 12 related bullets written and all cut ([M-114](../evidence/04-metric-ledger.md#m-114)) |
| Bullets written and wasted (cut for the page or refused by checks), to 2026-12-12 | Live: 438 of 4,118 (10.6%), no related bullets yet; Beta: related 24 of 34 ([M-101](../evidence/04-metric-ledger.md#m-101)) |
| Readers and What's Next, before they moved onto a press | 83–155 s of each 164–304 s run ([M-113](../evidence/04-metric-ledger.md#m-113)) |
| First-person check over 4,976 stored lines | every real one found; none of 13 it would otherwise flag wrongly (calibrated on the same lines) ([M-105](../evidence/04-metric-ledger.md#m-105)) |
| Summary voice lines | first-person role summaries 5 of 18 → 0 of 15 ([M-106](../evidence/04-metric-ledger.md#m-106)) |
| Edited bullets linked to the right story | 23 of 29 vs 15 ([M-98](../evidence/04-metric-ledger.md#m-98)) |
| Retired stories reaching the writer (one job, before the fix) | 8 of 24 ([M-99](../evidence/04-metric-ledger.md#m-99)) |

Bullets written and wasted per résumé are counted on an observability page
([P-13](../evidence/03-claim-index.md#p-13)); the count changes nothing on the résumé.

### On Live after the speed route (gpt-5-mini; 17 résumés, 2026-10-30 → 10-31)

| Measure | Value |
|---|---|
| Wall clock per run | median 210 s, mean 214 s (min 165 s, max 304 s) ([M-60](../evidence/04-metric-ledger.md#m-60)) |
| Recorded cost per run (run ledger: an upper bound, [D-21](../evidence/05-discrepancies.md#d-21)) | mean $0.160, median $0.128 (min $0.103, max $0.278) ([M-60](../evidence/04-metric-ledger.md#m-60)) |
| Model cost per run that can be attributed to the run | selector $0.0130 (5.1 calls), bullet writer $0.0135 (3.8 calls), summaries $0.0222 (6.5 calls) ([M-60](../evidence/04-metric-ledger.md#m-60)) |

These runs still included the readers. Jev's reads for the summaries are not in these figures: the
classing calls carry no reference to the run. From 2026-10-25 to 10-31 every summary and
career-journey call on Live ran on gpt-5-mini ([M-68](../evidence/04-metric-ledger.md#m-68)).

I asked for half the time and half the cost. M-60 does not show the time halved. The earlier
state's median ([M-05](../evidence/04-metric-ledger.md#m-05)) is a different system state, so the
two sit side by side here and are not a trend.

### Measured on Beta while building it (October)

| Measure | Value |
|---|---|
| Summary time, low vs medium reasoning (one posting, three runs) | 86 s vs 148 s and 174 s, about the same support ([M-61](../evidence/04-metric-ledger.md#m-61)) |
| Characters that fit two printed lines (78 bullets in four downloaded résumés) | every bullet up to 228 characters printed on two lines; one of 244 printed on three ([M-62](../evidence/04-metric-ledger.md#m-62)) |
| Finished-line bullets on one run's inputs | same 20 bullets, same order, same 40 printed lines; 3 writer calls where there were 6 ([M-63](../evidence/04-metric-ledger.md#m-63)) |
| A summary over the page's cap (one run) | 538 characters against 520; the third sentence dropped ([M-65](../evidence/04-metric-ledger.md#m-65)) |
| Polish experiment (one run's 23 bullets) | meaning changed in 6 at low reasoning, 8 at medium ([M-64](../evidence/04-metric-ledger.md#m-64)) |

Two Live observations recorded in commits: before Jev's citation readings were cached on their own
session, one review asked about 1,100 (requirement, line) pairs per view, taking 60–130 s per view
([M-66](../evidence/04-metric-ledger.md#m-66)); and before the capital-letter pattern, 7 of the last
17 professional summaries opened in lowercase ([M-107](../evidence/04-metric-ledger.md#m-107)).

### The earlier state (Live, 32 résumés, 2026-10-21 → 10-24)

These figures describe the flow before the summaries were rebuilt (2026-10-28), before bullets
were drafted as finished lines (2026-10-29) and before the readers moved onto a press, on
gpt-5-mini. They are a different system state from the figures above: side by side, never a trend.

| Measure | Value |
|---|---|
| Bullets per résumé | mean 17.6, range 9–30 ([M-07](../evidence/04-metric-ledger.md#m-07)) |
| Language-model cost of the attributable stages | ≈ $0.11 per résumé ([M-03](../evidence/04-metric-ledger.md#m-03)) |
| Recorded cost per run (run ledger) | mean $0.187, median $0.198 ([M-04](../evidence/04-metric-ledger.md#m-04)) |
| Wall clock | median 207 s ([M-05](../evidence/04-metric-ledger.md#m-05)) |

**Summary length in the earlier flow.** Asked for one text "of at most N words", 73% of executive
summaries and 96% of role summaries were over the readability limit. Asked for at most three
sentences of at most 15 words (two for a role summary), 0 of 20 were
([M-17](../evidence/04-metric-ledger.md#m-17)). That was a prompt request, and it describes the
summaries superseded on 2026-10-28. Now the professional summary is three schema fields sized to the
page's character cap (flagged, not enforced), and a role summary's sentence count is held by code
on Claude.

## Residual risks

The design is **not hallucination-proof**.

**Checked now, and reported only.** None of these checks changes the page.

| What is read | By | What happens |
|---|---|---|
| Each summary sentence, against the original stories it cites | Jev ([A-84](../evidence/03-claim-index.md#a-84)) | A label on the summary; it stays as written |
| Each brief assertion, against its stories | Jev ([A-82](../evidence/03-claim-index.md#a-82)) | Recorded with the run |
| Summary wording: opener, figures, tool lists, logistics, copied posting wording, length | Code ([A-84](../evidence/03-claim-index.md#a-84)) | A label on the summary |
| First person, a summary under every role, the editor's reading finished | Code ([A-137](../evidence/03-claim-index.md#a-137)) | Pass or fail on the résumé, with the words shown |
| Each must-have with no bullet on the finished page | Code ([A-138](../evidence/03-claim-index.md#a-138)) | A receipt on the run |
| A merged line that replaces a direct-evidence bullet | Jev ([K-43](../evidence/03-claim-index.md#k-43)) | Not made unless it still states that bullet; the bullets stay |
| A reworded line | Jev ([A-93](../evidence/03-claim-index.md#a-93), [K-45](../evidence/03-claim-index.md#k-45)) | Its citations and its story follow what it now shows |
| Every requirement, against the finished page | Two reader seats, on the person's press ([A-15](../evidence/03-claim-index.md#a-15)) | Rows, calls and checklists on the review page |
| Two lines that say the same | Jev | A "repeats" label; nothing removed |

**Still unchecked, or checked only weakly:**

1. **No code compares final bullet text with the evidence.** Every bullet and summary is stored
   `UNGROUNDED`. The writer's "use only the facts in the text above" and the shared writing rule
   are prompt rules ([A-92](../evidence/03-claim-index.md#a-92),
   [K-23](../evidence/03-claim-index.md#k-23)). The editor is deliberately not shown the career
   record.
2. **Ownership inflation in bullets is not checked at build time.** For example, "supported"
   becoming "led". The relation and agency checks exist but run only inside Fix, never on merged
   lines ([D-08](../evidence/05-discrepancies.md#d-08)). Summaries get Jev's reading, which asks
   about scope, ownership and result, but it only reports.
3. **A second writing stage runs after the writer.** The grouping step's merges are written by
   Haiku after the bullets; a merge with no direct story is checked only for figures and length
   ([D-09](../evidence/05-discrepancies.md#d-09), [K-43](../evidence/03-claim-index.md#k-43)).
4. **Strong evidence can still be written weakly.** A measurement recorded in a Beta commit found
   about 1 in 6 requirements assessed *strong* came out partial or absent on the reviewed résumé
   ([M-57](../evidence/04-metric-ledger.md#m-57)). Telling the selector which story shows which
   requirement shortened résumés from 18–20 bullets to 10–13 with no reviewer gain, so it was
   reverted ([A-21](../evidence/03-claim-index.md#a-21),
   [M-18](../evidence/04-metric-ledger.md#m-18)).
5. **Must-haves are not protected on a grouped page.** The grouped fit can cut a must-have's last
   bullet or a bullet the person carried ([D-69](../evidence/05-discrepancies.md#d-69)).
6. **Conflicting figures in the record go undetected** in this flow (the check exists only in the
   older path).
7. **Some limits are requested, not enforced.** "One bullet per story" is a prompt instruction;
   since 2026-10-24 a split story is attributed correctly, but it is not prevented. The writer's
   27-word bullet ceiling is requested; code compares characters only, and a shortened bullet is not
   measured again (merged lines are held to 27 words by code). Summary word limits are requested and
   flagged, and role summaries run past them ([D-71](../evidence/05-discrepancies.md#d-71)). The
   summaries' sentence counts and the two-results limit are held by code on Claude
   ([P-42](../evidence/03-claim-index.md#p-42)).
8. **A story containing the literal word "REQUIREMENTS" would trip the bullet guard** and fail the
   run.
9. **Posting wording reaches the summaries through the brief**, by design, and the guard compares
   only line openings ([A-83](../evidence/03-claim-index.md#a-83)).
10. **Summary support can rest on derived text.** The model-written career journey and the role's
    saved summary are part of what Jev reads a sentence against. The journey is never refreshed and
    leaves out only person-flagged stories ([A-86](../evidence/03-claim-index.md#a-86),
    [D-37](../evidence/05-discrepancies.md#d-37)).
11. **A plain-words error reaches the planner and writers.** Only Jev reads the originals
    ([A-87](../evidence/03-claim-index.md#a-87)).
12. **Models select.** The planner chooses which Jev-matched stories each assertion cites, and Haiku
    decides groupings and merges ([D-10](../evidence/05-discrepancies.md#d-10)).
13. **No posting text, no summaries.** If the job holds no posting text, the planner never starts
    and the build writes no professional or role summary.
14. **Bullets outside both passes.** A summary written by the red button and a bullet Navi drafts
    are never read by the readers unless the person presses again; Navi's bullets pass through
    neither the writer nor the editor ([D-64](../evidence/05-discrepancies.md#d-64)).
15. **The reference moved.** The readers changed model on 2026-12-11; verdicts before and after are
    not one series ([D-51](../evidence/05-discrepancies.md#d-51)).
16. **The flow's own descriptions lag the code.** Module docstrings, a trace label, the capability
    registry and the grouping step's declaration still describe superseded behavior
    ([D-25](../evidence/05-discrepancies.md#d-25), [D-48](../evidence/05-discrepancies.md#d-48)),
    and some tests exercise summary code that no Live path calls
    ([D-26](../evidence/05-discrepancies.md#d-26)).

The controls that do exist are structural: the writers' inputs, story attribution by schema, the
summaries' cited-story enums, sentence counts and opening capital, the database's role boundary,
the merge rules and the editor's gate. Jev's readings, the code checks and the readers report
anything they find; they never repair it.

<a id="beta-only-and-superseded"></a>
## Removed and superseded

| Work | Where it stands | Status | Claim |
|---|---|---|---|
| Polish experiment | Tried on Beta and closed on 2026-10-29. Its commits cancel out for bullets. The summary-prompt edits from the same series reached Live ([D-38](../evidence/05-discrepancies.md#d-38)) | Experimental | [A-97](../evidence/03-claim-index.md#a-97) |
| Writing-quality measurements in the Editor verdict card | Beta only from 2026-10-29 (**Owner:** *"Its for testing resume writing changes only"*, [DEC-62](../product/07-decision-log.md#dec-62)); removed from Beta on 2026-12-14 when Beta was put on Live's code; on a branch only ([DEC-121](../product/07-decision-log.md#dec-121)) | Experimental (removed) | [A-98](../evidence/03-claim-index.md#a-98) |
| Career themes, major outcomes, evidence timeline | Beta only, kept off Live ([DEC-50](../product/07-decision-log.md#dec-50)); removed from Beta on 2026-12-14, on a branch only ([DEC-121](../product/07-decision-log.md#dec-121)) | Experimental (removed) | [A-100](../evidence/03-claim-index.md#a-100) |
| Subheadings as an opt-in on Write, one call per role, grouping by posting area, and Remove | Replaced by the ten steps on every run (`5059157`, `6e3a3e4`, `540c7a0`); the Remove function is left with no caller ([D-48](../evidence/05-discrepancies.md#d-48)) | Verified (current design) | [A-99](../evidence/03-claim-index.md#a-99) |
| Readers in every build | On the person's press since 2026-11-01 (`173274d`) | Verified (current design) | [A-136](../evidence/03-claim-index.md#a-136) |
| A keep step that cut drafts | Orders only since 2026-11-05 (`cc788d9`, `cf86fa9`) | Verified (current design) | [A-11](../evidence/03-claim-index.md#a-11) |
| Page fit before the editor | Its own phase after the editor since 2026-12-14 (`3157dac`) | Verified (current design) | [A-18](../evidence/03-claim-index.md#a-18) |
| Years-of-experience lines ordering bullets | The frozen requirement ranking (`95709c0`, `6e2600e`) | Verified (current design) | [A-125](../evidence/03-claim-index.md#a-125) |
| Four-step summaries, then the summary tool | Replaced on 2026-10-28 by the positioning summaries (`ba6f332`, `2ac4c41`) and placed as written (`62d4327`). Both code paths remain with no caller | Superseded | [A-101](../evidence/03-claim-index.md#a-101) |
| Older writer with post-hoc checks | Replaced on Live by the recruiter-selects flow (`5d50ba7`); its summary writer is still used by Fix for résumés built before 2026-10-28 | Superseded | [A-20](../evidence/03-claim-index.md#a-20) |
| Selector told story strengths | Tried on Beta and reverted 23 minutes later. Both commits cancel out in the résumé flow | Experimental, reverted | [A-21](../evidence/03-claim-index.md#a-21) |

## Capability status

| Capability | Status | Claim |
|---|---|---|
| Recruiter-selects flow, for bullets; chosen and related stories written; keep step orders only | Verified | [A-11](../evidence/03-claim-index.md#a-11) |
| Bullet writer withheld from requirements | Limited (unit test + substring guard; declared check not executed) | [A-12](../evidence/03-claim-index.md#a-12) |
| Bullet → story attribution by schema | Verified | [A-13](../evidence/03-claim-index.md#a-13) |
| Shared-sentence de-duplication | Limited (thresholds set on one record) | [A-14](../evidence/03-claim-index.md#a-14) |
| Readers, on the person's press; report only | Verified | [A-15](../evidence/03-claim-index.md#a-15), [A-136](../evidence/03-claim-index.md#a-136) |
| One editor pass with code gate and a considered list | Verified | [A-16](../evidence/03-claim-index.md#a-16) |
| Fix (person-pressed repair; lines only on positioning-built résumés) | Verified; catch-and-repair by design | [A-17](../evidence/03-claim-index.md#a-17) |
| Printed-page fit, after the editor | Verified (must-have protection only on the plain fit, [D-69](../evidence/05-discrepancies.md#d-69)) | [A-18](../evidence/03-claim-index.md#a-18) |
| Person edits; saving starts no review; the story follows the words | Verified | [A-19](../evidence/03-claim-index.md#a-19), [K-45](../evidence/03-claim-index.md#k-45) |
| Older writer with post-hoc checks | Superseded | [A-20](../evidence/03-claim-index.md#a-20) |
| Selector told story strengths | Experimental, reverted | [A-21](../evidence/03-claim-index.md#a-21) |
| Professional summary from a supported positioning | Verified | [A-82](../evidence/03-claim-index.md#a-82) |
| Summary writers never given the posting | Limited (the brief carries its vocabulary; the guard compares line openings) | [A-83](../evidence/03-claim-index.md#a-83) |
| Summaries placed as written, findings shown | Limited (placement tested by source inspection) | [A-84](../evidence/03-claim-index.md#a-84) |
| Role summaries | Verified | [A-85](../evidence/03-claim-index.md#a-85) |
| Career journey written when none is saved | Limited (trigger tested by source inspection; never refreshed; [D-37](../evidence/05-discrepancies.md#d-37)) | [A-86](../evidence/03-claim-index.md#a-86) |
| Plain words, kept for reuse | Verified | [A-87](../evidence/03-claim-index.md#a-87) |
| Summaries beside the bullets, at low reasoning | Limited (order tested by source inspection; timing from one Beta posting) | [A-88](../evidence/03-claim-index.md#a-88) |
| Retries on provider failures; unread is not unsupported | Verified | [A-89](../evidence/03-claim-index.md#a-89) |
| Red button for a missing summary | Limited (template and source inspection; no route test) | [A-90](../evidence/03-claim-index.md#a-90) |
| Bullets as finished lines; shortened only past 220 characters | Verified | [A-91](../evidence/03-claim-index.md#a-91) |
| One writing rule in both bullet steps | Limited (prompt only) | [A-92](../evidence/03-claim-index.md#a-92) |
| Citations follow a line's words | Verified | [A-93](../evidence/03-claim-index.md#a-93) |
| Selection skips retired stories, as chosen stories and alternates | Verified | [A-94](../evidence/03-claim-index.md#a-94) |
| An "Or" sentence stays with its requirement | Verified | [A-95](../evidence/03-claim-index.md#a-95) |
| Review page line numbers | Limited (template strings) | [A-96](../evidence/03-claim-index.md#a-96) |
| Polish experiment | Experimental, closed | [A-97](../evidence/03-claim-index.md#a-97) |
| Writing-quality measurements | Experimental (removed from Beta; on no running system) | [A-98](../evidence/03-claim-index.md#a-98) |
| Subheadings in long roles, ten steps, every run | Verified | [A-99](../evidence/03-claim-index.md#a-99) |
| Direct evidence dominates a merge | Verified | [K-43](../evidence/03-claim-index.md#k-43) |
| Related evidence for a requirement with no chosen story | Verified | [K-44](../evidence/03-claim-index.md#k-44) |
| The requirement ranking orders the résumé | Verified | [A-125](../evidence/03-claim-index.md#a-125) |
| Résumé opens when written; readers on press | Verified | [A-136](../evidence/03-claim-index.md#a-136) |
| Three checks in the finished lines | Verified | [A-137](../evidence/03-claim-index.md#a-137) |
| A new résumé keeps must-haves and the person's bullets | Limited (two targeted tests; not protected on the grouped fit) | [A-138](../evidence/03-claim-index.md#a-138) |
| What the résumé was written for | Verified | [A-139](../evidence/03-claim-index.md#a-139) |
| Navi's bullets, used by the person | Verified (code); Limited (writing quality) | [A-133](../evidence/03-claim-index.md#a-133) |
| The résumé on Apply's card | Verified | [A-140](../evidence/03-claim-index.md#a-140) |
| One draft service for every caller | Verified | [A-161](../evidence/03-claim-index.md#a-161) |
| Claude Sonnet 5.5 as the résumé's model | Limited (host setting) | [P-40](../evidence/03-claim-index.md#p-40) |
| Claude schemas, limits held by code | Verified | [P-42](../evidence/03-claim-index.md#p-42) |
| Career themes, major outcomes, evidence timeline | Experimental (removed from Beta; on no running system) | [A-100](../evidence/03-claim-index.md#a-100) |
| Four-step summaries and the summary tool | Superseded | [A-101](../evidence/03-claim-index.md#a-101) |
| Clause-level grounding on Live | Not run on Live: Verified (K-23); the grounding path Superseded (K-24) | [K-23](../evidence/03-claim-index.md#k-23), [K-24](../evidence/03-claim-index.md#k-24) |
