# Architecture 05 — Discovery through application tracking

*Live `e900315` (2026-12-21) · narrative: [Applications 04](../applications/04-discovery-to-application.md) · case study: [04](../case-studies/04-connecting-discovery-to-application.md)*

```mermaid
flowchart TD
  PROF[/"Person edits the one search in place: roles, places and companies as chips; must, preference or unknown"/]:::human
  PROF --> RUN["Run: Search now, or Automatic search while switched on (daily or weekly); every 6 hours, a free read of the boards of companies it reads directly"]:::det
  RUN --> Q[Queries from roles, kinds of work and places; health and disability terms dropped]:::det
  Q --> SRC[[ATS public APIs; robots-permitted employer pages; public feeds; domain-limited web search]]:::ext
  Q --> SITE[["Job-board site search through Apify, where switched on: only the query is sent; one ledger row per search"]]:::ext
  Q --> IDX[[Hosted career-site index: admin account only, own monthly cap]]:::ext
  SITE -->|"a result is only a link: the posting is read on its board"| SRC
  SRC --> NAME["Employer name read from the board where the API leaves it out; unknown if the board can't be read"]:::det
  NAME --> NORM["Verify, normalize, de-duplicate: ids, requisitions, URLs; never merge two ATS ids; a page that opens unread is Not verified"]:::det
  IDX --> NORM
  NORM --> CLOSE[[Embeddings: closeness of title and opening to the person's roles, at least 0.5]]:::ext
  CLOSE --> PRAC["Practical rules: only a must against a stated fact excludes; only the listed titles if set; remote never assumed open; to-check list"]:::det
  PRAC --> EVID{{Jev on up to 6 requirement lines of readable postings: keep at least 0.5}}:::jev
  EVID --> TIER[Tier and priority; unread or unverified never recommended]:::det
  TIER --> OPEN[("Openings: one per posting, remembering every search that found it; closed only when the board answers without it")]:::store
  OPEN --> SHORT{{"Shortlist: Jev reads the strongest the quick way, within a count and a cost limit; the job is held, in no list until saved"}}:::jev
  OPEN --> DIALS["Dials: Recommended, Lower priority, Seen before (turned down, or applied and still going; possible reposts), then everything else"]:::det
  SHORT --> DIALS
  DIALS --> QUEUE[/"Person: Save, Save anyway, Not interested with a reason, Already applied"/]:::human
  OPEN -.->|"automatic runs only, at most 3 per run"| AUTO[Auto-assess for review; never write]:::det

  DIALS --> OPT[/"Person presses Optimize my search"/]:::human
  OPT --> OCOUNT["Code counts buckets, turn-downs and their reasons; each change it could make is numbered"]:::det
  OCOUNT --> OM(["Navi: one governed call suggests changes by number, with why; never shown the record"]):::model
  OM --> OPRESS[/"Person presses a suggestion: made through the search page's own edits"/]:::human
  OPRESS --> PROF

  QUEUE --> JOB[(Opportunity with frozen requirements; Needs details if unread)]:::store
  AUTO --> JOB
  JOB --> FIT[/"Person presses Assess my fit on the Job Fit tab"/]:::human
  FIT --> ASSESS[Assessment, see Architecture 03]:::det
  ASSESS --> CHAT[/"Person reviews requirements with Navi, optional"/]:::human
  CHAT -->|"a saved story: Jev reads it once, code applies it, no new assessment"| ASSESS
  CHAT --> WRITE[/"Person presses Write my résumé: résumé page, Apply's card or the list's menu; see Architecture 04"/]:::human
  ASSESS --> PRIO["Opportunities list by priority, read by code from the assessment in force: Apply now, Work on evidence, Low fit, Not assessed; fit label beside the title; kept with its basis"]:::det
  WRITE --> APPLY["Apply tab: résumé preview, application answers, Open application"]:::det
  APPLY --> KIT[Apply kit: read the Greenhouse form; code assigns each question's source]:::det
  KIT --> KJ{{Jev picks evidence per question}}:::jev
  KJ --> KM([Draft experience answers and a cover letter, enforced shape]):::model
  KM --> KADMIT[Flag unsupported figures, promises and commitments; EEO never filled, kept or sent]:::det
  KADMIT --> FILL[Extension fills fields and attaches the résumé; shows answers beside menus it cannot open]:::det

  APPLY -->|"kit page, a question's help link, or the Apply tab's chat"| AROLE(["Role read from the posting alone, kept; one question read into its parts"]):::model
  AROLE --> AJ{{"Jev picks claims per part: one example, chosen by the needs its sentences show; their stated reasons only where Jev reads them as reasons for this job"}}:::jev
  AJ --> AW(["Application chat writes the answer; never shown the record; every line cites its sources"]):::model
  AW --> ACHK{{"Jev checks each line; code reports unsupported lines, length and labels, never repairs"}}:::jev
  ACHK --> AUSE[/"Person presses Use this answer: into the kit field; nothing submitted"/]:::human
  AUSE --> FILL
  AW -.->|"told work gathered, offered once as an addition to the piece"| ASAVE[/"Person saves it to the record: see Architecture 02"/]:::human

  FILL --> SUBMIT[/Person answers eligibility, pay and EEO, picks menus, and submits on the employer's site/]:::human
  SUBMIT --> MARK[/"Person presses Mark as applied on the Apply tab, then sets later statuses"/]:::human
  MARK --> EVT[(Status events; undo is a new event; Rejected is distinct from Declined offer)]:::store
  EVT --> ACT[Activity card: applied, entered interviewing, rejected over 24 h, 7 d, 30 d, dated history only]:::det
  EVT --> PERF["Job Fit Performance: the fit kept when sent, beside the outcome from dated history; no model"]:::det
  MARK -.->|Interviewing| DAY[/"Person gives the interview day and time in the box under the status"/]:::human
  DAY --> UP[("Upcoming card: dated items soonest first; past dates and closed opportunities drop off; code only")]:::store
  DAY --> REM["Email reminders 24 h and 1 h before, Live only: Jev and code choose the prep, one call writes its words; sent on time without it if it fails"]:::det
  UP --> COACH["Interview coach: see Architecture 08"]:::det
  COACH -->|"debrief saved: the next interview's day"| UP

  QUEUE -.->|"known gap: Already applied writes no status event"| EVT

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

**Not shown.** For Lever and Ashby, and any form the kit can't read, the form-reading step is
skipped: the person adds the application's questions word for word, on the kit or in the
application chat, and the extension can't fill that form
([A-40](../evidence/03-claim-index.md#a-40)). The site search is on only where the host switches it
on and an Apify token is stored ([A-142](../evidence/03-claim-index.md#a-142)).

**What to notice:**
- **No language model screens or ranks.** Screening, the shortlist's quick read, the dials and the
  priority list are Jev's and code's ([A-143](../evidence/03-claim-index.md#a-143),
  [A-145](../evidence/03-claim-index.md#a-145), [A-148](../evidence/03-claim-index.md#a-148)). The
  one model call on Discover, Optimize my search, only suggests: each change is the person's press
  through the page's own edits ([A-146](../evidence/03-claim-index.md#a-146)).
- **A search result is only a link.** Whether a job meets the filters, and who the employer is, are
  read from the employer's own posting on its board ([A-142](../evidence/03-claim-index.md#a-142),
  [A-147](../evidence/03-claim-index.md#a-147)).
- **One search, one page.** Several searches were merged into one, never deleted
  ([A-144](../evidence/03-claim-index.md#a-144)).
- The application chat's writer is never shown the record; Jev chooses what it may cite and checks
  every line, and code reports what fails ([A-73](../evidence/03-claim-index.md#a-73)). Nothing on
  this path submits an application. The Apply tab's *Mark as applied* is the one press that says it
  was sent ([A-140](../evidence/03-claim-index.md#a-140)).
- A gap's saved story updates the job's reading without assessing again
  ([A-81](../evidence/03-claim-index.md#a-81)).
- The list's priority is read by code from the assessment in force and kept with its basis. It
  replaced the pane labels *Ready to apply* / *N gaps* on 2026-12-08
  ([A-148](../evidence/03-claim-index.md#a-148); [A-79](../evidence/03-claim-index.md#a-79)
  superseded). The list counts requirements to review, not themes
  ([A-78](../evidence/03-claim-index.md#a-78)).
- Interview days and times come only from the person, or from a debrief they save; code orders
  them, and reminders go only where the host switches them on
  ([A-72](../evidence/03-claim-index.md#a-72), [A-151](../evidence/03-claim-index.md#a-151)).
- **One dotted edge is a known gap.** Discover's *Already applied* writes no status event, so the
  activity card and Job Fit Performance never count it ([D-13](../evidence/05-discrepancies.md#d-13)).
