# Glossary

Terms used across the portfolio, in plain language.

## The product

| Term | Meaning |
|---|---|
| **Career record** | Everything the person has approved about their career, organized by role |
| **Role** | One job: an employer plus a title, with dates. Every piece of evidence belongs to exactly one role |
| **Fragment / story / piece** | A *fragment* is one thing the person added. A *story* is fragments about the same piece of work, glued together within one role. A *piece* is one item of the person's work as stored (a fragment or a story); search reads it sentence by sentence |
| **Claim / span** | A claim is one assertion stored as a *span*: an exact substring of the person's own text |
| **Proposal** | Anything not yet true: a chat suggestion, a parsed résumé, a draft, a statement a connected assistant queued. Only a person's press turns a proposal into evidence; the few named exceptions are listed in [Knowledge 02](knowledge/02-admission-and-acceptance.md#every-way-in) |
| **Change Document** | The single, contract-checked record through which evidence is added, composed, retired or (once) respelled |
| **RESPELL** | The fourth kind of Change Document, used once: the record's British spellings written again in US spelling as new rows, the old rows retired, on the owner's written approval |
| **Flag** | A marker on a story that generalizes without an instance ("viewed problems as systems"). Flagged stories are not used on résumés; the person can flag or unflag |
| **Project (of a piece)** | The project, product, system or initiative a piece of work was part of, and when it ran. Kept beside the piece, outside its evidence text; "I don't remember" is kept as a placeholder to ask about again |
| **Same work / merge card** | *Same work*: Jev's reading that what the person is telling describes a piece already on their record, so Navi writes the new detail onto that piece. A *merge card* joins two pieces of the same work into one at the person's Save |
| **Search my record for this** | A search on a save card: the five pieces closest by meaning to what it would add, each with Jev's reading, as a percent match, of whether it already says it. It reports; it never blocks Save |
| **Assistant submission** | A statement a connected assistant queued for the person's record. It is not evidence. On their own page the person approves it under a job, declines it, or approves all pending; *Update existing record* retires the records it would replace, only on their press |
| **Growth area** | Something the person says they haven't done. Kept on its own list; never evidence |
| **Growth action plan** | For one Growth item: an outcome that would get the person evidence of it, plus milestones. Suggested by Navi, decided by the person; never evidence |
| **Milestone** | One small step of a Growth plan, in order, with an optional date |
| **Requirement** (also *demand*) | One line of a job posting that asks for something |
| **Fact to confirm** | A requirement about the person's situation (degree, location, eligibility, bare years), not read against evidence |
| **Assess my fit** (*Chart My Course* in earlier versions) | The assessment of one job, pressed on its Job Fit tab: each requirement marked *strong*, *light* or *missing* by code, embeddings and Jev. Two model steps the owner chose read the posting: requirement division, and the reading of what the role is looking for. A few pages still say Chart My Course |
| **Chart a course** | The first-steps name for assessing a person's first job while their history is still being added: the posting is read as soon as it is saved, and the fit starts when the history's save finishes ([A-155](evidence/03-claim-index.md#a-155)) |
| **Requirement division** | One of those steps: one small model call reads a long requirement line that lists several asks into separate asks, kept only if made of the line's own words |
| **What the role is looking for** (job summary) | The other step: one model reading of the posting alone, never the person's record, once per posting. A summary, the problems the role is hired to solve, and what the company, the recruiter and the hiring manager each look for. It leads the Job Fit tab |
| **Tier / requirement order** | A requirement's *tier* (required, nice to have, responsibility, aside) is read by rules from the posting. Inside the posting's own Required and Nice-to-have groups, the job-summary reading sets the order; where a posting has no such split, the order is marked an estimate. The order feeds the résumé |
| **Direct / related evidence** | *Direct*: a story Jev reads as establishing a requirement. *Related*: for a requirement no story was chosen for, a story a hiring manager would likely count as transferable experience. Related evidence can reach the résumé, marked as related, and never counts as covering the requirement |
| **Ten-year rule** | A role that ended more than ten years ago never counts toward a requirement in the résumé review's standing or in Navi. Job Fit does not apply it |
| **Gap / optional** | A *gap* is a light or missing requirement a reader persona would likely pass on; once a reader has read the résumé, what it read short and material. Everything else short is *optional* ("could be stronger"). A gap the person accepts as it stands needs no more review and does not change the fit |
| **Deal-breaker** | A missing requirement where Jev's "would pass" probability is at least 0.6 |
| **Theme** | Related gaps asked about as one conversation, and counted as one gap on the résumé and review pages and in the chat; each requirement is still tracked on its own |
| **Pane label** (superseded) | What an opportunity card said before applying, "Ready to apply" or "N gaps", until the priority list replaced the pane's labels and views on 2026-12-08 |
| **Priority list** | The opportunities list, grouped by application priority: *Apply now*, *Work on evidence* ("N requirements to review"), *Low fit* and *Not assessed*, with applied and closed opportunities under their own headings |
| **Fit label** | *Strong fit*, *Partial fit* or *Weak fit* beside a job's title, read from the assessment alone, so a job can be Ready to apply and Partial fit |
| **Job Fit tab / Apply tab** | The two tabs of an opportunity. *Job Fit* shows what the role is looking for, the fit summary and each requirement with its evidence. *Apply* holds the résumé, the application answers, *Open application* and *Mark as applied* |
| **Review with Navi** | The press on a requirement not yet established that opens the job's chat with Navi pinned to that requirement |
| **What I need from you** | The last section of every reply in a job's chat: the one question or press Navi needs from the person |
| **Must-have checklist / risk** | Once a reader has read the résumé, its call worded as a likelihood and the list of its must-haves, met or not, fixed at its first decided reading. The *risk* says in words how much of the list is not covered (low risk, high risk, a stretch) |
| **OK to cut / Keep** | The person's choice for an optional requirement the résumé speaks to: whether its bullets may give way to a Navi bullet past the page limit |
| **Navi's bullet / Use it** | One résumé bullet Navi drafts in the job's chat from a piece of the record. *Use it* puts it on the résumé as the person's own edit. It does not pass through the writer or the editor |
| **Write my résumé** / **Write a new résumé** | The presses that start a résumé (*Write the résumé* in earlier versions). Nothing writes one without them. A new résumé keeps the person's own bullets and the readers' must-haves |
| **Selector / writer / editor** | The three language-model roles in writing résumé bullets. The selector picks stories by number against the requirements; the writer writes each bullet as its finished line from the picked stories only; the editor corrects wording through a code gate, in one pass |
| **Subheadings** | Headings that group a long role's bullets (five or more) under what the posting asks. They are set in ten steps after the bullets are written and before the editor's one pass |
| **Speed route** | The résumé changes of 2026-10-29 (`77acb9c`, on Live from 2026-10-30) that write each bullet as its finished line and run the summaries' brief, plain words and Jev classes beside the bullets, at low reasoning ([DEC-55](product/07-decision-log.md#dec-55), [DEC-59](product/07-decision-log.md#dec-59), [A-88](evidence/03-claim-index.md#a-88), [M-60](evidence/04-metric-ledger.md#m-60)) |
| **Page fit** | Cutting the least valuable bullets until the résumé prints on two pages, measured on the printed PDF, after the editor's pass |
| **Written checks** | Three checks code reads in a résumé's finished lines, beside the page length: no first person, a summary under every role, and the editor's reading finished. They only report |
| **Positioning brief** | What the résumé summaries are written from: a planner reads the posting and the person's matched stories and writes the assertions a summary should make, each citing stories. The summary writers read the brief, never the posting |
| **Plain words** | Stories restated in plain language, ten at a time, for the summary planner and writers to read. Kept for reuse. Jev always reads the original stories |
| **Career journey** | One paragraph about the whole career and one per role, written by a model from the person's stories when none is saved; read by the résumé summaries. Derived text, never evidence |
| **Readers** (reviewer seats, personas) | Two model calls that read a finished résumé as a "recruiter" and a "hiring manager", only when the person presses for them. They are model personas, **not people** |
| **Fix** | A person-pressed repair of one résumé line (or, on older résumés, a summary), checked by code and re-reviewed |
| **Red button** | The button shown where a résumé summary is missing; pressing it writes only that summary, and nothing is reviewed again |
| **`UNGROUNDED`** | The state every Live résumé bullet and summary is stored in: no code has checked its wording clause by clause against the evidence |
| **Quick add** | Saving a job posting by pasting it |
| **Apply kit** | For a Greenhouse application form: each question sorted by source (profile, résumé, drafted from evidence, the person's own answer, voluntary). For other forms the person adds the questions |
| **Application chat** | The chat for one opportunity's application. It answers the application's questions with the person, from claims Jev picks per part of a question, and offers what they tell for their record. *Use this answer* fills the kit field; nothing is submitted |
| **Interview coach** | The chat for one opportunity's interviews, leading Interview Prep. It reads the role first, plans what to prepare, drafts answers only from verified claims, and practices with the person |
| **Role reading** | A model's reading of a posting on its own, with nothing of the person's record: why the role exists, its problems and outcomes, hiring signals, what is unknown, and what an interview stage is likely to establish. A finding is "stated" only if code finds its quote in the posting |
| **Claim** (interview coach, application chat) | One sentence of the person's record that Jev read as showing what an answer must establish. The only facts a draft may state. Not the same as a *claim* in the career record |
| **Footnote** | The mark on every line of a coach draft that shows the exact words it rests on, their role, and whether Jev reads them as establishing the line |
| **Told work** | What the person tells the coach or the application chat about their own work. Used as their words in the answer. The coach parses it into pieces of work, looks for each on the record, and offers to reuse, amend or add; nothing is saved without the person's press |
| **Upcoming card** | A card on My Journey listing every date still ahead, soonest first: what the person adds, an opportunity's interview day and time, a recorded conversation's next step |
| **Interview reminders** | Emails 24 hours and 1 hour before an interview with a time, carrying what to prepare. Switched on for Live only |
| **Mark as applied** | The one press on the Apply tab that says an application was sent. Opening the employer's page marks nothing |
| **Job Fit Performance** | A view on Your career that sets each application's fit beside what happened to it. It predicts nothing |
| **Example walkthrough** | A separate preview account with an invented person and a sample posting, labeled "(sample)", for showing the Opportunities workspace without a real record |
| **Looking-for questions** | Navi's four questions while an imported résumé saves: kinds of workplace, relocation, what brings them, pay range. A skipped question is unknown, never "no" |
| **Site search** | Where switched on, Discover's `site:` searches of job boards, the kind a person would type into a search engine. A result is only a link; the filters apply to the employer's own posting |
| **Shortlist / quick read** | Discover reads its strongest candidates against every requirement *the quick way*: Jev asks about each requirement against its closest stories, a few at a time, and stops at the first that establishes it |
| **Seen before** | Discover's group for openings the person turned down or applied to, labeled with what was done. *Found earlier* tags an opening an earlier search found |
| **Optimize my search** | Navi reads what got through a search and suggests changes, each a card that makes the change only on the person's press |
| **ATS** | Applicant-tracking system (Greenhouse, Lever, Ashby, Workday…), where employers post jobs and receive applications |
| **Opportunity** | A job the person saved or found, with its assessment, résumé, application and interviews |

## The machinery

| Term | Meaning |
|---|---|
| **Jev** | A hosted probability model (TypeSafe's Jev). It is asked fixed, typed yes/no questions ("does this sentence establish this requirement?") and returns a probability. Thresholds live in code. Priced per input token |
| **Language model** | Since 2026-12-11, Claude Sonnet 5.5 (the default for every task without an assigned model) or Claude Haiku 5.5 (the tasks assigned to it). Figures dated earlier refer to gpt-5-mini, the default then, and gpt-5 for measurement. Used to write and reason. Embeddings come from OpenAI |
| **Default model / host setting** | The model a task with no assignment runs on. It is a *host setting*: a value on the server, changed without a code change or a new document version |
| **Embedding similarity** (cosine) | A numeric closeness between two texts, used to shortlist candidates before Jev or a person decides |
| **Depth** (retrieval) | How far down a ranked list you must read to keep every piece in a reference set |
| **Governed stage / policy document** | Every model call runs under a named stage with a versioned prompt document; changing it creates a new version |
| **Model assignments** | The governed document that says which model each task calls, and why. A task it does not name runs on the default model |
| **Queue of two** | Background model work runs two pieces at a time for everybody together, never more than two for one person, with people taking turns |
| **Draft service** | The one service every caller uses to start a résumé: it checks for a run in flight, the assessment and the posting before any writing starts |
| **Bullets written and wasted** | An observability count, per résumé and added up, of the bullets the writer wrote and what became of each (printed, merged, cut for the page, refused by checks) |
| **Grounding** (clause-level / assertion-level) | Checking written text against the evidence. *Assertion-level* splits a sentence into assertions and checks each. Used for measurement, not on Live résumés |
| **Noise floor / null model** | How much a measurement moves when nothing changed. A difference smaller than that is not an improvement |
| **Constitutional gates** | Pass/fail rules (no invented figures, no cross-role claims) checked before any quality comparison |
| **Row-level security (RLS)** / **tenancy** | The database itself filters every row to the signed-in account, so one person's data can't be read or written by another |
| **Contract tests** | Tests that pin a rule (a boundary, a "no model here") rather than a feature |
| **Clean-room test** | A test that boots the application with the earlier codebase made unimportable |
| **MCP** | Model Context Protocol. A connected ChatGPT reads the person's record through eight read-only tools and, only if the person allowed submitting on the consent page, queues statements for their approval through a ninth |
| **Navi** | The chat's name in the app since 2026-10-30: replies are labeled Navi, the person's messages You. Called the "evidence chat" in code and "Career Chat" in the read-layer work |
| **CN tab / chat rail** | The tab on the right of every page that opens Navi in a side rail (the whole screen on a phone), for the page you are on |
| **Page chat** | The chat the tab opens: an opportunity's own chat by stage (gaps, application, interview coach), Navi on Growth, or the general chat |
| **Read layer / read operation** | The read-only operations Career Chat uses to answer questions about the account. Jev chooses which ones a message needs; code runs them |
| **`RECORDS`** | The part of a chat call that holds what was read for this message, with code's counts and whose each record is |
| **Citation** (in Navi's replies) | A quote of three or more words found in exactly one piece shown to the call, turned by code into a numbered link that opens that record |
| **Tracked changes** | How a correction card shows a piece: words coming out struck through, words going in highlighted, compared word by word by code |
| **Authority label** | Whose a record is (your record, the employer's words, a simulated reviewer's assessment, unverified research, …), said with every record the chat reads |
| **Living résumé** | A public link (formerly "Share my career conversation") where anyone can ask about the owner's career or paste a posting, answered only from what the owner chose to share |
| **Share your living résumé** | The one Sharing screen where a link is made: which roles it can talk about (with a preview of exactly what each shares), who it is for, and how long it stays open. It replaced *Make a link* on 2026-12-14 |
| **Situational interpretation** | A living-résumé answer to "what would they do if…", built from comparable recorded decisions, labeled as an inference and never stored as evidence |
| **Pattern strength** | How well recorded decisions support an interpretation: strong, limited, mixed or none |
| **Portfolio artifact** | One section or release of a GitHub repository the owner approved, pinned to the commit read, served only if made public. It shows work; it is never evidence |
| **Portfolio link** | An owner-approved tie between an artifact and one piece of evidence; Jev may suggest it |
| **Sharing level** | What an approved repository is for: private to me, Career Navigator preparation (not yet used), or the living résumé (public) |

## Process and history

| Term | Meaning |
|---|---|
| **Beta / Live** | Two environments on the same host. Every change goes to Beta first. They ran the same code from 2026-10-21 to 10-27; from 2026-10-28 to 2026-12-14 Live was its own line without the Beta-only labs; since 2026-12-14 they share one branch line again: a change runs on Beta first, and Live takes the same commits on the owner's word |
| **Beta-only labs** (historical) | Writing measurements, career themes, major outcomes and the evidence timeline: features that ran only on Beta, removed when Beta moved onto Live's code on 2026-12-14 and kept only on branches |
| **`live-approved`** (historical) | The branch Live deployed from until 2026-10-25: commits the product owner approved after using them on Beta |
| **Live branch** (`live-chat-reads`, `live-summaries`, `live-kept`) (historical) | From 2026-10-28 to 2026-12-14, the branch for one Live release, rebuilt from Beta's approved commits by cherry-pick |
| **Release gate** | The step between Beta and Live: the product owner uses the change, then approves it |
| **Earlier build ("beta4")** | The previous codebase (2026-08-06 → 10-02), described by the 2026-09-30 retrospective |
| **Extraction** | The 2026-10-03 rebuild into a clean application that migrated only what was understood |
| **QC-1** | An August 2026 quality investigation of the earlier build's canonicalization step |
| **Canonicalization / admission yield** (historical) | In the earlier build, turning raw evidence into standard career statements (*projections*). *Admission yield* is the share of proposed statements accepted |
| **Observatory** | A short-lived separate measurement tool (2026-08-13) that reproduced QC-1 |
| **Session record** | A measurement recorded in project notes during a working session, not in a commit or document. Always labeled |
| **Working rules** | The owner's rules for the implementation agents. Three are in the repository's agent instructions (`CLAUDE.md`); the rest are in the agents' memory notes, outside the repository |
| **Known failures** | Test failures that also fail on unchanged Live code against the local test database, carried through recorded full-suite runs with their cause unrecorded |
