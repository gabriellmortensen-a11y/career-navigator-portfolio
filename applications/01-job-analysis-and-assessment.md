# Applications 01 — Job analysis and assessment

*Applications 6.0 · describes Live `e900315` (2026-12-21) · diagram: [Architecture 03](../architecture/03-requirement-analysis-and-matching.md)*

**The question this answers:** given a job posting, what does it actually ask for, how well does
the person's evidence show it, and which shortfalls matter?

Rules read the posting, Jev answers fixed questions, embeddings retrieve, and code decides. The path
from posting to assessment makes **two kinds of language-model call, both stated exceptions I
chose**:
- a requirement line that lists several asks is read once for the asks it holds
  ([A-05](../evidence/03-claim-index.md#a-05), [DEC-47](../product/07-decision-log.md#dec-47));
- the posting is read once, on its own, for what the job is about and the order of its
  requirements ([A-124](../evidence/03-claim-index.md#a-124),
  [A-125](../evidence/03-claim-index.md#a-125), [DEC-91](../product/07-decision-log.md#dec-91)).

Nothing else on this path calls a model. The person starts an assessment with **Assess my fit**, on
the opportunity's Job Fit tab or from the opportunities list. The code and some older pages still
call it Chart My Course ([D-63](../evidence/05-discrepancies.md#d-63)). Both model steps are
assigned Claude Haiku by the seed. Since 2026-12-11 Live's default model is Claude Sonnet 5.5
([P-40](../evidence/03-claim-index.md#p-40)). Live's assignments were set by hand, and which model
these steps have run on since is not measured for this release
([D-27](../evidence/05-discrepancies.md#d-27)).

## 1. Reading the posting (rules)

- **Every content line is a candidate.** It is labeled *ask*, *about*, *logistics* or *unclear*.
  Section headings corroborate a label but don't decide it. Nothing is dropped silently
  ([A-01](../evidence/03-claim-index.md#a-01)).
- **Lines are split only at whole sentences.** Lines that a fixed-width paste broke are rejoined. A
  sentence opening with "Or" stays with the requirement it offers another way to meet; it never
  becomes a requirement of its own ([A-95](../evidence/03-claim-index.md#a-95)).
- **The title and employer of a pasted posting are read by rules.** The employer can come from the
  line after the title, a "*Name* is the …" opening, a "Title | Company" heading on the first line,
  or an "at / join / with *Name*" phrase. Since 2026-12-21 that heading is split only on "|", never
  on a dash, and the rules that read "*Name* is the …" or "with *Name*" reject a sentence opener
  ("This", "The …") and a "with *Name*," list. The trigger was real postings whose team name, a list of places or half a sentence had
  been read as the company ([A-01](../evidence/03-claim-index.md#a-01)).
- **Junk is retired, not deleted.** On a posting's first reading, Jev sets aside lines that aren't
  requirements, below 0.5. On 500 real lines from 16 postings, 143 (29%) were set aside, and all
  were junk on inspection ([M-16](../evidence/04-metric-ledger.md#m-16)). Since 2026-12-16 the
  question counts a particular duty as a requirement and a catch-all such as "other duties as
  assigned" as not one. Compared with the old question on 400 Beta lines, only the catch-alls and a
  few lines next to 0.5 moved ([M-95](../evidence/04-metric-ledger.md#m-95),
  [DEC-140](../product/07-decision-log.md#dec-140)). A line set aside is not a requirement of any
  résumé review, even one read before it was set aside. If Jev fails, every line is kept
  ([A-02](../evidence/03-claim-index.md#a-02)). Postings read before 2026-12-16 are not sifted
  again ([D-65](../evidence/05-discrepancies.md#d-65)).
- **Employer-only language is reworded by rules.** "Experience with \<the employer's internal
  product\>" becomes the product's description. The employer becomes "the company". The original is
  retired and kept. A candidate can't show experience with a product that only exists inside the
  employer, but they can show the underlying work ([A-03](../evidence/03-claim-index.md#a-03)).
- **The result is frozen with a fingerprint.** Later stages refuse to run against requirements that
  drifted. An old posting is re-read when the reader improves. Since 2026-12-18 a refused press says
  so: it is recorded as a failed run of its own, and the loading bar and the Job Fit tab say "Your
  fit couldn't be assessed: this posting's requirements were changed after it was first read.
  Assessing again won't change that; it needs fixing on our side. Nothing you've saved is lost." An
  ordinary stop still says to try again ([A-128](../evidence/03-claim-index.md#a-128)). Before that,
  the page went back to "Not assessed" with no reason.
- **Read early for a new person.** On a first course, what the fit needs from the posting alone
  (its wording, its divided lines and Jev's questions about it) is read in the background while the
  person adds their history, and the fit reuses it
  ([A-155](../evidence/03-claim-index.md#a-155)).

**A line that lists several asks** (since 2026-10-27). One posting line asked for several things in one
sentence. Read whole against single sentences, no story could show it, so the job kept it light while
the gap chat established two of its parts. I chose "one small call" over rules for this (my words,
`a41a455`; [DEC-47](../product/07-decision-log.md#dec-47)):
1. At assessment, *code* picks the lines that look like several asks: long (90 characters or
   more) and listing (at least two separators).
2. *One call* per posting (Haiku by assignment) reads all such lines, each once, for the asks it
   holds, in the line's own words.
3. *Code* admits a division only if every ask is made of the line's own words (plus joining words
   such as "and", "experience", "ability"), inventing nothing. It then retires the line (never
   deleted), appends its asks and re-freezes the set.
4. A line read as one ask is marked and never read again. A list of tools ("SQL, Tableau, Power BI")
   is one ask, whose parts the gap chat reads by rules.

On Live, by 2026-10-31, 145 lines had been divided into 416 asks and 190 read as one ask
([M-67](../evidence/04-metric-ledger.md#m-67)). The test that enforces "no model in Chart My Course"
allows exactly two model steps in the flow's registry, this one and the job summary below. It
checks the registry, not the call graph ([A-05](../evidence/03-claim-index.md#a-05)).

**What the job is about** (since 2026-11-11). One call per posting reads the posting alone. Its
context package forbids the person's record, résumé, fit, gaps and conversation. It returns:
- a summary of the job;
- the problems the role is hired to solve;
- two to four points each for what the company, the recruiter and the hiring manager look for in
  the person. Each point is asked to cite the Required items it rests on. More than four for a
  reader, or a point that rests on none, is recorded as a finding, never refused or mended.

Job Fit leads with the summary under "What the role is looking for". The rest sits under "Read the
posting", marked "Read from the posting alone". Until the reading exists, the tab shows the
posting's first three requirements, whole. A failed or empty reading is not kept and never stops
the assessment ([A-124](../evidence/03-claim-index.md#a-124)). The request, in my words: "when the
chart your course happens I want it to give a summary of what the job is about and what the
company, recruiter, and hiring manager would be looking for in the person for each persona"
(`e65427b`, [DEC-91](../product/07-decision-log.md#dec-91)).

**Which requirements matter most** (since 2026-11-11). Each requirement line takes the tier the
posting gives it, read by rules from its heading and its own words: *required*, *nice to have*,
*responsibility* or *aside* (role introductions and working conditions, not ranked). A line that is
partly required and partly optional counts as required, so nothing the employer requires is ranked
as optional.
- **Where the posting splits Required from Nice to have,** those groups never move. The same job
  summary call orders the lines inside each group. It is given them in a fixed shuffle, so its
  order isn't the posting's.
- **Where it doesn't,** the order comes from that call's "must bring" and "sets apart" lists and is
  marked as an estimate. Before building it, a test hid the split of real postings that had one:
  one Haiku reading put 86.6% of the employer's Required items in its top places on 9 tuning
  postings and 80% on 6 held back ([M-92](../evidence/04-metric-ledger.md#m-92); the session record
  gives that 80% for six Haiku readings averaged). Employers draw that line in their own ways; the
  order inside a group was not measured.

The order is frozen with the reading and feeds the résumé
([A-125](../evidence/03-claim-index.md#a-125)): the recruiter reads the requirements most important
first; sections, subheadings and bullets follow the order; and the last bullet answering a
Required item is cut only when nothing else can go. Years-of-experience lines order nothing; the
role dates show them. The résumé page shows what it was written for: the summary, then the
requirements in their groups and order, each with the lines that answer it
([A-139](../evidence/03-claim-index.md#a-139)). Before it shipped, three postings passed criteria
I set in advance ([M-93](../evidence/04-metric-ledger.md#m-93)). My words: "the job description is
what outlines what is the requirements, nice to haves etc." and "get it all working end to end like
I said" ([DEC-92](../product/07-decision-log.md#dec-92)).

**Facts vs requirements.**
- A requirement about the person's situation is a *fact to confirm*, not something to match
  against evidence: a degree, a certification, work eligibility, travel, location, a bare "N years
  of experience".
- "5 years of SQL" is a requirement. The years are taken off before the line is read against
  evidence, and counted separately ([Knowledge 04](../knowledge/04-incomplete-information.md#years-are-counted-only-from-what-the-person-said)).

## 2. Matching evidence (embeddings + Jev)

1. **Stories, not fragments.** Fragments of the same work within a role are glued into stories,
   automatically; answers saved in a gap conversation are never glued
   ([K-06](../evidence/03-claim-index.md#k-06)).
2. **Three nominators per requirement**, top 8 each: the best single sentence by cosine, the whole
   story by cosine, and shared named terms. The union was chosen because one ranker alone missed
   evidence at measured depths ([M-27](../evidence/04-metric-ledger.md#m-27)).
3. **Jev reads each contender:**
   - the whole story first ("related?" below 0.3 is not relevant);
   - then the top five contenders sentence by sentence;
   - if the story establishes the requirement but no single sentence does, a passage of up to three
     sentences gets credit.

   The winner is **direct** (≥ 0.5) or **supporting**. A requirement that names a tool the story
   doesn't name is capped at supporting.
4. **Spread.** A story may win at most three requirements; past that, a close contender takes it.
   Alternates #2–#3 are kept.
5. **Related evidence for a requirement with no story** (since 2026-12-12). When the main selection
   chooses nothing for a requirement, a broad selection asks Jev whether a hiring manager would count
   each printable story as transferable experience. These reach the résumé marked as related, and
   nothing counts them as covering the requirement ([K-44](../evidence/03-claim-index.md#k-44)).
6. **A story saved from a gap goes straight to the job** (since 2026-10-27). At Save, Jev reads it
   once for that requirement, as above. *Code* makes it the chosen story if it reads stronger (the
   old one becomes an alternate), else keeps it as an alternate. There is no new assessment and no
   model call, and the assessment stays current when that is the only change
   ([A-81](../evidence/03-claim-index.md#a-81), [DEC-45](../product/07-decision-log.md#dec-45)).
   Job Fit then says where the requirement moved ("Moved to Good fit") or why it stayed, and offers
   *Reassess this requirement* if the reading failed. My words: "I want the evidence I updated from
   the gap to go straight to the job without having to do a new charted course ... a deterministic
   thing" (`3e1992d`).

## 3. The assessment: strong, light, missing, and "would a reader pass?"

| Verdict | Meaning |
|---|---|
| **Strong** | The chosen story is direct |
| **Light** | Chosen but supporting |
| **Missing** | Nothing chosen |
| **Fact to confirm** | Degree, years, location, eligibility: listed apart |

Jev answers per requirement:
- Is it *core*?
- Per reader seat: would a recruiter, or a hiring manager, pass on a candidate who doesn't show it?
- Is it *about the role* rather than something a candidate could show? Two fixed questions, asked
  once at assessment and cached, so a page never pays for them.

These questions are asked about the requirement and the role only, never the evidence.

From those answers ([A-06](../evidence/03-claim-index.md#a-06)):
- **A gap** is a missing or light requirement a reader (a recruiter or hiring-manager persona) would
  likely pass on. Missing at ≥ 0.6 is a
  deal-breaker. A light requirement never is, because half of them (320 of 602) were written strong
  on the résumé ([M-15](../evidence/04-metric-ledger.md#m-15)).
- **"Could be stronger"** is everything else: optional, with a measured chance of being noticed
  ([M-14](../evidence/04-metric-ledger.md#m-14)).
- **Two kinds of line are never gaps.** A line both "about the role" readings call about the role
  leaves the gap queue. A fact to confirm, such as a degree, is never a gap, and not on the résumé
  review either.
- **A gap reviewed to an end is no longer one to review.** When the person accepts a gap as it
  stands with Navi, or saves a story for it in that review, the job can read Ready to apply. The
  requirement keeps its fit, so missing stays missing ([A-127](../evidence/03-claim-index.md#a-127)).
- **How gaps are counted.** The résumé page, the review page and the chat count related gaps (a
  theme) as one gap, and a gap whose saved story still reads light stays open
  ([A-78](../evidence/03-claim-index.md#a-78)). The trigger, in October, was a page that said 4
  gaps while the chat said 2 ([M-78](../evidence/04-metric-ledger.md#m-78)). Since 2026-12-08 the
  opportunities list counts requirements instead ("N requirements to review"), so the list and the
  chat can give one job different numbers ([D-68](../evidence/05-discrepancies.md#d-68)).
- **The odds are said in words, not percentages**, on the résumé page and in the chat: "If you stop
  now…", "If you write it now…".

**Once a reader has read the résumé, the call is the reader's own** (since 2026-12-14). Before any
reading, each seat's call (move forward, at risk, likely pass) is the estimate above, labeled as
one. After the recruiter and hiring-manager personas have read the newest résumé, each one that
decided makes its own call, with what its decision turns on that it read short. What a reader who
said no found short and material stays a gap for that reader until the record shows it strongly
([A-07](../evidence/03-claim-index.md#a-07)). The readers read only when the person presses
([A-136](../evidence/03-claim-index.md#a-136)).

The first trigger (2026-10-24) was a job where the estimate said a reader would approve and the
review said the opposite. My response: "a real reading should over ride, thats common sense right?"
The second (2026-12-14) was readers saying no to a résumé while Job Fit's estimate was less strict:
"I think the assessment on the resume is more accurate" ([DEC-123](../product/07-decision-log.md#dec-123)).
On Beta's 43 résumés both readers had read, no stricter estimate rule matched their calls more often
than the current one, so the estimate stays as it is before a reading
([M-94](../evidence/04-metric-ledger.md#m-94)). One defect: when only the hiring manager's reading
decided, because the recruiter's failed, the hiring manager's own call is lost and the estimate is
used ([D-67](../evidence/05-discrepancies.md#d-67)).

**Calibration and its limit.** The 0.6 threshold called the recruiter seat's decision right 84% of
the time (always-forward baseline 74%) and the hiring-manager seat's 79% (58%), on 19 reviewed
résumés ([M-13](../evidence/04-metric-ledger.md#m-13)). The "readers" are the app's model personas,
so this is consistency, not a hiring-outcome prediction ([D-19](../evidence/05-discrepancies.md#d-19)).
It was calibrated against readings made on gpt-5-mini. Since 2026-12-11 the readers run on Claude
Sonnet 5.5 and nothing has been re-calibrated ([D-51](../evidence/05-discrepancies.md#d-51)).

## 4. What the person sees and controls

- **An opportunity is two tabs, Job Fit and Apply** (since 2026-12-08)
  ([A-126](../evidence/03-claim-index.md#a-126), [DEC-103](../product/07-decision-log.md#dec-103)).
  They replaced the stage tracker and the Chart My Course panel; old addresses lead to the matching
  tab. Job Fit shows:
  - what the role is looking for ([A-124](../evidence/03-claim-index.md#a-124));
  - a summary of the fit written by code from the assessment, with no model call;
  - four filters with counts: Good fit (strong), Partial fit (light), Missing evidence (missing) and
    To confirm (facts);
  - compact rows tagged Required, Nice to have or Matters most, each opening to the evidence that
    supports it. The evidence opens in Navi's pane, beside the page
    ([A-159](../evidence/03-claim-index.md#a-159));
  - **Review with Navi** beside each requirement that isn't established. It opens the job's chat
    pinned to that requirement ([Applications 02](02-gap-conversations.md)).
- **Related evidence sits under Partial fit.** A requirement covered only by related evidence is
  flagged as related and counts for nothing. Job Fit never says nothing is missing on related
  evidence alone, and Navi asks what would make it direct
  ([K-44](../evidence/03-claim-index.md#k-44)).
- **Accepted and reviewed requirements are marked.** Job Fit tags a requirement *Accepted*, with the
  date and the person's words, or *Reviewed*, and keeps it in its filter
  ([A-127](../evidence/03-claim-index.md#a-127), [DEC-105](../product/07-decision-log.md#dec-105)).
- **The opportunities list is grouped by priority**, read by code from the assessment in force
  ([A-148](../evidence/03-claim-index.md#a-148)):
  - **Apply now**: no gap left to review.
  - **Work on evidence**: "N requirements to review".
  - **Low fit**: only when each reader would likely pass and the evidence establishes less than the
    share Discover asks before it recommends an opening. One missing requirement or a low count
    alone is never a low fit.
  - **Not assessed.**

  Each row shows Strong, Partial or Weak fit beside the title, where its résumé stands (ready, being
  written, none), when it was entered, and a menu with Assess my fit and Write my résumé. The fit
  comes from the assessment alone, so a job can read Ready to apply and Partial fit. This list
  replaced the "Ready to apply" / "N gaps" labels ([A-79](../evidence/03-claim-index.md#a-79),
  Superseded). My words: "see which opportunities I should apply to now, which need more evidence,
  and which are a low fit" (`c2074cf`).
- **Nothing writes a résumé until the person presses *Write my résumé*,** on the résumé page, on
  Apply's card or from the list's menu, each by the same rule. Assess my fit only assesses. A
  written résumé can always be rewritten; the preparation re-reads changed evidence first
  ([A-37](../evidence/03-claim-index.md#a-37)).
- **After a reading, each reader's needs and checklist** lead the review and the job's chat
  ([A-129](../evidence/03-claim-index.md#a-129), [A-130](../evidence/03-claim-index.md#a-130),
  [A-131](../evidence/03-claim-index.md#a-131); described in
  [Applications 02](02-gap-conversations.md#what-each-reader-needs)).
- **Gaps lead into a conversation** ([Applications 02](02-gap-conversations.md)).
- **Job Fit Performance**, on Your career, sets each application's fit beside what happened. It
  reads stored assessments and calls no model ([A-150](../evidence/03-claim-index.md#a-150);
  [Applications 04](04-discovery-to-application.md)).
- **Not built:** Job Fit predicting which requirements the readers will call must-haves. I decided
  it waits for usage data ([DEC-126](../product/07-decision-log.md#dec-126)).

## Known defects

- **Two classifiers decide "fact or requirement" and disagree** on some phrasings. The eligibility
  pattern used for the reviewers also matches technical requirements: high availability, on-call
  response, export-control compliance programs. Those are then never reviewed. The second
  classifier decides which lines the résumé review counts as gaps and, since 2026-12-14, which
  lines can be on a reader's checklist ([D-11](../evidence/05-discrepancies.md#d-11)).
- **Jev outages degrade silently** to "unranked" or "no theme" in some places. Selection then relies
  on order alone. A failed division leaves lines whole, and a failed "about the role" reading leaves
  every line eligible as a gap; both are logged.
- **Counting gaps by theme can make paid embedding and Jev calls while a page renders.** The
  opportunity page still works out the theme count on every render of an assessed job, though
  neither tab shows it. If the grouping fails, the page counts by requirement without saying so
  ([D-35](../evidence/05-discrepancies.md#d-35)).
- **Quotes are still cut in two places.** The fit summary's to-confirm and years sentences cut a
  requirement at 80 characters, though the tab is meant to quote each one whole
  ([D-62](../evidence/05-discrepancies.md#d-62)).
- **The ten-year rule isn't applied on Job Fit.** A role that ended more than ten years ago never
  counts in the résumé review or with Navi, but the assessment can still show its story as strong
  ([D-47](../evidence/05-discrepancies.md#d-47)).
- **Old wording.** The failed loading bar, the résumé page and Discover's settings still say "Chart
  My Course" ([D-63](../evidence/05-discrepancies.md#d-63)).

## Capability status

| Capability | Status | Claim |
|---|---|---|
| Posting reading by rules, title and employer included; freeze and fingerprint | Verified | [A-01](../evidence/03-claim-index.md#a-01) |
| A refused press says why | Verified | [A-128](../evidence/03-claim-index.md#a-128) |
| A sentence opening with "Or" stays with its requirement | Verified | [A-95](../evidence/03-claim-index.md#a-95) |
| Requirement sift (Jev), first reading only | Limited (one measurement; older postings not sifted again) | [A-02](../evidence/03-claim-index.md#a-02) |
| Employer-language rewording | Limited | [A-03](../evidence/03-claim-index.md#a-03) |
| Assessment with two stated model steps | Verified (test checks the capability registry, not the call graph) | [A-05](../evidence/03-claim-index.md#a-05) |
| What the job is about, from the posting alone | Verified (model stubbed in tests) | [A-124](../evidence/03-claim-index.md#a-124) |
| Requirements in the posting's tiers and order, feeding the résumé | Verified (accuracy: one measurement) | [A-125](../evidence/03-claim-index.md#a-125) |
| A gap's saved story goes straight to the job | Verified | [A-81](../evidence/03-claim-index.md#a-81) |
| Gap = a reader would pass; lines about the role never gaps | Limited (one account; model personas as reference) | [A-06](../evidence/03-claim-index.md#a-06) |
| The reader's own call once it has read the résumé | Verified (one-reader case defective, D-67) | [A-07](../evidence/03-claim-index.md#a-07) |
| A theme is one gap on the résumé page, review page and chat; a light save stays open | Verified | [A-78](../evidence/03-claim-index.md#a-78) |
| Job Fit and Apply tabs | Verified | [A-126](../evidence/03-claim-index.md#a-126) |
| A gap reviewed to an end stops being one to review | Verified | [A-127](../evidence/03-claim-index.md#a-127) |
| Opportunities list grouped by priority, with fit label | Verified | [A-148](../evidence/03-claim-index.md#a-148) |
| Opportunity labels: Ready to apply / N gaps | Superseded by A-148 (`c2074cf`) | [A-79](../evidence/03-claim-index.md#a-79) |
| Nothing writes a résumé without the Write press | Verified | [A-37](../evidence/03-claim-index.md#a-37) |
| Eligibility never screened; degree as risk | Verified (pattern over-matches, D-11) | [A-04](../evidence/03-claim-index.md#a-04) |
