# Applications 04 — From discovery to application

*Applications 6.0 · describes Live `e900315` (2026-12-21) · diagram: [Architecture 05](../architecture/05-discovery-to-tracking.md) · case study: [04](../case-studies/04-connecting-discovery-to-application.md)*

**The question this answers:** how does an opening get from "somewhere on the internet" to a
submitted application the person stands behind?

```text
Discover (one search) ─► screen ─► shortlist, read the quick way ─► Save ─► Job Fit: Assess my fit
   ─► Review with Navi ─► Write my résumé ─► list: Apply now / Work on evidence / Low fit
   ─► Apply tab: kit, application chat (optional) ─► browser extension fills ─► person submits
   ─► Mark as applied ─► status history ─► interview day and time ─► email reminders ─► interview coach
```

Every arrow that commits the person to something is a human press. No step submits an application.

## 1. Discover Jobs

**One search, on one page** ([A-144](../evidence/03-claim-index.md#a-144)). Discover is one page:
the search's roles, places and companies are chips the person adds and removes in place, beside
one list, strongest fit first. Kinds of workplace and the pay floor (hourly or monthly, as given)
are shown and changed there too. Each field is a *must*, a *preference* or *unknown*, and an empty
field is unknown, never "no". Until 2026-12-14 each search had its own page. An account with
several searches has them merged the first time it opens the new page. The scheduled one is kept,
or else the last one searched. The others are switched off and marked merged, never deleted, and
their openings and decisions move to the one kept ([A-34](../evidence/03-claim-index.md#a-34)).
**Owner:** "i dont want a page for each search. I want one search page in discover and you can add
roles or remove roles from the search." ([DEC-129](../product/07-decision-log.md#dec-129)).

Rules for suggestions ([A-30](../evidence/03-claim-index.md#a-30)):
- Roles are suggested **only from the person's own record**: roles held now or in the last five
  years. Never from saved jobs. My instruction was "stick to my evidence and professions".
- Title variants are searched beside the person's own titles, never instead of them.
- Health, disability and accommodation terms are dropped from every query, and the person is told.
- A suggestion says what it is and where it came from. The kinds of workplace and the low end of the
  pay range the person gave Navi while their résumé imported are offered for a first search,
  labeled as coming from Navi ([A-156](../evidence/03-claim-index.md#a-156)).
- A search runs only after the person reviews it. Pressing *Search now* beside the whole search
  counts as that review.

**Sources.** No credentials anywhere. A refusal (401, 403, 429) is reported, never worked around.

| Source | How | Cost |
|---|---|---|
| Greenhouse, Lever, Ashby, SmartRecruiters, Workable | Public posting APIs; being returned by the API is the verification | Free |
| Employer career pages | Read only where robots.txt allows, and only their schema.org `JobPosting` data | Free |
| A large employer's own job search | Public feed, robots-checked | Free |
| HN "Who is hiring?" | Public API; top-level company posts' job links only | Free |
| Tavily finder | Web search limited to ATS and career-site domains | Per search; monthly cap |
| Job-board site search | The `site:` search a person would type into a search engine, run through Apify's search-results scraper ([A-142](../evidence/03-claim-index.md#a-142)). On only where the host switches it on and an Apify token is stored, for a search that lists job-board sites | Per results page |
| Hosted career-site index | An Apify actor (the same data source the open-source *jobsweep* project uses; no code shared). **Admin account only**, title-led searches, weekly, own monthly cap ([A-31](../evidence/03-claim-index.md#a-31)) | Per job returned |

**The site search** ([A-142](../evidence/03-claim-index.md#a-142)). I had been running `site:`
searches by hand and asked for Discover to run them
([DEC-108](../product/07-decision-log.md#dec-108)). Only the query is sent: job titles and places.
Never evidence, a résumé, notes or pay. Add-ons that cost more can never be sent. Each search is one
ledger row and is paid once: its results are kept on the run first, so work begun again after an
interruption reads them from there. A result is only a link. Whether the job meets the person's
filters is decided from the employer's own posting, read on its board, never from the result's
title or snippet. Closed and unverified openings are kept apart, and a search that returns nothing
says what it searched. The first real search returned 30 results, 25 open and 5 closed
([M-123](../evidence/04-metric-ledger.md#m-123)).

**Employer names read from the board** ([A-147](../evidence/03-claim-index.md#a-147)). Ashby's,
Lever's and Workable's posting APIs leave out the employer's name. Until 2026-12-21 Discover showed
the board's own short name in its place, and 135 openings on my account had no employer name at all
([M-125](../evidence/04-metric-ledger.md#m-125)). Now Discover reads the name from the board: the
organization Ashby's board page names, the title of Lever's board page (asked under the board's own
spelling), and the name Workable's widget API gives. Robots rules are kept. One reading per board is
kept for six hours, and a board that can't be read leaves the name unknown. A re-read that differs
only because the employer was learned keeps its assessment, so nothing is paid for twice. A card
says "the job board's name" only when that is what it shows. The same fix changed the
pasted-posting reader, which every save from Discover uses: a "Title | Company" heading is split
only on "|", never on a dash, and the rules that read "*Name* is the …" or "with *Name*" reject a
sentence opener and a "with *Name*," list ([A-01](../evidence/03-claim-index.md#a-01)).
**Owner:** "take a look at the issue with company name and any other issues with the fields", then
"ok do all that is suggested" ([DEC-143](../product/07-decision-log.md#dec-143)).

**Screening uses no language model** ([A-32](../evidence/03-claim-index.md#a-32)):
1. **Close.** Embedding similarity of title, department and the opening of the description to the
   person's roles must be ≥ 0.5. Measured spreads: matching roles 0.57–0.70, software roles
   0.43–0.45. Anything below is excluded, with its similarity stated. A search may keep **only the
   titles it lists**, matched against the posting's own title. A title kept that way is ranked by
   closeness and never screened out by it.
2. **Practical rules.** Only a *must* against a stated fact excludes. Unknowns are kept and said.
   Posted conditions go on a "to check" list. Each screened-out opening records the rule that
   screened it out.
   - **Location:** ten metro areas. Remote is never assumed open to where the person lives unless
     the posting says so ([A-33](../evidence/03-claim-index.md#a-33)). A remote job whose place is
     only a country is open to that country. **Known gap:** the Ashby reader keeps place names
     without their country, so a remote role placed abroad can pass. The fix is on two branches,
     not on Live ([D-74](../evidence/05-discrepancies.md#d-74)).
   - **There is no work-eligibility screen.**
3. **Evidence.** Readable postings only: up to 6 requirement lines, each read by Jev against the
   person's evidence (keep p ≥ 0.5, at most 4 pieces). Close but unkept evidence is "related", never
   direct.
4. **Tier.** Excluded, lower or recommended, with a priority score. Unread or unverified postings
   are never recommended.

**The shortlist, read the quick way** ([A-143](../evidence/03-claim-index.md#a-143)). A search can
shortlist its strongest open, read, undecided candidates and read each against every requirement,
within a count and a cost limit the person sets on the search's page. What those limits left
unassessed is counted and said, and a later run takes it up. An assessment still in force is
reused and costs nothing.
- **The quick read.** It is the fit assessment, read a cheaper way. Jev asks about each requirement
  against its closest stories three at a time and stops at the first that establishes it, ten at
  most. The full assessment reads every nominated story, then the sentences of the best five.
- **Why.** The first version read every shortlisted job in full. **Owner:** "way too many jev calls.
  Isn't there a way to do it with 10% of the calls and get reliable results?"
  ([DEC-108](../product/07-decision-log.md#dec-108)). Replayed from Jev's stored answers on 16
  assessments, the quick read gave the same strong-or-not answer on 94.5% of 830 requirements with
  about a tenth of the questions ([M-120](../evidence/04-metric-ledger.md#m-120)). The fit label
  stayed the same on 14 of 16 roles ([M-121](../evidence/04-metric-ledger.md#m-121)). One Beta run
  measured $0.0176 a role on average ([M-122](../evidence/04-metric-ledger.md#m-122)).
- **Held, not saved.** The job is held for Discover and is in no list until the person saves it. A
  quick read is never current for an opportunity: a saved role is read in full when its fit is
  assessed.
- **What the card shows.** The fit label, why it ranks where it does, and the requirement most likely
  to decide whether to apply, said once for its whole theme. The card is marked *Quick read* or
  *Assessed in full*.

**What the page shows** ([A-145](../evidence/03-claim-index.md#a-145)), since my redesign of
2026-12-18 ([DEC-141](../product/07-decision-log.md#dec-141)):
- **Buckets are dials**, each showing its share of all openings, in two rows: what the search found
  (Recommended, Lower priority, Seen before), then everything else it found (charted for review,
  unverified, excluded, closed, decided), which stays closed until opened.
- **Seen before.** An opening the person turned down, or applied to and still waiting on, leaves
  Recommended and Lower priority for *Seen before*, labeled with what was done and, for *Not
  interested*, why. A different posting with the same title at the same employer is a *possible
  repost*: it goes to Seen before and says so, and no decision is carried to it. Applications that
  ended, and saved openings, stay under Decided. An opening an earlier search found is tagged
  *Found earlier*. **Owner:** "if its been seen before and selected not interested or has been
  applied for and not rejected yet then I want it to go into a seen before category …"
- **Not interested needs a reason**, picked from a menu: wrong work, wrong level, location or
  schedule, compensation, company preference, already seen or applied, dead posting, other.
- **Compact rows.** A search row shows its first value and "+ N more". *Limits and sources* is its
  own card.
- **Removed.** The Compare and *Apply kit* buttons left the cards on 2026-12-14. Neither had been
  used from Discover: the compare page was opened 0 times, and every apply kit for a Discover job was
  started from the job's own page ([M-124](../evidence/04-metric-ledger.md#m-124)). The compare page
  still works at its address, with no link to it ([D-72](../evidence/05-discrepancies.md#d-72)).

**Optimize my search** ([A-146](../evidence/03-claim-index.md#a-146)). A button on Discover opens
Navi in the chat rail. **Code** counts everything the call is shown, from the openings as stored:
each bucket, what was turned down and why, and how many were turned down, saved, applied to or are
still waiting for each role in the search, each company turned down, each word that recurs in
turned-down titles, and the titles outside every role. Each of these is a numbered change code can
make. **One governed model call** reads them with the search's settings and the person's message,
writes Navi's reply, and suggests changes by number, with why. It is never shown the career record.
A number not on the list is reported, never guessed. Each suggestion is a card. Its press makes the
change through the search page's own edits; *Not now* leaves the search as it is. The suggestions
the dismissals used to raise on their own are now part of what the call reads. The stage has no
model assignment, so it runs on the host's default, Claude Sonnet 5.5
([P-40](../evidence/03-claim-index.md#p-40), [D-27](../evidence/05-discrepancies.md#d-27)). No
measured call is recorded yet. **Owner:** "a button in discover jobs that is optimize my search …
should use a model call for it and the navi agent."
([DEC-142](../product/07-decision-log.md#dec-142)).

**De-duplication** ([A-34](../evidence/03-claim-index.md#a-34)):
- **Within a run**, by board id, requisition id, canonical URL, then company|title|place. Two ATS
  ids are never merged, because real boards list the same title and city twice.
- **Across runs**, an opening is new, seen, updated or a repost. It is closed only when its board
  answers and no longer lists it, never because a search missed it. One that couldn't be asked stays
  unverified.
- **Across searches**, an opening found by several searches is one opening that remembers each, and
  decisions (saved, not interested, applied) carry by identity or link.

**Unreadable postings are held, not guessed** ([A-36](../evidence/03-claim-index.md#a-36)). *Save
anyway* keeps the title, company and link under **Needs details**, and a paste box asks for the
text. The trigger: four title-only saves on Live blocked the fit assessment. Since 2026-12-21 a page
that opens but holds no readable posting is *Not verified*: "The page opens, but the posting on it
couldn't be read." Opening alone never verifies it ([A-34](../evidence/03-claim-index.md#a-34)).

**Automatic search** is an on/off switch (it replaced the *Pause* button on 2026-12-18). While on,
it shows the schedule, daily or weekly in the person's timezone; switched on from never scheduled,
it runs daily. Each automatic run assesses (never writes) up to 3 lower-ranked fits for review, 15 a
month, shown under *Charted for your review*
([A-35](../evidence/03-claim-index.md#a-35)). While it is on, the boards of the companies listed under
*Read directly (free)* are also read every 6 hours between runs, at no cost. They replaced the *Watch* suggestions
that used to follow each run.

**Live funnel**, dated history (my account, 18 runs, 2026-10-20 → 10-25, before the site search
and the one search page): 4,290 found (including repeats across runs) → 297 distinct openings
stored → 92 assessed → 54 recommended → 59 saved. Total cost $1.86
([M-10](../evidence/04-metric-ledger.md#m-10)).

<a id="2-assess-close-gaps-write"></a>
## 2. The opportunity: assess, close gaps, write

Saving an opening goes through the same intake as *Quick add*. Since 2026-12-08 an opportunity is
two tabs, **Job Fit** (the default) and **Apply** ([A-126](../evidence/03-claim-index.md#a-126)).
The stage tracker, the *Chart My Course* panel and the stage-mismatch banner left the page, and
every old stage address still opens the matching tab. From there:
1. **Assess my fit** on the Job Fit tab runs the assessment
   ([Applications 01](01-job-analysis-and-assessment.md)). It only assesses.
2. **Review with Navi** on a requirement opens the job's chat about it
   ([Applications 02](02-gap-conversations.md)). A story saved there goes straight to the job
   ([A-81](../evidence/03-claim-index.md#a-81)): Jev reads it once for that requirement, exactly as
   the assessment reads a contender, and code makes it the chosen story if it is stronger, else an
   alternate. No new assessment, no language-model call. The row then says where the requirement
   moved, or why it stayed.
3. **Write my résumé** on the résumé page, in Apply's résumé card, or from the list's menu
   ([Applications 03](03-resume-planning-writing-review.md)). Each place decides by the same rule.
4. The opportunities list says where the opportunity stands (below).

I asked for this gate on 2026-10-22: "It should never write a resume when discovery and charting a
course goes. There should be a gate for review before doing it." Nothing writes a résumé without
the person's press ([A-37](../evidence/03-claim-index.md#a-37)).

**Owner**, on a gap's saved story: "I want the evidence I updated from the gap to go straight to the
job without having to do a new charted course ... a deterministic thing" (`3e1992d`, 2026-10-27;
[DEC-45](../product/07-decision-log.md#dec-45)).

**The opportunities list, grouped by priority** ([A-148](../evidence/03-claim-index.md#a-148)).
**Owner:** "see which opportunities I should apply to now, which need more evidence, and which are a
low fit" ([DEC-103](../product/07-decision-log.md#dec-103)). Code reads the group from the
assessment in force. No model is called and no new threshold is set:

| Group | Rule | Chip |
|---|---|---|
| Apply now | No requirement left to review | *Ready to apply* |
| Work on evidence | Requirements still to review | *N requirements to review* |
| Low fit | Each reader would likely pass on the person **and** the evidence establishes fewer requirements than the share Discover asks before it recommends | The gap ranked first |
| Not assessed | No assessment yet | *Not assessed* |

Applied and closed opportunities sit under their own headings. One missing requirement, or a low
count alone, is never a low fit. A gap the person accepted as it stands, or saved a story for in
its review, is no longer one to review, so the job can read *Ready to apply* while its fit stays
what the assessment said ([A-127](../evidence/03-claim-index.md#a-127)). The group is kept for each
job with the basis it was read from and read again in the background. Keeping counts started
because building every review view for 71 résumés took 86 s on Beta
([M-76](../evidence/04-metric-ledger.md#m-76)).

Each row also shows ([DEC-105](../product/07-decision-log.md#dec-105)):
- **the fit beside the title:** *Strong fit*, *Partial fit* or *Weak fit*, from the assessment
  alone, by the groups' own rules. What the person reviewed never changes it, so a job can read
  *Ready to apply* and *Partial fit*. **Owner:** "I want the opportunities pane to show the fit next
  to the title of the job. weak fit, partial fit, strong fit";
- **where its résumé stands** before applying: *Résumé ready*, *Résumé being written* or *No
  résumé*;
- **the date it was entered**;
- **a menu** (right click, the Menu key or a long press) offering *Assess my fit* and *Write my
  résumé* without opening the job. What it offers is asked as it opens, by the same rule each press
  uses, and a row at work says so. Opening it calls no model; on Beta it took about 450 ms
  ([M-128](../evidence/04-metric-ledger.md#m-128)).

The list counts by requirement. The chat and the résumé page count related requirements (a theme)
as one gap, so one job can read "5 requirements to review" in the list and "3 gaps" in the chat
([A-78](../evidence/03-claim-index.md#a-78), [D-68](../evidence/05-discrepancies.md#d-68)).

**Superseded:** the pane labels *Ready to apply* / *N gaps* and their filters
([A-79](../evidence/03-claim-index.md#a-79)). **Owner**, 2026-10-27: "If a resume is created for a
job and there are no gaps I want it to have a ready to apply label. If it has gaps then I want the
label to say X gaps." ([DEC-46](../product/07-decision-log.md#dec-46)). *Ready to apply* survives as
the Apply now chip, and "N gaps" became "N requirements to review".

**An example walkthrough, on Beta only** ([A-149](../evidence/03-claim-index.md#a-149)). A command
builds a preview account, for the administrator's own sign-in and labeled *(sample)* and *Example
walkthrough*. It holds an invented person's nine pieces of evidence and a sample posting, so the
workspace can be walked through without touching a real record
([DEC-101](../product/07-decision-log.md#dec-101)). It refuses wherever experiments are off, as they
are on Live. Its paid run cost $0.0387 ([M-127](../evidence/04-metric-ledger.md#m-127)).

## 3. Apply kit and browser extension

**The Apply tab** ([A-140](../evidence/03-claim-index.md#a-140)) holds the application materials:
- **The tailored résumé**, as a small preview of the formatted document. It opens full screen to
  edit, review, print, export or accept, with *Write a new résumé* beside it. The résumé stays on
  the card while a new one is written or read, and the readers' reading is folded under it.
- **The application answers** with their state. *Review answers* opens the kit.
- **Open application**, then **Mark as applied**, the one press that says the application was
  sent. Opening the employer's page marks nothing. A withdrawn opportunity reads closed, not sent.
- **After you apply** links to Interview Prep, Offer review and Regroup.

**Apply kit (Greenhouse forms)** ([A-38](../evidence/03-claim-index.md#a-38)). The kit is reached
from Apply's *Review answers*; Discover no longer offers it. It reads the form's questions from the
public endpoint, and **code** decides each question's source:

| Source | Questions | Handling |
|---|---|---|
| Details | Name, contact, links | From the profile |
| File | Résumé | The newest written résumé's PDF, read by the two readers or not |
| Draft | Experience questions, cover letter | Jev picks up to 4 pieces per question (a cover letter up to 8, read against the posting's three top requirements, critical first); one model call with an enforced shape. Unsupported figures, promises and commitments only the person can make are **flagged**. An answer taken from the application chat is labeled "From the application chat — check it and make it yours" |
| Yours | Work authorization, sponsorship, pay, relocation, start date, consent | Never drafted |
| Voluntary | Gender, race, veteran, disability | **Never filled, remembered or sent** |

**Forms the kit can't read.** The kit reads only Greenhouse forms. For Lever and Ashby, and any form
it can't read, the kit and the Apply tab say so: the person adds the application's questions word
for word, on the kit or in the application chat, and the browser extension can't fill that form.
Their public APIs expose no form, and one job host disallows its form endpoint in robots.txt
([A-40](../evidence/03-claim-index.md#a-40)).

**Application chat** ([A-73](../evidence/03-claim-index.md#a-73)). It opens from the kit page
(*Need help preparing my application*), from *Help with this question* under each question the kit
drafts, and in the chat rail while the person is on the Apply tab. The link on the old Prepare stage
went with that stage on 2026-12-08. The chat is on Live behind the apply-kit switch. It works with
the person, one question at a time:
1. **Find the question.** Jev reads which of the kit's questions the message names. A question
   pasted from the form is taken as a new one when Jev reads it at p ≥ 0.35; then one model call
   reads the question out of the message and code adds it to the kit
   ([A-76](../evidence/03-claim-index.md#a-76)).
2. **Read the role and the question.** The role is read from the posting first, as for the
   interview coach ([A-62](../evidence/03-claim-index.md#a-62)). It and the company research become
   numbered employer facts, stated or likely. One model call reads the question into at most five
   parts, what it tests and its kind. A length in the question's own words wins over the reading's.
   The record query for each part is code's (the part plus the question), not the model's: a
   model-written query wandered from run to run
   ([DEC-48](../product/07-decision-log.md#dec-48)).
3. **Choose (Jev).** Jev picks record sentences per part, as the coach does. A question asking for an
   example is answered from one piece of work, and one piece holding two pieces of work is never
   joined. The example is chosen by how many of the answer's needs its sentences show, one need to a
   sentence, so a single sentence no longer counts as problem, change and result at once. Whose work
   a sentence is, and whether it shows a result, are read with the record entry it comes from, so a
   result the person already approved is used, not asked for again
   ([A-141](../evidence/03-claim-index.md#a-141)). What the person has said they want (stated
   reasons on any opportunity, their career goal and vision) becomes a reason of theirs only where
   Jev reads it as one for this job. Success in a piece of work is never read as liking it.
4. **Write (model).** One call writes the answer. It is never shown the record: its declared package
   forbids evidence, the career corpus and roles, and code checks that before the call. Every line
   cites the sources it was given. The writer is shown what it already asked on the question and
   never asks it again. An answer that runs out of room is written once more with more room; failing
   that, none of it is shown.
5. **Check (Jev, then code).** Jev checks every line against its sources. A line they don't
   establish is marked, never rewritten. An unsourced reason is marked theirs to confirm. A quote no
   source holds, a length over the limit, a draft that ends mid-sentence and the app's labels in
   the text are reported, never repaired.
6. **Use (the person).** *Use this answer* puts the draft in the kit's field. Nothing is submitted.
   How much the person edits it afterwards is kept.

A line the person says is wrong comes out of the draft, its sources out of every answer, and an
exact-text correction is offered for their record, as in the coach. The answer card also offers
*Why this answer?*, *Copy*, *Make shorter*, *Make more personal* and *Try another example*.

**What they tell is gathered, then offered once** ([A-75](../evidence/03-claim-index.md#a-75)).
When the person tells the chat about their work for an answer, Jev reads each sentence: is it their
work, and which parts does it show? Code keeps it for every part it shows, across the question's
turns. One message told for several parts is one source. The offer for their record comes once, as
one card, when the reply asks nothing more or they say they have nothing more. A waiting card is
replaced by one carrying everything gathered. A line they say is untrue is never offered.
- **Where it goes.** When the answer's draft rests on pieces of their record, the offer is an
  addition to the cited piece nearest their words (by embedding); otherwise it is a new piece, its
  role preselected when the answer's claims share one.
- **What the card shows.** What is being added on its own, then the whole piece as Save will leave
  it, with the addition highlighted.
- **"It" is named.** "It" and similar words are replaced by what they refer to, so the stored text
  reads on its own. Code accepts the named version only when every word they said is kept and each
  added word is already in the conversation, the draft or the piece; otherwise their exact words
  are kept.
- **Nothing is written until Save,** and the writer never says anything is on their record before
  it is.

**Owner** (2026-10-30; [DEC-64](../product/07-decision-log.md#dec-64)):
- "doing a great job of taking in what I am saying to update the answers to the questions I am
  trying to answer but its not updating the evidence record when something is discovered, like it
  should" (`75cba31`);
- "I want it so the cards shows whats being added on its own and then shows the whole new text with
  the new stuff being highlighted on what is being added before I save anything" (`e13e428`);
- "Even though I typed It I dont want it to be stored as It. I want it to be stored as the actual
  thing It is supposed to be so if retrieved on its own it doesent need the added context"
  (`e0f9456`).

On 2026-11-12 the offer was moving too early. **Owner:** "Its also proposing to save the evidence
with a button too early …" ([DEC-93](../product/07-decision-log.md#dec-93)). Before, an offer could
come on every turn.

**The work an answer was drafted from stays its work, until they ask for another**
([A-77](../evidence/03-claim-index.md#a-77)). When the chat drafts from one piece of work and asks
a follow-up, the person's answer is combined with that work. The chat does not switch to another
piece while that one still shows a part. **Owner:** "It asked me a question about the statement it
gave me then didnt combine the two together and lost the context" (`56c565f`, 2026-10-30). When the
person asks for a different example (Jev reads the request at ≥ 0.51), that work is set aside for
the question and the strongest other work is used. If there is none, the chat says so and asks them
to describe one. What they told about the earlier example is offered as that example's card. The
mark was set on 34 messages: requests read 0.69–0.98, other messages 0.03–0.33
([M-131](../evidence/04-metric-ledger.md#m-131)).

**How well it works.** Measured on five questions from two employers' opportunities, on a Beta copy
of one account, scored by code on ten criteria ([M-72](../evidence/04-metric-ledger.md#m-72)):
every case drafted from checked evidence or asked one focused question, and no invented quote,
figure or outcome reached a draft unflagged. The prose did not reach my own baseline answers. A
first turn on a question took 30–70 s ([M-72](../evidence/04-metric-ledger.md#m-72);
[A-74](../evidence/03-claim-index.md#a-74)). On Live from 2026-10-27, the writer's median was
9.3 s per call ([M-71](../evidence/04-metric-ledger.md#m-71)). Those figures are dated: the first
Live call ran on gpt-5-mini, before the Claude Haiku assignment was set by hand
([M-68](../evidence/04-metric-ledger.md#m-68), [D-27](../evidence/05-discrepancies.md#d-27)). The
chat's writer and question reading are still assigned Claude Haiku; tasks without an assignment
moved to Claude Sonnet 5.5 on 2026-12-11 ([P-40](../evidence/03-claim-index.md#p-40)). Later fixes
were proven on small paid replays only ([M-132](../evidence/04-metric-ledger.md#m-132)).

The threshold for a pasted question is thin: stored Live readings put pasted questions at
0.41–0.54 and answers or requests at ≤ 0.07 ([M-74](../evidence/04-metric-ledger.md#m-74)), on one
account. It was lowered from 0.45 after a pasted question was missed
([DEC-65](../product/07-decision-log.md#dec-65)).

**Chrome extension (MV3)** ([A-39](../evidence/03-claim-index.md#a-39)):
- **Installation.** It is a developer-mode ("load unpacked") install from Settings, not a Chrome Web
  Store listing.
- **Pairing.** It pairs with the account by a short check code the person confirms on both sides.
  The token is stored only as a digest and can be revoked per browser.
- **Filling.** It fills text fields, native selects and the résumé file, and outlines what it
  filled.
- **Menus it can't operate.** Greenhouse's searchable menus can't be scripted by synthetic events,
  so the extension shows the kit's answer beside them for the person to pick. It does not force
  them: I ruled out bypassing site protections.
- **Submission.** **It never submits.** After the confirmation page it offers *Mark as applied*.

## 4. Tracking

- **Statuses are set only by the person.** Every change is a status event; undo is a new event
  ([A-41](../evidence/03-claim-index.md#a-41)). On the Apply tab, *Mark as applied* is the one
  press that says an application was sent. A change into a sent status keeps the fit as it stood
  then, for Job Fit Performance (below). Changing a status to *Interviewing* asks for the
  interview's day and time.
- **The Upcoming card** ([A-72](../evidence/03-claim-index.md#a-72)) sits on My Journey, just below
  "Your career, area by area". It lists everything with a date still ahead, soonest first:
  - trainings, deadlines and events the person adds there;
  - each opportunity's interview day and time, asked in a box under every place a status can
    become *Interviewing* (the status menu, the opportunity's own status, and a status the chat
    proposes) and beside the chat's Save. The time is read in the browser's time zone. A new day
    moves the opportunity's next interview rather than adding one;
  - a recorded conversation's dated next step (*Record a conversation* asks "When is it");
  - the next interview's day from the interview coach's debrief
    ([Applications 05](05-research-and-interview-prep.md#6-one-contract-many-interviews)).

  Closed opportunities and past dates drop off, and the same interview given twice is listed once.
  Code only, no model. The dates never reach a résumé, an application or a shared link. Until
  2026-11-13 only the day was kept.
- **Interview reminders by email** ([A-151](../evidence/03-claim-index.md#a-151)). Where the host
  switches them on (Live only), the background runner emails the account 24 hours and 1 hour
  before an interview that has a time. Each reminder is claimed before it is sent, so it never goes
  twice. A failed send is tried again. A reminder whose moment had already passed when the time was
  given is never sent, and a closed opportunity is never reminded. The emails carry what to prepare,
  written from the record and the posting
  ([Applications 05](05-research-and-interview-prep.md#interview-reminders-with-what-to-prepare)).
  **Owner:** "I want the ability to add interview times … and I want the email service to send an
  email reminding the user 24 hours out and 1 hour before the interview"
  ([DEC-96](../product/07-decision-log.md#dec-96)).
- **"Rejected" is distinct from "Declined offer".** Before 2026-10-21 rejections were being filed
  as "Declined", so the activity card counted zero rejections. The vocabulary was fixed, and the
  past data repaired after a backup.
- **The activity card** counts applied, entered-interviewing and rejected over 24 h, 7 d and 30 d,
  from dated history only. Periods before dated history began say "comparison unavailable", never
  zero.
- **Job Fit Performance** ([A-150](../evidence/03-claim-index.md#a-150)), on *Your career, area by
  area*, sets each application's fit beside what happened.
  - **The fit** is the assessment read one way: requirements weighted by Jev's core score (strong
    counts fully, light partly, missing not at all). The band is the assessment's own recruiter
    call.
  - **When.** The fit when the application was sent is kept once and never replaced. Applications
    sent before that existed show today's reading, marked retrospective.
  - **Outcomes** come from the dated status history only. A rejection says whether it came after the
    person reached Interviewing, with no interview recorded, or where the history doesn't say
    ([A-42](../evidence/03-claim-index.md#a-42)). Withdrawals and silence are never rejections.
  - **What it lists.** Only applications rejected or interviewing now, highest fit first. Every
    application still counts in the summary. Bands are compared only when each has five or more
    outcomes. It never predicts and calls no model.

  **Owner:** "I dont want it to show every job I have applied for but instead the top fit of
  rejected and currently interviewing" ([DEC-94](../product/07-decision-log.md#dec-94)). On my
  account in November only 4 of 79 applications had a fit, too few for any band
  comparison ([M-126](../evidence/04-metric-ledger.md#m-126)).

**Throughput, measured:** the densest recorded 40-minute window holds **13** applications, and the
busiest evening 16 ([M-08](../evidence/04-metric-ledger.md#m-08)). An earlier recollection of "21
applications in about 40 minutes" is **not corroborated** by the status history
([M-09](../evidence/04-metric-ledger.md#m-09)). Throughput is not an outcome. Interview and offer
outcomes are not claimed ([Product 05](../product/05-quality-and-measurement.md#what-is-not-measured)).

**The opportunities list's controls.** In order: the heading with its count and *+ Add*, a
full-width *Discover jobs*, search, *Filters* and *Sort* on one row, active filters as removable
chips with *Clear filters*, then the list in its priority groups (section 2). Filters cover the
workflow stages, *Needs details* and company. On a phone, the list covers the whole screen, as the
chat does. **Superseded:** the views *All / To do / In progress / Closed* and the *Ready to apply*
and *Has gaps* filters were removed on 2026-12-08, when the list was grouped by priority
([A-80](../evidence/03-claim-index.md#a-80), [A-148](../evidence/03-claim-index.md#a-148)). **Owner**
(2026-10-30; [DEC-67](../product/07-decision-log.md#dec-67)): "Simplify the Opportunities sidebar
controls while preserving job-card information" (`8d4c569`), and "The opportunities pane on mobile
is not mobile friendly." (`bf7bb02`).

## 5. Connections and referrals

- **LinkedIn connections import** ([A-43](../evidence/03-claim-index.md#a-43)):
  - previewed, then confirmed;
  - matched by profile URL, then email, while a name alone is only a "possible duplicate" for the
    person to decide;
  - personal details dropped after import.
- **"Who you know there"** is computed when the page renders: connections at the job's company,
  same job family first.
- **Connection message draft** ([A-44](../evidence/03-claim-index.md#a-44)): one model call given
  only the chosen relationship, names, company, role and the person's note, never the career record.
  Nothing is sent.
- **Referral asks and outcomes are not tracked** ([A-45](../evidence/03-claim-index.md#a-45)).

## Known gaps

- Discover's *Already applied* still writes no status event, so the activity card and Job Fit
  Performance miss it, while Discover's Seen before shows the opening as applied
  ([D-13](../evidence/05-discrepancies.md#d-13)). The Apply tab's *Mark as applied* does write one.
- Which interview round ended an application is not tracked
  ([A-42](../evidence/03-claim-index.md#a-42)).
- A remote role placed abroad can pass Discover's Ashby screening; the fix is not on Live
  ([D-74](../evidence/05-discrepancies.md#d-74)).
- Discover's compare page still works at its address but nothing links to it
  ([D-72](../evidence/05-discrepancies.md#d-72)).
- The list counts requirements to review while the chat counts themes
  ([D-68](../evidence/05-discrepancies.md#d-68)).
- Extension fill rate is unmeasured. The extension has only static tests.
- Counting gaps by theme can make paid embedding and Jev calls when an opportunity or review page
  renders, even though neither opportunity tab shows the count, and a failed grouping silently
  counts each requirement as its own gap ([D-35](../evidence/05-discrepancies.md#d-35)).
- Application-chat offers skip the figure check the evidence chat runs on its proposals
  ([D-36](../evidence/05-discrepancies.md#d-36)). When code rejects a named version of their words,
  the rejection is only logged, so its rate can't be measured
  ([D-21](../evidence/05-discrepancies.md#d-21)).
- A new stage's seed model assignment never reaches an existing database by itself, and Optimize my
  search has no assignment at all ([D-27](../evidence/05-discrepancies.md#d-27)).

## Capability status

| Capability | Status | Claim |
|---|---|---|
| Discover: sources, one search, screening, de-duplication, queues, automatic search | Verified | [A-30](../evidence/03-claim-index.md#a-30)–[A-35](../evidence/03-claim-index.md#a-35) |
| Hosted career-site index | Limited (admin only; one Live run) | [A-31](../evidence/03-claim-index.md#a-31) |
| Unreadable postings held | Verified | [A-36](../evidence/03-claim-index.md#a-36) |
| Job-board site search | Verified (switched on per host) | [A-142](../evidence/03-claim-index.md#a-142) |
| Shortlist, read the quick way | Verified | [A-143](../evidence/03-claim-index.md#a-143) |
| One search page; searches merged | Verified | [A-144](../evidence/03-claim-index.md#a-144) |
| Seen before, dials, required Not-interested reason, Automatic search switch | Verified | [A-145](../evidence/03-claim-index.md#a-145) |
| Optimize my search | Verified (no measured call recorded) | [A-146](../evidence/03-claim-index.md#a-146) |
| Employer names read from the board | Verified | [A-147](../evidence/03-claim-index.md#a-147) |
| Assess first; Write gate | Verified | [A-37](../evidence/03-claim-index.md#a-37) |
| A gap's saved story goes straight to the job | Verified | [A-81](../evidence/03-claim-index.md#a-81) |
| Opportunity as Job Fit and Apply tabs | Verified | [A-126](../evidence/03-claim-index.md#a-126) |
| Opportunities list by priority; fit label, résumé status, date, row menu | Verified | [A-148](../evidence/03-claim-index.md#a-148) |
| Pane labels: Ready to apply / N gaps | Superseded by [A-148](../evidence/03-claim-index.md#a-148) (`c2074cf`) | [A-79](../evidence/03-claim-index.md#a-79) |
| A theme counts as one gap on every page | Verified (grouping itself Limited, [A-09](../evidence/03-claim-index.md#a-09); the list counts requirements, [D-68](../evidence/05-discrepancies.md#d-68)) | [A-78](../evidence/03-claim-index.md#a-78) |
| Example walkthrough with an invented person | Experimental (Beta only) | [A-149](../evidence/03-claim-index.md#a-149) |
| Apply tab: materials, Mark as applied | Verified | [A-140](../evidence/03-claim-index.md#a-140) |
| Apply kit (Greenhouse) | Verified | [A-38](../evidence/03-claim-index.md#a-38) |
| Forms the kit can't read (Lever, Ashby): questions added by the person | Verified | [A-40](../evidence/03-claim-index.md#a-40) |
| Application chat | Verified | [A-73](../evidence/03-claim-index.md#a-73) |
| Application chat evaluation | Limited (one account; prose below my baseline) | [A-74](../evidence/03-claim-index.md#a-74) |
| Told work gathered and offered once, "it" named | Verified | [A-75](../evidence/03-claim-index.md#a-75) |
| A pasted form question taken as new | Limited (thin margin; one account) | [A-76](../evidence/03-claim-index.md#a-76) |
| The work an answer was drafted from stays its work; another example on request | Verified | [A-77](../evidence/03-claim-index.md#a-77) |
| One example chosen by the needs its sentences show | Verified | [A-141](../evidence/03-claim-index.md#a-141) |
| Browser extension | Limited | [A-39](../evidence/03-claim-index.md#a-39) |
| Status history, activity card | Verified | [A-41](../evidence/03-claim-index.md#a-41) |
| Upcoming card; interview day and time | Verified | [A-72](../evidence/03-claim-index.md#a-72) |
| Interview reminders by email, with prep | Verified (switched on for Live only) | [A-151](../evidence/03-claim-index.md#a-151) |
| Job Fit Performance | Verified | [A-150](../evidence/03-claim-index.md#a-150) |
| Opportunities sidebar: views, filters, phone layout | Superseded by [A-148](../evidence/03-claim-index.md#a-148) (`c2074cf`) | [A-80](../evidence/03-claim-index.md#a-80) |
| Rejection-stage tracking | Limited (after or before interviewing only; the round is not tracked) | [A-42](../evidence/03-claim-index.md#a-42) |
| Connections import, "who you know there" | Verified | [A-43](../evidence/03-claim-index.md#a-43) |
| Connection message draft | Limited | [A-44](../evidence/03-claim-index.md#a-44) |
| Referral tracking | Planned (not started) | [A-45](../evidence/03-claim-index.md#a-45) |
