# Case study 04 — Connecting job discovery to application execution

**One line:** I turned "find jobs, then do everything by hand" into one path:
1. search only from my own professions;
2. screen with evidence, not titles;
3. hold unreadable postings instead of guessing;
4. assess before writing;
5. sort the opportunities by what to do next;
6. pre-fill the application;
7. leave the submit button to the person.

**Audience notes.** *Product:* where automation stops and why. *Technical:* sources, screening,
de-duplication, the extension's limits. *TPM:* a funnel measured end to end, with its caveats.

---

## Customer problem and context

Applying well to many jobs takes a lot of small steps. You find openings across a dozen applicant
tracking systems (ATSs), work out which are real fits, tailor the résumé, answer the form's
questions, and keep track of where you are. Each step is either tedious or easy to get wrong:
- re-typing the same contact details;
- claiming a skill you can't back up;
- applying to a closed posting;
- losing track of which résumé went where.

Most tools automate the volume, with auto-apply and bulk submission. I wanted the opposite: **make
each good application cheap, and make no decision for me.**

## My ownership

- **I asked for the end-to-end path one stage at a time**, and used each on my own search before
  asking for the next.
- **I set the boundaries:**
  - search from my own record only ("stick to my evidence and professions");
  - never auto-submit;
  - never bypass a site's protections;
  - nothing writes a résumé until I press Write ("There should be a gate for review before doing
    it").
- **I found the defects that shaped the design by using it:**
  - title-only saves that blocked assessment;
  - search reach that missed whole employers;
  - kits that called Ashby jobs "closed";
  - rejections filed under the wrong status;
  - a shortlist that made "way too many jev calls";
  - a page for every search, and buttons on Discover I never used;
  - job boards' short names shown where the employer's name belonged.

## Constraints

- **No credentials, no scraping around refusals, and robots.txt honored** wherever a page isn't an
  ATS public API.
- **Sensitive data stays out of searches.** Health and disability terms never leave the system in a
  query.
- **Cheap enough to run daily**: a few cents per run, with hard monthly caps on paid sources. A
  shortlist's reading stops at a count and a cost limit the person sets, and says what it left
  unread.
- **Nothing reads like a fit without evidence.** An opening whose posting couldn't be read is never
  recommended.

## Alternatives considered

| Option | Why not, or why |
|---|---|
| A job-board aggregator API | Costs, terms and staleness. The ATSs' own public APIs are free, current and verify the posting exists |
| Suggest roles from saved jobs | Drifted toward whatever I'd clicked. Replaced by roles from my own record in the last five years ([A-30](../evidence/03-claim-index.md#a-30)) |
| Use a language model to screen or explain fits | Screening is selection, so it belongs to Jev and code. No model writes explanations ([A-32](../evidence/03-claim-index.md#a-32)) |
| Save an unreadable posting by its title | Blocked assessment four times on Live. Replaced by **Save anyway** + Needs details + paste box ([A-36](../evidence/03-claim-index.md#a-36)) |
| Auto-apply | Rejected. The extension fills; the person submits ([A-39](../evidence/03-claim-index.md#a-39)) |
| Force Greenhouse's custom menus with trusted input | Rejected as bypassing site protections. The answer is shown beside the menu instead |
| A hosted career-site index for everyone | Pilot first, admin account only, own monthly cap ([A-31](../evidence/03-claim-index.md#a-31)) |
| Judge a search engine's result by its title and snippet | Never. A result is only a link; the filters apply to the employer's own posting, read on its board ([A-142](../evidence/03-claim-index.md#a-142)) |
| Read every shortlisted job in full | Too many Jev calls. Replaced by a quick read with about a tenth of the questions; a saved job is still read in full ([A-143](../evidence/03-claim-index.md#a-143), [M-120](../evidence/04-metric-ledger.md#m-120)) |
| Show the job board's short name when the API gives no employer | Replaced by reading the employer from the board itself; unknown when it can't be read ([A-147](../evidence/03-claim-index.md#a-147)) |

## Decision and reasoning

**Automate everything up to a decision, then stop.**

| Stage | Automated | Left to the person |
|---|---|---|
| Discover | Searching, verifying, de-duplicating, screening, the shortlist's quick read, counting for Optimize | Reviewing the search; Save / Not interested (with a reason); each Optimize suggestion |
| Assess | Reading the posting; strong / light / missing; gaps | Which gaps to work on |
| Write | Selecting stories, writing, fitting, reviewing | Pressing Write; editing |
| Apply | Reading the form; sorting questions by source; drafting experience answers; filling fields | Eligibility, pay, logistics, EEO answers; menus; **submitting** |
| Prioritize | Grouping the list by the assessment: Apply now, Work on evidence, Low fit, Not assessed | Which to work on |
| Track | Counting activity from status history; reminders before an interview | Setting every status; *Mark as applied*; the interview's time |

## Implementation

**Discover Jobs** ([Applications 04](../applications/04-discovery-to-application.md)):
- **One search, on one page**, built from my own roles. Several searches were merged into one,
  never deleted ([A-30](../evidence/03-claim-index.md#a-30)).
- **Sources:** five ATS public APIs; robots-respecting employer `JobPosting` pages; a public
  large-employer feed; HN "Who is hiring?"; a domain-limited Tavily finder; and, where switched on,
  the `site:` searches I used to run by hand, through Apify
  ([A-142](../evidence/03-claim-index.md#a-142)). Where a board's API leaves out the employer, the
  name is read from the board ([A-147](../evidence/03-claim-index.md#a-147)).
- **Screening** ([A-32](../evidence/03-claim-index.md#a-32)):
  1. embedding closeness ≥ 0.5, set from measured spreads (matching roles 0.57–0.70, software roles
     0.43–0.45), or only the titles the search lists, if it says so;
  2. practical rules where only a *must* excludes;
  3. Jev on up to six requirement lines per readable posting.
- **De-duplication** by ids, requisitions and URLs, never merging two ATS ids. A posting is closed
  only when its board answers without it.
- **The shortlist** reads the strongest candidates against every requirement the quick way: Jev
  asks about each requirement against its closest stories and stops at the first that establishes
  it ([A-143](../evidence/03-claim-index.md#a-143)).
- **Seen before.** What I turned down, or applied to and am still waiting on, stops showing as
  recommended; a likely repost is said to be one ([A-145](../evidence/03-claim-index.md#a-145)).
- **Optimize my search.** Code counts what I turned down and why; one model call suggests numbered
  changes; each change is my press ([A-146](../evidence/03-claim-index.md#a-146)).
- **Automatic search** auto-*assesses* up to three lower-ranked fits per run for review, and never
  writes.

**Opportunities.** The list is grouped by what to do next, read by code from the assessment: Apply
now, Work on evidence, Low fit, Not assessed ([A-148](../evidence/03-claim-index.md#a-148)). An opportunity is two
tabs, Job Fit and Apply ([A-126](../evidence/03-claim-index.md#a-126)).

**Apply kit and extension.** For Greenhouse forms, code decides each question's source. Experience
answers are drafted from Jev-chosen evidence in one call with an enforced shape. Unsupported
figures, promises and commitments only the person can make are flagged. Voluntary EEO questions are
never filled, remembered or sent ([A-38](../evidence/03-claim-index.md#a-38)). The extension pairs
by a confirmed code, fills what it can, outlines what it filled, and never submits.

**Tracking.** Every status change is an event, and undo is another event. *Mark as applied* on the
Apply tab is the one press that says an application was sent. "Rejected" is separate from
"Declined offer". An activity card counts from dated history only
([A-41](../evidence/03-claim-index.md#a-41)). Job Fit Performance sets the fit kept at sending
beside what happened ([A-150](../evidence/03-claim-index.md#a-150)). An interview with a time is
reminded by email, on Live ([A-151](../evidence/03-claim-index.md#a-151)).

## Verification

Counts are at Live `e900315` (2026-12-21).
- **167 discovery tests** (106 on 2026-10-31), including:
  - `an unread search result is never recommended or assessed`;
  - `an opening far from the profile is screened out with why`;
  - `a result is judged on the employer's posting, never the search result`;
  - `the shortlist reads a held job the quick way and an opportunity in full`;
  - `learning the employer's name keeps the assessment and repeats none`;
  - `each change is made only on its press through the page's edits` (Optimize).
- **Apply kit:** 21 tests, including `the extension never submits` and `an Ashby job is said to be
  Ashby, never closed`.
- **Assess-first:** 30 tests, including `nothing writes a résumé without the write press`.
- **Opportunities workspace:** 48 tests, including `priority is read from the assessment by code`
  and `one missing requirement or a low count alone is never a low fit`.
- **Live telemetry**, read-only aggregates, 2026-10-25. No new Live telemetry was read for this
  release.

## Results

**Funnel**, dated history from before the site search and the one search page (my account, 18 runs,
2026-10-20 → 10-25) ([M-10](../evidence/04-metric-ledger.md#m-10)):

| Stage | Count |
|---|---:|
| Found (including repeats across runs) | 4,290 |
| Distinct openings stored | 297 |
| Assessed against my evidence | 92 |
| Recommended | 54 |
| Saved as opportunities (includes openings saved without being recommended) | 59 |
| **Total cost** | **$1.86** |

**Widening sources.** One run before the change found 578, kept 34 as close and read 8 against the
evidence. A later run found 338, kept 60 and read 30, recommending 21 for $0.048. **This is not
evidence that the new sources worked:** the same change raised the read cap from 8 to 30, "close" is
capped at 60, and "found" actually fell. Different days and queries, too ([M-11](../evidence/04-metric-ledger.md#m-11)).

**Career-site index pilot** (Beta, session record) ([M-12](../evidence/04-metric-ledger.md#m-12)):
- Two title-led searches returned 40 jobs, with **0 overlap** with the other sources, and 10 were
  recommended.
- **25 of the 40** were on systems the other sources can't read.
- Responsibility-led searches returned 1 and then 0 jobs, which is why the index runs title-led only.

**The quick read** (replayed from Jev's stored answers on Beta, 2026-12-10):
- On 16 assessments, the same strong-or-not answer on 94.5% of 830 requirements, with about a tenth
  of the questions ([M-120](../evidence/04-metric-ledger.md#m-120)).
- The fit label was unchanged on 14 of 16 roles; the two that changed went from Strong to Partial,
  none the other way ([M-121](../evidence/04-metric-ledger.md#m-121)).
- One run measured $0.0176 a role on average, against about $0.06–$0.14 for a full assessment
  ([M-122](../evidence/04-metric-ledger.md#m-122); one Beta run on 2026-12-10, a different system
  state from the October Live cost of assessing a job, [M-51](../evidence/04-metric-ledger.md#m-51)).

**The first real site search** returned 30 results, 25 open and 5 closed, and took 223 s for three
pages ([M-123](../evidence/04-metric-ledger.md#m-123)).

**Use before the one-page redesign** (my own requests, 2026-10-20 → 12-14): the compare page was
opened 0 times, and every apply kit for a Discover job was started from the job's own page, none
from Discover ([M-124](../evidence/04-metric-ledger.md#m-124)). Both buttons came off the cards.

**Employer names.** Before the fix, 135 openings on my account had no employer name
([M-125](../evidence/04-metric-ledger.md#m-125)).

**Throughput** ([M-08](../evidence/04-metric-ledger.md#m-08), [M-09](../evidence/04-metric-ledger.md#m-09)):
- The densest recorded 40-minute window holds **13** applications, and the busiest evening **16**.
- I had remembered "21 in about 40 minutes". The status history does not show it, so it stays as
  my own recollection, not a measurement.

## Limitations

- **Outcomes are not claimed.** Throughput is not success. Interviews and offers are not joined to
  anything the product did, and there is one user ([Product 05](../product/05-quality-and-measurement.md#what-is-not-measured)).
- **Kits read only Greenhouse forms.** Lever and Ashby get a résumé only. *Note, 2026-10-31: since
  2026-10-27 the person can add any form's questions by hand or in the application chat, which
  drafts answers with them; the kit still reads only Greenhouse forms ([A-40](../evidence/03-claim-index.md#a-40),
  [A-73](../evidence/03-claim-index.md#a-73)).*
- **The extension can't operate Greenhouse's searchable menus**, has only static tests, and its fill
  rate is unmeasured.
- **Discover's "Already applied" writes no status event**, so activity and Job Fit Performance
  undercount while Discover shows the opening as applied
  ([D-13](../evidence/05-discrepancies.md#d-13)).
- **Which interview round ended an application isn't tracked** (only whether it came before or after
  interviewing), and referrals aren't tracked ([A-42](../evidence/03-claim-index.md#a-42),
  [A-45](../evidence/03-claim-index.md#a-45)).
- **A remote role placed abroad can pass** Discover's Ashby screening; the fix is not on Live
  ([D-74](../evidence/05-discrepancies.md#d-74)).
- **The quick read was measured on one account's stored answers**, not fresh calls, and Optimize my
  search has no measured call yet.
- **The "recommended" tier** uses thresholds set on one person's profiles.

## What changed after learning from use

1. **"Never guess" moved upstream.** Title-only saves broke assessment, so the save step began
   asking for the posting. Today an unreadable opening can be kept, but it is never treated as read.
2. **Reach was measured before it was widened.** The 578 → 34 → 8 run showed whole employers missing,
   because their jobs sit on systems the first three ATS APIs don't cover. The fix added sources that
   respect robots.txt, not a scraper.
3. **Assessment and writing were separated** after discovery and assessment started writing résumés I
   hadn't asked for. Scheduled runs now assess only.
4. **Labels follow how the person thinks.** I filed employer rejections under "Declined", so the
   activity card counted none. The vocabulary changed; the counting rule didn't.
5. **The cost of a reading was cut at its source.** The first shortlist read every candidate in
   full. I called it "way too many jev calls" and asked whether a tenth would do. The replay showed
   it would for the shortlist's purpose, so the shortlist reads the quick way and a saved job is
   still read in full ([M-120](../evidence/04-metric-ledger.md#m-120)).
6. **Use decided what stayed on the page.** Compare and the kit button on Discover were never used
   ([M-124](../evidence/04-metric-ledger.md#m-124)), so the redesign took them off and gave the room
   to one search, Seen before and Optimize my search.
