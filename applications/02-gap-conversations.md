# Applications 02 — Gap conversations

*Applications 6.0 · describes Live `e900315` (2026-12-21) · case study: [05](../case-studies/05-gap-conversations-that-produce-evidence.md)*

**The question this answers:** when a job exposes a gap, how does the system help the person supply
real evidence for it, without putting words in their mouth?

## The shape of a conversation

A gap conversation is the evidence chat, **Navi**, focused on one opportunity, with its own thread.
It opens in the rail from the opportunity's Job Fit tab ([Applications 07](07-navi-and-career-chat.md),
[A-105](../evidence/03-claim-index.md#a-105)), or pinned to one requirement by **Review with Navi**
beside it on Job Fit ([A-126](../evidence/03-claim-index.md#a-126)). A pinned requirement travels
with every message, and its earlier conversation stays in its panel after it stops being a gap
([A-135](../evidence/03-claim-index.md#a-135)).

1. **The queue comes from the assessment, then from the readers.** Before a résumé has been read,
   the queue is gaps by impact, then optional items. Once the recruiter and hiring-manager personas
   have read it, the chat leads with what each of them needs ([below](#what-each-reader-needs),
   [A-129](../evidence/03-claim-index.md#a-129)). A line about the role, and a fact to confirm such
   as a degree, never enter it ([A-06](../evidence/03-claim-index.md#a-06)). A role that ended more
   than ten years ago never counts toward a requirement here: Navi doesn't ask about it or draft
   from it ([K-47](../evidence/03-claim-index.md#k-47)).
2. **Related gaps become one theme.**
   - Gap texts are embedded; pairs at cosine ≥ 0.35 go to Jev's "same area?" question.
   - Average-link grouping at ≥ 0.5, with no chaining.
   - On one posting, 13 related compliance requirements became 1 theme ([A-09](../evidence/03-claim-index.md#a-09),
     [M-45](../evidence/04-metric-ledger.md#m-45)).
3. **Each requirement in a theme is still tracked on its own.** A long listing line may already have
   been divided into its asks at assessment ([A-05](../evidence/03-claim-index.md#a-05)).
   Rules split each requirement into parts:
   - years (the lower end of a range);
   - named tools ("or similar" noted);
   - how they were used.

   *Code* decides each part from the person's words and the record
   ([A-10](../evidence/03-claim-index.md#a-10)). Years count only from what the person states:
   numbers, date ranges with or without months, "since 2019", or that they did it the whole time
   they held a role on their record. Then Navi writes the fact with that role's dates and doesn't
   ask again ([K-26](../evidence/03-claim-index.md#k-26)). The owner's words, when Navi kept asking:
   "you have that information in my career record, do the math"
   ([DEC-118](../product/07-decision-log.md#dec-118)).
4. **One gap at a time, one question per turn.** One governed model call (`evidence_chat`, Claude
   Haiku by the seed assignment) writes the reply. It sees the focus requirement and the evidence
   Jev says the message refers to ([A-08](../evidence/03-claim-index.md#a-08)). When Jev reads the
   message as a question about the account, what the read layer read goes to the call too
   ([A-102](../evidence/03-claim-index.md#a-102)). Every reply in a job's chat ends with "What I
   need from you": the one question, or what to press, set apart at the bottom. A result ("what
   changed because of it?") is asked only when the requirement needs one. Navi's question names the
   piece of the record it is about, and Navi names the role of any piece it cites
   ([A-135](../evidence/03-claim-index.md#a-135), [K-46](../evidence/03-claim-index.md#k-46)).
5. **Code decides when to stop**:
   - the person stops;
   - nothing is open;
   - the next question would repeat an earlier one (embedding ≥ 0.9);
   - or Jev reads the working draft as establishing every requirement.

   "Stopping is never saving." A gap left as it stands closes on its own reply; the next gap opens
   only when the person says so ([A-08](../evidence/03-claim-index.md#a-08),
   [DEC-137](../product/07-decision-log.md#dec-137)).
6. **One piece for one piece of work.** Before Navi drafts, Jev reads what the person is telling
   against their record for the same work. When it finds it, the draft is that piece with the new
   facts added, every word kept ([K-38](../evidence/03-claim-index.md#k-38)). While every fact of an
   answer came from questions about one piece, the draft is that piece with the answer added
   ([K-46](../evidence/03-claim-index.md#k-46)). Before offering a new piece tied to nothing, Navi
   asks whether it is part of the nearest piece on the record
   ([K-40](../evidence/03-claim-index.md#k-40)). When a piece names no project, Navi asks which
   project it was part of, and "I don't remember" is kept as a placeholder
   ([K-35](../evidence/03-claim-index.md#k-35), [DEC-138](../product/07-decision-log.md#dec-138)).
7. **One consolidated proposal.** It is either an addition or a fuller story that replaces an older
   one. Facts the person gave are accounted for by code: in the draft, deliberately left out, or
   flagged as missing ([K-25](../evidence/03-claim-index.md#k-25)). A correction shows the piece once,
   as tracked changes ([K-15](../evidence/03-claim-index.md#k-15)).
8. **The person saves it to a role they confirm.** The chat's guess is preselected and marked, and
   can be changed. The person can edit the draft first, and their words are what is saved. The save
   card shows the role, the project and when it ran, each marked "Not established" when unknown,
   with a way to set it ([K-13](../evidence/03-claim-index.md#k-13)). **Search my record for this**
   reads the five closest pieces of the whole record and shows, for each, Jev's reading of whether
   it already says this, as a percent match ([K-42](../evidence/03-claim-index.md#k-42),
   [DEC-135](../product/07-decision-log.md#dec-135)). It reads only those five, so it proves less
   than "it isn't there" ([D-66](../evidence/05-discrepancies.md#d-66)).
9. **The Save goes straight to the job.** Jev reads the saved story once for that requirement, as
   the assessment reads a contender. Code makes it the chosen story if it reads stronger, otherwise
   an alternate, and keeps the assessment current when that is the only change. There is no new
   assessment and no language-model call ([A-81](../evidence/03-claim-index.md#a-81)). The piece is
   then on the record for each requirement that reading found shown, so Navi offers its bullet next
   ([A-132](../evidence/03-claim-index.md#a-132), [below](#navis-bullets)).
10. **A limit becomes a Growth area.** When the person says they haven't done something, the chat
    offers *Add to Growth* **on that turn, once**. It never offers again on a later turn, nor for
    something already listed for the same requirement ([A-108](../evidence/03-claim-index.md#a-108)).
    The offer is its own card, first under the reply, never inside the evidence card
    ([DEC-139](../product/07-decision-log.md#dec-139)). Adding stays the person's own press. A
    Growth area is never evidence ([K-28](../evidence/03-claim-index.md#k-28)). What happens next is
    [below](#from-a-limit-to-a-plan-growth-action-plans).

**Owner:** "I want the evidence I updated from the gap to go straight to the job without having to
do a new charted course ... a deterministic thing" (`3e1992d`, 2026-10-27,
[DEC-45](../product/07-decision-log.md#dec-45)).

**The ledger.** One record, rebuilt from the turns each time, drives the counter ("Gap 3 of 7 · 2
reviewed · 4 after this"), the gap list and what the model is told. It was built because the model's
own count contradicted the page. It counts themes, and the gap list says where each gap stands now.
After a Save the chat says how many gaps are still open and, when it differs, how many are still to
talk through ("3 gaps still open; 2 still to talk through"). "The last gap" is said only by the save
that closed it ([A-08](../evidence/03-claim-index.md#a-08)).

**A gap reviewed to an end is finished.** Code reads from the turns, and from the Growth list,
whether the person accepted a gap as it stands or saved a story for it in that review. Either way it
is no longer one to review, and the job can read Ready to apply. Its fit doesn't change: a missing
requirement stays missing, and Job Fit tags it Accepted or Reviewed
([A-127](../evidence/03-claim-index.md#a-127), [DEC-105](../product/07-decision-log.md#dec-105)).
The owner's words: "it can remain as missing evidence but it should be ready to apply".

**When they ask about their chances.** Navi gives a view; it used to refuse. Code puts where the
person stands for the job into the call: the counts, each reader's call, what they accepted, and
every requirement the record shows strongly, with its role and words. The policy asks for a view in
a sentence or two, then where they're strong, what to lead with in a conversation and how to improve
their odds. Never a percentage or a promise ([A-134](../evidence/03-claim-index.md#a-134),
[DEC-104](../product/07-decision-log.md#dec-104)). The owner's words: "I at least want Navi to state
where the strengths are at and what should be positioned in a conversation or how to increase the
odds."

## What each reader needs

Since 2026-12-14, once a reader has read the résumé, the review starts from what that reader's
decision turns on.

- **What it needs.** The top of the review, and of each reader's verdict, lists what its decision
  turns on that it read missing or partly shown. Each has where it stands, read by code: "On your
  record, not on the résumé", "A bullet for it is on the résumé" or "Not on your record yet". A
  piece Job Fit chose counts as on the record, and a bullet a reader cited is the résumé's answer.
  Degrees, years and eligibility are never one ([A-129](../evidence/03-claim-index.md#a-129)). On
  Beta, before Job Fit's piece counted, 98 of 199 needs read "not on your record" for requirements
  Job Fit reads as partly shown ([M-111](../evidence/04-metric-ledger.md#m-111)).
- **A likelihood and a checklist.** Each reader's call reads "Is likely (not) to approve you to talk
  to the hiring manager" or "… to an interview loop". Under it is a checklist of its must-haves, met
  or not. A requirement ticks as *Updated* when a bullet the person used comes from a piece read as
  showing it in full ([A-130](../evidence/03-claim-index.md#a-130),
  [A-132](../evidence/03-claim-index.md#a-132)). The owner's words: "Not is too final and for sure.
  Its more a of a liklieness check list to improve your odds"
  ([DEC-124](../product/07-decision-log.md#dec-124)).
- **Risk in words.** The share of a reader's checklist not covered gives its risk: under 25% "Low
  risk it won't approve you", 25–50% "High risk", over 50% "A stretch for it to approve you". The
  owner chose those cut-offs; they are not measured. An accepted gap counts as not covered, and is
  drawn covered and shaded, marked "Gap" ([A-130](../evidence/03-claim-index.md#a-130),
  [DEC-136](../product/07-decision-log.md#dec-136)).
- **Optional, in the readers' opinion.** Everything a reader didn't name is optional. For an optional
  requirement the résumé speaks to, the person chooses *OK to cut* or *Keep*. OK to cut only lets
  that requirement's bullets give way to one of Navi's bullets past the page limit, and takes it off
  Navi's list; nothing comes off the résumé when they choose it. The Optional list shows what was
  done for each with Navi: Updated, Gap or Evidence saved.
- **Fixed at the first reading.** Each reader's must-haves come from the first review in which it
  decided and named them; a later reading's list is kept beside it
  ([A-131](../evidence/03-claim-index.md#a-131)). On Live, 51 of 52 back-to-back readings of one job
  had named a different list ([M-112](../evidence/04-metric-ledger.md#m-112)). The owner's words:
  "That should be frozen the first time its done."

These replaced "Fix before you submit" and "Could make it stronger", which listed far more: a reader's
decision turned on 1 to 5 requirements per no, against lists of up to 19
([M-111](../evidence/04-metric-ledger.md#m-111)). The readers are model personas, not people
([D-19](../evidence/05-discrepancies.md#d-19)). Writing a new résumé puts the pieces for each
must-have into the writer's material and carries the person's bullets
([A-138](../evidence/03-claim-index.md#a-138)).

## Navi's bullets

In the job's chat, Navi drafts **one résumé bullet from a piece of the record** for a need, and the
person decides ([A-133](../evidence/03-claim-index.md#a-133),
[DEC-123](../product/07-decision-log.md#dec-123)):
- **Use it** saves the bullet as the person's own edit and ends that gap's review.
- **A piece takes one bullet.** A bullet from a piece the résumé already uses goes in place of that
  bullet.
- **The bullet comes at once.** Right after a save whose piece covers a need, the chat asks for its
  bullet ([A-132](../evidence/03-claim-index.md#a-132)). Every reply shows the standard loading bar.
- **A swap is offered only past the page limit,** and only for a bullet cited solely for requirements
  the person marked OK to cut. Jev gives an opinion on replacing: keep when the new bullet loses a
  must-have the current one shows; replace when it shows its requirement more strongly and loses
  nothing; otherwise keep. Its 0.5 line is borrowed from the story reading, not calibrated for
  bullets.
- **Checks report, never repair.** A figure the piece doesn't state, and a length over 220
  characters, are said beside the draft.

**Where it is weaker:** these bullets reach the résumé as the person's edits, outside the writer and
the editor. Code checks only figures and length, so grammar and wording rest on the person's reading
([D-64](../evidence/05-discrepancies.md#d-64)).

## Rules the conversation follows

These are written into the governed chat policy and backed by code where it matters:
- **"Direct, then stop."** Answer the question; don't pad.
- **What I need from you, last.** The action needed closes every job-chat reply, so it is easy to see
  at the bottom ([A-135](../evidence/03-claim-index.md#a-135),
  [DEC-125](../product/07-decision-log.md#dec-125)).
- **How gaps are counted.** The chat's top line, what the chat is told, the résumé page and the review
  page count related requirements as one gap. A gap whose saved story still reads light stays open
  ([A-78](../evidence/03-claim-index.md#a-78), [DEC-66](../product/07-decision-log.md#dec-66)). The
  opportunities list counts requirements instead, so one job can show two numbers
  ([D-68](../evidence/05-discrepancies.md#d-68)). "That's all" is about the requirement being asked.
  It moves on and never records the others as declined.
- **Believe it the first time.** If the person says their work was in another field, don't keep
  asking about the posting's field. The trigger: a job chat for a games product role kept asking
  about players and level caps after being told twice the product wasn't a game.
- **Never invent the missing part.** What they didn't do or can't say is a limit, not a fact.
- **Earlier conclusions keep their basis.** A previous reading is labeled as a reading
  ([K-20](../evidence/03-claim-index.md#k-20)).
- **Messages and proposals are never cut.** Up to 20,000 characters are kept whole, and pieces the
  message names exactly are shown to the model in full. The page's gap list and the bullet card do
  cut long requirement and bullet text ([D-62](../evidence/05-discrepancies.md#d-62)).

**Where counting by theme is weaker** ([D-35](../evidence/05-discrepancies.md#d-35)): pages group
gaps when they render, which can make paid embedding and Jev calls; the opportunity page does it on
every render of an assessed job, though neither of its tabs shows the count. If grouping fails, each
requirement is counted as its own gap and the failure is only logged.

## From a limit to a plan: Growth action plans

A Growth item records something the person said they haven't done. Since 2026-10-30 each item can
carry an **action plan**: an outcome that would get them evidence of it, and the small milestones
to it ([A-109](../evidence/03-claim-index.md#a-109)).

**What the person sees on Growth:**
- A card counting items **With an action plan**, **Deferred** and **Completed** (every item ever
  marked *I've done this now*).
- **Suggest action plans** asks Navi, in the background, to suggest a plan for every item without
  one. Each is shown as *Navi's suggestion*.
- For each suggestion: **Accept**, **Write my own** (replaces the outcome and clears its
  milestones) or **Defer**. Milestones can be added or deleted. A finish date and each milestone's
  date can be set or cleared; every date is optional.

**How it works:**

| Step | Who | What |
|---|---|---|
| Suggest | **Model** (`growth_plan`, Claude Haiku by the seed assignment, its own governed policy), run in the background | For up to 40 items without a plan: the area, the requirement it came from, the posting's title and company, and what the person said; plus their roles (title, employer, dates) and Career Direction goals. Its declared package forbids the record's text. The API holds the answer's shape: an outcome and milestones per item number |
| Admit | Code | A plan is kept only with an outcome and at least one milestone, for an item it was given, once. It is stored as written, beside the call that wrote it. An item without a kept plan is offered again. A failure changes nothing |
| Decide | The person (code, no call) | Accept, write their own, defer; add or delete milestones; set or clear dates |
| Navi on Growth | **Model** (`growth_chat`, Claude Haiku by the seed, its own policy) | The CN tab on Growth opens Navi on its own thread. It sees today's date, the list numbered with its states, outcomes, dates and milestones ("Milestone 3.2"), recent turns and the message, never the record's text. It returns a reply and actions by the numbers shown ([A-110](../evidence/03-claim-index.md#a-110)) |
| Resolve | Code | Each action is checked against the list as it stands. Each doable one is said in the list's own words, and each refused one with why ("“\<item>” has no plan yet: accept one or write your own first.") |
| Save | The person, then code | The actions run in order through the page's own functions. Nothing changes before Save |

**What the policy asks of a plan:**
- **An outcome gets evidence:** a certification earned, a feature shipped to a named bar, work
  published. A document on its own is no outcome, unless it is published under their name or what
  it describes ships, launches or is used.
- **Milestones are small steps** to that outcome, and no first step only lists or compares.

**Owner** (`1ea9a97`, 2026-10-30, [DEC-69](../product/07-decision-log.md#dec-69)):
- "For the growth page I want a card at the top that says how many items have an action plan,
  deferred and completed with a button that creates action plan suggestions for each growth item
  and the user accepts the item or writes their own, sets a completion date and a next step
  milestone with a date for that."
- "It has to be actionable item that gets them evidence. Like getting a certification or shipping a
  feature with a regulation bar"
- "These are going to require a model to make the suggested action items. Use haiku for it. Make it
  a policy as well"
- "The growth page chat pane needs to be able to do all of these actions too."

**A plan is never evidence** ([K-33](../evidence/03-claim-index.md#k-33)). The plan call is never
shown the record's text, and nothing that writes a résumé, an application or outreach reads a plan.
The boundary test, though, names only the Growth list's own table (which holds the plans), not the
milestones' table or the plan modules. A plan
reaches the record only the ordinary way: *I've done this now* takes the item off the list and
opens the chat with "I've now done this: \<area>. Help me add it to my record." The person tells
it, and Save writes it.

**Where it is weaker** ([A-111](../evidence/03-claim-index.md#a-111)):
- Save is all or none only because the web handler rolls back on an error. No test drives an
  action failing mid-save.
- "Their own outcome in their words, nothing added" is a policy sentence. Code stores whatever text
  the call returns. On Beta, Navi once expanded a person's own outcome into its own words; the
  policy now says their words, nothing added (`33e9233`).
- Growth calls had not run on Live by 2026-10-31 ([M-68](../evidence/04-metric-ledger.md#m-68)).
  The seed assigns them Claude Haiku, but a seed change reaches a database only when someone sets
  it; since 2026-12-11 anything unassigned runs on Claude Sonnet 5.5
  ([P-40](../evidence/03-claim-index.md#p-40)). Which model they use on Live is unverified
  ([D-27](../evidence/05-discrepancies.md#d-27)).

## Cost and speed

| Measure | Value |
|---|---|
| A chat call (Haiku, prompt-cached) | Mean $0.0033 over 108 Live calls, October 2026 ([M-21](../evidence/04-metric-ledger.md#m-21)) |
| A Navi review turn, Search my record, a test of Navi's view on the odds | About $0.003–0.004 a turn plus about 14 Jev calls; about $0.0003 a search; $0.0233 for five turns, on Beta ([M-119](../evidence/04-metric-ledger.md#m-119)) |
| Plain questions | Answered at low reasoning effort: about 45% less time on 13 replayed turns ([M-36](../evidence/04-metric-ledger.md#m-36)) |
| Changes and gap discovery | Medium effort |
| Suggest action plans | One call for 15 Growth items cost $0.0027 on Beta ([M-81](../evidence/04-metric-ledger.md#m-81)) |

## What went wrong and changed

| Observed | Stage changed |
|---|---|
| The model returned discovery fields loose, so nothing was proposed | The policy's output example now nests them; the stopping turn must carry discovery |
| The draft held only the last turn's facts | The draft accumulates; facts are accounted for by code, not by the model's list |
| A question was appended twice; facts were restated on reopen | Word-overlap check on questions; reopening doesn't refill the opening line |
| "That's all" closed every requirement in a theme | Applies only to the requirement asked |
| The chat filed an addition under its own guess of the role | The role is shown on the card to confirm or change before Save |
| A double press recorded a story twice | Save claims the turn atomically ([K-16](../evidence/03-claim-index.md#k-16)) |
| A stated limit was recorded while nothing was offered for Growth, and an item added on one turn was offered again on the next | Growth is offered on the turn it is said, once ([A-108](../evidence/03-claim-index.md#a-108)) |
| On Live, an opportunity page said 4 gaps while the chat said 2 ([M-78](../evidence/04-metric-ledger.md#m-78)): the page counted requirements, and a just-saved story still read light | The pages count themes, and a light save stays open ([A-78](../evidence/03-claim-index.md#a-78)). Since 2026-12-08 the opportunities list counts requirements again, by the owner's wording ([D-68](../evidence/05-discrepancies.md#d-68)) |
| On Beta, Growth suggested a document reviewed by someone as an outcome | The plan policy: a document alone is no outcome (`95f8b83`) |
| *2026.12.0:* Asked about the odds, Navi said it couldn't give any | The policy asks for a view, and code gives the call where the person stands ([A-134](../evidence/03-claim-index.md#a-134)) |
| *2026.12.0:* An accepted gap left the job under "requirements to review" | A gap reviewed to an end is finished ([A-127](../evidence/03-claim-index.md#a-127)) |
| *2026.12.0:* Readers said no to résumés that Job Fit's estimate judged less strictly, and their must-have lists changed with every reading ([M-112](../evidence/04-metric-ledger.md#m-112)) | The reader's own call, its checklist, fixed at its first reading ([A-07](../evidence/03-claim-index.md#a-07), [A-131](../evidence/03-claim-index.md#a-131)) |
| *2026.12.0:* After closing a gap, the reply went straight on to the next one | One gap at a time; the next opens when the person says so ([A-135](../evidence/03-claim-index.md#a-135)) |
| *2026.12.0:* Every later save said "that's the last gap" | Only the save that closed it says so ([A-08](../evidence/03-claim-index.md#a-08)) |
| *2026.12.0:* A gap answer was saved as a new piece beside the piece its question was about | The draft builds on that piece; a replay of the case passed ([K-46](../evidence/03-claim-index.md#k-46), [M-91](../evidence/04-metric-ledger.md#m-91)) |
| *2026.12.0:* Navi asked for years the record already had | The whole time in a role counts, with the role's dates ([K-26](../evidence/03-claim-index.md#k-26)) |
| *2026.12.0:* A drafted bullet took a minute with no sign of work, and Growth was mixed into the evidence card | A loading bar on every reply; Growth in its own card ([DEC-137](../product/07-decision-log.md#dec-137), [DEC-139](../product/07-decision-log.md#dec-139)) |

## Capability status

| Capability | Status | Claim |
|---|---|---|
| Guided gap discovery; code-decided stop; one gap at a time; one proposal | Verified | [A-08](../evidence/03-claim-index.md#a-08) |
| The job chat's shape: what I need from you, pinned requirement, gap standing, cards | Limited (several rules are policy text with string tests) | [A-135](../evidence/03-claim-index.md#a-135) |
| Themes | Limited (tests stub Jev; measured on 8 jobs) | [A-09](../evidence/03-claim-index.md#a-09) |
| A theme is one gap in the chat and on the résumé and review pages; a light save stays open | Verified | [A-78](../evidence/03-claim-index.md#a-78) |
| Requirement parts decided by code | Limited (one Beta replay) | [A-10](../evidence/03-claim-index.md#a-10) |
| Years only from what the person states, the whole time in a role included | Verified (the whole-role step Limited) | [K-26](../evidence/03-claim-index.md#k-26) |
| Role confirmed by the person on Save (guess preselected); draft editable | Verified | [K-13](../evidence/03-claim-index.md#k-13) |
| Same-work drafting; asking where a new piece belongs | Limited / Verified | [K-38](../evidence/03-claim-index.md#k-38), [K-40](../evidence/03-claim-index.md#k-40) |
| A piece's project asked and kept | Verified | [K-35](../evidence/03-claim-index.md#k-35) |
| Search my record for this | Verified (five closest only, D-66) | [K-42](../evidence/03-claim-index.md#k-42) |
| A gap's saved story goes straight to the job | Verified | [A-81](../evidence/03-claim-index.md#a-81) |
| A saved piece is on the record for what it showed; a used bullet ticks its requirements | Verified | [A-132](../evidence/03-claim-index.md#a-132) |
| A gap reviewed to an end is finished | Verified | [A-127](../evidence/03-claim-index.md#a-127) |
| Navi's view on the chances | Verified (the model's reply is not tested) | [A-134](../evidence/03-claim-index.md#a-134) |
| What each reader needs | Verified | [A-129](../evidence/03-claim-index.md#a-129) |
| Likelihood, checklist, risk, OK to cut | Verified (risk cut-offs chosen, not measured) | [A-130](../evidence/03-claim-index.md#a-130) |
| Must-haves fixed at the first reading | Verified | [A-131](../evidence/03-claim-index.md#a-131) |
| Navi's bullets | Verified (code); Limited (writing quality, D-64) | [A-133](../evidence/03-claim-index.md#a-133) |
| Growth offered on the turn, once | Verified | [A-108](../evidence/03-claim-index.md#a-108) |
| Growth areas kept apart | Limited (the boundary test is a text scan) | [K-28](../evidence/03-claim-index.md#k-28) |
| Growth action plans | Verified (models stubbed in tests) | [A-109](../evidence/03-claim-index.md#a-109) |
| Navi on Growth | Verified | [A-110](../evidence/03-claim-index.md#a-110) |
| All-or-none Save; their own words | Limited (handler rollback; policy only) | [A-111](../evidence/03-claim-index.md#a-111) |
| Growth plans and milestones never evidence | Limited (boundary test names the list's table, which holds the plans, not the milestones' table or plan modules) | [K-33](../evidence/03-claim-index.md#k-33) |
