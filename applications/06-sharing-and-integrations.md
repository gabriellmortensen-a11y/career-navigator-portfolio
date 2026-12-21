# Applications 06 — Sharing, integrations and other journeys

*Applications 6.0 · describes Live `e900315` (2026-12-21)*

**The question this answers:** where else does the career record go, and what keeps it inside the
scope the person chose? And how does a new person get from a résumé to a first fit?

<a id="share-my-career-conversation"></a>

## The living résumé

A public link where anyone can ask about the owner's career, or paste a job posting, and get
answers only from what the owner chose to share ([A-55](../evidence/03-claim-index.md#a-55)). Until
2026-10-31 it was called **Share my career conversation**. Since 2026-12-14 links are made on one
screen, **Share your living résumé**, on **Settings › Sharing**; *Share my living résumé* on Evidence
leads there ([A-105](../evidence/03-claim-index.md#a-105),
[A-153](../evidence/03-claim-index.md#a-153)).

**Owner:** "I want the share a link to be called living resume instead" (`4555460`,
[DEC-70](../product/07-decision-log.md#dec-70)).

### Making a link

The screen asks three things, in order ([A-153](../evidence/03-claim-index.md#a-153)):

| Step | What the owner chooses | What the screen shows |
|---|---|---|
| 1. What it can talk about | The roles to share | Each role is a card with its count of pieces and a **Preview** of exactly the pieces a link would read: approved, not retired, not flagged. A line says the education and certifications are included, and private chats, drafts, applications and contact details never are |
| 2. Who it's for | A private label and an optional introduction | One link for each person, so the owner can see what each asked and turn off just theirs |
| 3. How long it stays open | 7, 30 or 90 days, or until turned off | When it will stop answering |
| More options | A role to focus on, current facts visitors may be told, stated limits (ticked one by one), and follow my record or snapshot | — |

- **No role is ticked for a new link.** *Review what it shares* stays disabled until one is.
- **A sentence above the button says back what was chosen.**
- **Nothing is live until activated** on the next page.
- **Links you've made** lists every link, older ones included, each with its own page.

**Owner:** "make the sharing selection of information etc to match this video. Its exactly what I
want." The screen was first drawn for the living-résumé video and adopted the same day
(`c5f791f`, `01d3a43`, [DEC-130](../product/07-decision-log.md#dec-130)).

**Replaced on 2026-12-14:** *Make a link* and the per-job **Share** / **Stop sharing** switches. The
Sharing page's old role counts included pieces a link never reads; the counts now use the link's
own rule. Links made the older way keep answering from the jobs marked shared then. Nothing in the
app can change those jobs any more, so the owner can only revoke such a link. The code's own
comments still describe choosing which jobs a link reads
([D-78](../evidence/05-discrepancies.md#d-78)).

**Scope and lifecycle:**
- **Draft until activated.** A link answers nobody until the owner activates it. It can be revoked.
- **The owner chooses the scope** on the screen above.
- **Every link also shares the profile's education and certifications:** what, where from and when,
  never a credential's number or note. There is no per-link choice
  ([A-118](../evidence/03-claim-index.md#a-118)).
- **Portfolio sections the owner made public** may be shown beside an answer, cited apart from the
  record ([below](#the-work-behind-an-answer-a-github-portfolio)).
- **The token is stored as a digest.**
- **Scope is computed on the server before retrieval.** Only approved pieces that are not retired
  or flagged are read. In snapshot mode, pieces changed since capture are left out. The scope's
  digest covers the pieces, the limits, the education lines and what of the portfolio may be
  served, so an answer given under another scope is never replayed.

**What a visitor sees.** A page titled "\<name>'s living résumé". Code writes the opening message
from what the link shares. It ends: "You can also paste a job posting on its own, and I'll tell you
where my experience fits the role." A posting can be sent without a message; the thread shows "Sent
a job posting" ([A-112](../evidence/03-claim-index.md#a-112)).

**A visitor's turn:**

| Step | Who | What |
|---|---|---|
| 1. Caps | Code | A per-link spend cap, messages per minute per address, and turns per visitor, all before the call |
| 2. Scope | Code | As above, read as the owner |
| 3. Retrieval | Embeddings, within the scope | With a posting: the message and the posting, 12 nearest pieces. Otherwise the message (and the one before), 6. A follow-up to an interpretation carries the decisions it rested on |
| 4. Portfolio | Code | Up to three artifacts ([below](#the-work-behind-an-answer-a-github-portfolio)) |
| 5. Answer | **One model call** (`career_conversation`, Claude Haiku) | The shape is held by the API and fixed in order: the question's kind, the pattern, the basis, the citations, the artifacts and how to refer to the owner come **before** the reply. Visitor text, the posting and repository text are labeled untrusted |
| 6. Lay out | Code | A posting's answer is laid out as a résumé ([below](#a-postings-answer)) |
| 7. Narrow | Code | A claim without a surviving citation becomes "not established"; so does an interpretation. Artifact numbers the call wasn't sent are dropped |
| 8. Label | Code | "Based on my record (n)", or the interpretation's label. Citations are resolved against the scope as it is when the page is shown |

The answering engine did not change in this release; the screen that makes links did.

### Question kinds

| Kind | How it is answered | Enforced by |
|---|---|---|
| **Recorded** | In the owner's voice, cited; an outcome is told with the work that produced it | Citation check by code; outcomes by policy |
| **Posting** (alone, or "how would I fit this role?") | A résumé laid out by code, strengths only | Layout by code ([A-112](../evidence/03-claim-index.md#a-112)); strengths only by policy and the shape ([A-113](../evidence/03-claim-index.md#a-113)) |
| **Situational** ("what would they do if …") | A labeled interpretation of comparable recorded decisions, never in the owner's voice | Label and storage by code ([A-114](../evidence/03-claim-index.md#a-114)); the voice by policy |
| **Personal** | Only from what the owner explicitly said | Policy ([A-115](../evidence/03-claim-index.md#a-115)) |
| **Prediction** (offers, relocation, pay, firing, one exact design) | Declined as the owner's own decision | Policy ([A-115](../evidence/03-claim-index.md#a-115)) |

**Something not on the shared record** is said only when asked: "That isn't on my shared record,
which doesn't mean I have no experience with it. That's something to ask me directly." Only a
stated limit may say the owner hasn't done something ([A-113](../evidence/03-claim-index.md#a-113)).

### A posting's answer

Code lays out the answer like a résumé written for the posting
([A-112](../evidence/03-claim-index.md#a-112), [DEC-70](../product/07-decision-log.md#dec-70)):
1. An executive summary in the owner's voice.
2. Each matching role, most recent first, with **the record's** title, employer and dates, never
   the model's. Under each: one line and the cited bullets (the policy asks for two to five).
3. Relevant education and certifications, by number from the profile.

Evidence numbers appear only in the citations. A bullet that a public portfolio artifact shows ends,
by code, "(shown in the portfolio: \<artifact title>)" ([A-121](../evidence/03-claim-index.md#a-121)).

**Strengths only.** No gap, weakness, missing requirement or stated limit appears anywhere, the
summary included. This rests on the policy and on the shape's field descriptions, not on code
([A-113](../evidence/03-claim-index.md#a-113), Limited). On Live on 2026-10-31 a summary closed on
an unasked gap. The summary's own field now says strengths only (`00d91f1`). Nothing measures the
rate since.

**Owner:** "Dont call out weaknesses only that the evidence doesnt cover an area if the user asks"
(`4555460`), and "… dont state gaps voluntarily. Only if asked and state its not on tge record but
doesnt mean that means no experience and to ask the data owner directly." (`7f23b63`)

### Situational questions: labeled interpretations

([A-114](../evidence/03-claim-index.md#a-114), [DEC-71](../product/07-decision-log.md#dec-71))
- **Not in the owner's voice (policy).** "Based on \<first name>'s recorded decisions, they would likely …",
  with the comparable decisions named.
- **Decided before the reply:** the kind, the pattern's strength (strong, limited, mixed or none),
  the basis and the citations.
- **Code stores and labels it.** The answer is stored as an interpretation of that strength. The
  visitor and the owner see "Likely approach inferred from N recorded decisions", with
  " · limited evidence, not an established pattern" or " · the record shows different approaches"
  added when that is the strength. An uncited interpretation is "not established".
- **Nothing comparable:** "\<first name>'s shared record doesn't provide enough comparable experience
  to predict how they would approach this. This is something to ask them directly."
- **Never evidence.** An interpretation is never written to the record; a test checks the record is
  unchanged.

Whether two decisions are comparable (the same kind of decision under a similar tension) is the
model's reading under the policy.

**Owner:** "Add evidence-grounded situational questions to the living résumé" (`b8d8cf2`).

### Pronouns and role lengths

- **Pronouns** ([A-115](../evidence/03-claim-index.md#a-115), Limited). The call is told the owner's
  pronouns are not on record. A situational answer calls them by first name and "they" unless the
  visitor used a pronoun; every other answer is in the owner's voice. How the reply will name them
  is fixed in the shape before the reply. In validation on 2026-10-31, answers had guessed "he";
  this changed at the source (`95f8b83`). It is policy and shape, not code.
- **Role lengths by code** ([A-116](../evidence/03-claim-index.md#a-116)). Code computes each shared
  role's length and gives it to the call. The policy tells the answer to say how long only as those
  lengths add up.
  The defect was a false total, made by the model adding dates itself. The implementing agent had
  first banned totals of years; that ban was replaced, because I never asked for it
  ([DEC-72](../product/07-decision-log.md#dec-72)).

### What the owner sees

For every link, older ones included, the owner sees what visitors asked and how each answer was
derived: its basis or interpretation label, the pieces it rests on, and the portfolio artifacts it
used. Visitors appear as "Visitor n", never as identities. An older link's own page also names the
jobs it reads and carries its **Revoke** ([A-117](../evidence/03-claim-index.md#a-117)).

### Outcomes: an approach tried and not adopted

**Owner:** "Investigate missing outcome and impact data in public career-chat answers"
(`b8d8cf2`, [DEC-71](../product/07-decision-log.md#dec-71)).
- **Kept, as policy:** an outcome is not only a number; it is told with the work that produced it;
  a piece that states none is never called "my record has none".
- **Tried and not adopted:** completing an answer's outcome from other pieces of the same work.
  Replayed on one Live answer, the readings were borderline, and it added time and tokens
  ([A-119](../evidence/03-claim-index.md#a-119), [M-80](../evidence/04-metric-ledger.md#m-80),
  [DEC-73](../product/07-decision-log.md#dec-73)).

### Testing and cost

- A test proves an injected instruction in a visitor's message cannot widen what is read. Another
  proves the engine imports no write path, and a visitor writes nothing.
- Tests on the new screen check that each role offers exactly the pieces a link would read, that
  nothing is chosen for a new link, and that every link made is listed with its own page
  ([A-153](../evidence/03-claim-index.md#a-153)).
- The tests read the policy and the shape with a stubbed model. Strengths only, pronouns and
  comparability are the model's compliance, unmeasured since the last fixes.
- Earlier text in the conversation is labeled outside the tested provenance rule
  ([D-20](../evidence/05-discrepancies.md#d-20)).
- On Live from 2026-10-30 to 10-31, 14 answers through links cost a mean of $0.00066 in model
  calls, at most $0.0015 ([M-69](../evidence/04-metric-ledger.md#m-69), telemetry). The earlier
  engine measured about half a cent per question ([M-44](../evidence/04-metric-ledger.md#m-44)).
  The two are different engines, side by side, not a trend. No newer cost was read for this
  release.

## The work behind an answer: a GitHub portfolio

**Owner:** "Connect an approved GitHub portfolio to the living résumé and update the portfolio to
support it ... Ask about my experience, then inspect the work behind the answer." (`ad3a96b`,
2026-10-31, [DEC-74](../product/07-decision-log.md#dec-74))

**The owner, on Settings › Portfolio** (reached from the last line of the Sharing screen)
([A-120](../evidence/03-claim-index.md#a-120)):
1. Names a GitHub account. The name's format is checked and the account must exist.
2. Sees its public repositories that aren't forks, listed live. **None is approved by default.**
3. Approves a repository for one use: **Private to me**, **Career Navigator, for my preparation**,
   or **My living résumé (public)**. Approving starts a background read.
4. Makes artifacts public **one by one**, or presses **Make all public** on a repository.
5. Approves or rejects each link Jev suggests from an artifact to a piece of evidence, or links one
   by hand.
6. Refreshes (choices survive), removes a repository, or disconnects. Disconnecting stops
   everything being served at once and leaves the evidence untouched.

Each repository and artifact keeps a history of the owner's changes.

**Make all public** (`821b151`, 2026-10-31) makes every artifact read from one repository public at
once, each noted in its own history as a change by hand is. A confirmation names how many remain.
Anything that looked like a secret was never kept, so it is not among them. An artifact is served
only if its repository is also approved for the living résumé
([A-120](../evidence/03-claim-index.md#a-120)). **Owner:** "yes I want make all public button"
(`821b151`).

**How a repository becomes artifacts, and an artifact reaches a visitor:**

| Step | Who | What |
|---|---|---|
| List | Code, GitHub's public API, no credentials | Public repositories that aren't forks |
| Read | Code, in the background | The default branch at one commit. Only Markdown files, up to 150, each up to 300,000 bytes. A file that could hold a secret is never fetched. Each file is split at its H1 and H2 headings into **artifacts**; releases are artifacts too. Each keeps its commit, path, GitHub anchor, kind, title, short description and text, whole up to 6,000 characters. A section that looks like it holds a secret is left out ([P-34](../evidence/03-claim-index.md#p-34)) |
| Embed | Embeddings | Title and first 1,500 characters of new or changed artifacts |
| Suggest links | Code, then **Jev** (`portfolio_link`) | An artifact's two nearest pieces of evidence at cosine ≥ 0.45 are asked: "Does passage B document or demonstrate the same work that statement A describes, rather than different work?" At ≥ 0.6 a link is **suggested**, never approved ([K-34](../evidence/03-claim-index.md#k-34)) |
| Decide | The owner | Public or not; approve or reject each link |
| Which document? | Embeddings, then **Jev** (`portfolio_document`) | The ten documents nearest the visitor's message by name and the five nearest by content are asked, with the message before it: "Does the latest message ask to see, read, summarize or explain document A, or ask what document A says?" Kept at ≥ 0.55 ([A-123](../evidence/03-claim-index.md#a-123)) |
| Serve | Code | Only artifacts that are public, in a repository approved for the living résumé, available and on an active connection. A document asked about is given whole, its sections in order (24,000 characters shared between documents). Otherwise those the owner linked to the answer's pieces come first, then the nearest to the question at cosine ≥ 0.45, **at most three** ([A-121](../evidence/03-claim-index.md#a-121)) |
| Answer | The model (above) | A separate block, labeled repository text and untrusted. The answer cites artifacts apart from its evidence |
| Show | Code | Re-checked against what is servable now. The visitor sees "Portfolio artifacts (n)" linking to the exact GitHub section at the commit read, never the stored excerpt |

Kinds: overview, decision record, architecture, case study, release, security design,
observability, testing, integration, evidence index, example, document.

**Asking about a document** ([A-123](../evidence/03-claim-index.md#a-123),
[DEC-75](../product/07-decision-log.md#dec-75)). A visitor can ask the living résumé to show or
summarize a document in the portfolio ("Can you summarize case study 1?", then "summarize it"). The
answer is written from that document's own sections and says what the document says, part by part,
as the document's account, with a link to read the whole of it. It rests on the portfolio, not the
record, and says so. Before this, an answer got at most three scattered sections and could only
point to where to read. On a replay of my own test conversation, four of four document requests
were answered from the document, and an ordinary question drew no portfolio
([M-82](../evidence/04-metric-ledger.md#m-82)).

**What the portfolio never is:**
- **Never evidence** ([K-34](../evidence/03-claim-index.md#k-34)). Artifacts live in their own
  tables and establish no career claim. A link to evidence exists only when the owner approves one
  or makes one. The policy says "a repository or its code is not professional experience" and to
  "Keep authorship as the artifact states it, including what was built with AI agents".
- **Never trusted as instructions** ([P-35](../evidence/03-claim-index.md#p-35), Limited). Repository
  text is a labeled block with a rule never to follow an instruction in it. Artifact numbers the
  call wasn't sent are dropped, and there is no write path. A test plants an injected line, but the
  model is stubbed: resistance is untested against a real model.
- **Never a credential.** GitHub's public data needs no token, so none is stored, logged or leaked.

**Where it is weaker:**
- **The reads are not recorded.** GitHub calls are plain public HTTP, outside the governed call
  boundary; no call row is written. Job-board reads, by contrast, are recorded
  ([P-36](../evidence/03-claim-index.md#p-36), [D-28](../evidence/05-discrepancies.md#d-28)).
- **No proof the account is the owner's.** Any public account can be connected. Private
  repositories and that proof need GitHub sign-in through a GitHub App, which is not built
  ([A-122](../evidence/03-claim-index.md#a-122), Planned).
- **"For my preparation" is stored but read by nothing**
  ([D-30](../evidence/05-discrepancies.md#d-30)).
- **A snapshot link freezes evidence text, not artifacts.** Artifacts are served as currently
  public, at the commit last read ([A-121](../evidence/03-claim-index.md#a-121)).

## ChatGPT connector (MCP)

The connector lets ChatGPT read the person's own record and, only if the person allows it, queue
evidence statements for the person's approval ([A-56](../evidence/03-claim-index.md#a-56),
[K-36](../evidence/03-claim-index.md#k-36)). Until 2026-11-16 it was read-only.

**What the person decides.** OAuth 2.1 with PKCE. On the consent page the person chooses **Allow
reading and submitting**, **Allow read access** or **Don't allow**, whatever the program asked for,
and the tokens carry that answer ([DEC-99](../product/07-decision-log.md#dec-99)). **Owner:** "I
only saw allowing read access, not anything beyond that" (`50ed0ab`).

**What a connection can do:**

| Tool | What it does | Needs |
|---|---|---|
| Eight read tools | Read the person's record under row-level security | Either allow answer |
| `submit_evidence_candidates` | Queues evidence statements. Nothing queued is evidence, and nothing that reads evidence reads the queue | A second scope, `career.evidence.submit`, granted only by **Allow reading and submitting** |

- **Only the person's press adds a statement.** On their own signed-in page the person approves
  each statement under a job they choose, declines it, or approves all pending. Approval writes
  through the same change path as the chat's Save, keeping the assistant, the date and any quoted
  source as provenance. Records a statement would replace are retired only when the person presses
  **Update existing record** ([K-36](../evidence/03-claim-index.md#k-36),
  [DEC-98](../product/07-decision-log.md#dec-98), [DEC-100](../product/07-decision-log.md#dec-100);
  the path is described in [Knowledge 02](../knowledge/02-admission-and-acceptance.md)).
- **No tool starts a résumé or changes the record**; the connection serves no draft tool
  ([A-161](../evidence/03-claim-index.md#a-161)).
- **60 calls a minute per account**, and an audit of each call by tool, account, client, outcome,
  time and size, never arguments or answers.

**Status, stated precisely:**
- **Verified** ([A-56](../evidence/03-claim-index.md#a-56)): targeted tests cover the consent choice,
  the scopes, the rate limit and the audit.
- **On Live it names itself "Career Navigator"**, and "Career Navigator Beta" elsewhere, since
  `50ed0ab` (2026-11-17). **Owner:** "it also says career navigator beta access, which shouldnt be
  that way as I am accessing it on live".
- **Comments lag.** The package is still called `mcp_beta` and its switch `CE_MCP_BETA`. Eight
  places in the code, comments, docstrings and one error message among them, still say it is
  Beta-only or never on Live ([D-01](../evidence/05-discrepancies.md#d-01)).
- **Use.** No telemetry was queried for this release. On 2026-11-17, after the owner reconnected
  with Allow reading and submitting, ChatGPT made 113 read calls, and its first submission (2
  statements) was approved and filed the same day; 16 were approved by the next day
  ([M-86](../evidence/04-metric-ledger.md#m-86), session record, one person's use).
- **Hard to find.** The consent page and the approval page send the person to Settings › ChatGPT,
  which no menu lists ([D-77](../evidence/05-discrepancies.md#d-77)).
- **Not on Live: Navi over MCP.** A `chat_with_navi` tool, with two list and get tools, ran on Beta
  from 2026-12-08. It left Beta when Beta moved onto Live's code on 2026-12-14, and it exists only on
  branches ([A-158](../evidence/03-claim-index.md#a-158), Experimental).

## Change Course and careers near my profession

**Change Course** answers: what does my evidence already establish toward another occupation?
([A-58](../evidence/03-claim-index.md#a-58))
1. O*NET task statements stand in for posting lines.
2. Cosine takes the top 6 pieces.
3. Jev keeps those at p ≥ 0.5.
4. Licenses and credentials are plain rules, either recorded or blocked.

"Not shown" leads to a question, never an assumed gap.

**"Careers near my profession"** draws rings from O*NET's expert-reviewed Related Occupations
tiers. They replaced computed similarity, which "put physicians beside nurses". Titles map by
deterministic word matching, and the person always chooses.

**Zero model calls is a hard product requirement for both.** Tests trip on any model call across
every page. Neither changed in this release.

<a id="first-five-minutes-and-problem-first-journeys"></a>

## A new person's first steps

New accounts start under a bar titled "Your first five minutes", with two goals, **Chart a course**
and **Tailor my résumé**, or, if they aren't sure, four problems ("What's making your career
difficult?"). The person writes "what would solving this make possible?" in their own words.
Everyday words are matched to O*NET tasks by word overlap, with **no model**, and thin matches are
flagged. The journeys and goal pages make no model call, and tests trip on one
([A-59](../evidence/03-claim-index.md#a-59)).

The welcome page no longer says "each path takes about five minutes". The Chart a course card says
"About 15 minutes", measured on 2026-12-10, before the speed work below. Its "Add your career
history" card still says "About 7 min for a two-page résumé", from the slower pace of that day
([D-76](../evidence/05-discrepancies.md#d-76)).

### Importing a résumé

1. **Reading writes nothing.** A deterministic reader, with no model, turns the file into a
   proposal. The person sees every job with editable employer and title, and accepts or declines
   the Résumé Writing Check's wording suggestions, none of which may change what a line claims
   ([K-12](../evidence/03-claim-index.md#k-12)).
2. **Projects are read as projects.** A project section after the last job is no longer left as
   unplaced lines. A project whose heading names the employer of exactly one position is placed
   there; otherwise the page asks which position it belongs to, and "Don't save it" is a choice.
   Lines outside every position are listed with what happens to them
   ([K-12](../evidence/03-claim-index.md#k-12), [A-157](../evidence/03-claim-index.md#a-157)).
3. **Approve and save** writes one ADD change per bullet and per placed project, as background
   work, then indexes them together ([A-154](../evidence/03-claim-index.md#a-154)):
   - every piece is written first, then indexed in one pass: one embedding request, model calls
     eight at a time;
   - a failed pass is recorded on every piece, and the evidence stays;
   - a resumed approval indexes what was written and not indexed, writing nothing twice;
   - the O*NET concept vectors are read once per process, and the concept shortlist is a dot
     product over unit vectors, with the same concepts, order and scores as before.
4. **The page's estimate is a measured pace.** It uses the account's own recent approved imports;
   with none, the measured 0.51 s a piece. It says "about N minutes", never less than one.

**Owner:** "do a trace on the importing a resume and identify speed improvements … the backend makes
the user wait …", then "yes to all" to the five fixes
([DEC-131](../product/07-decision-log.md#dec-131)).

**What the fixes did,** each from one run, side by side, not a trend:

| What was timed | Before | After | Kind | Metric |
|---|---|---|---|---|
| Saving one 34-piece import | 12.3 s a piece, one at a time (2026-12-10); 203 s for 34, most of it re-reading the concept vectors for each piece | 17.4 s for 34 after the import fixes: vectors read once, a faster shortlist, every piece written then indexed together (0.51 s a piece) | Measured run, a copy of Live | [M-87](../evidence/04-metric-ledger.md#m-87) |
| Save → first fit, the same invented 34-piece résumé | 245 s; the save bar 205 s; the first fit shown 34 s after arriving on the job | 51 s; the save bar 31 s; the first fit shown 2 s after arriving | Session record, one run per arm, not Live telemetry | [M-88](../evidence/04-metric-ledger.md#m-88) |
| O*NET concept vectors | 3.1–4.3 s of about 6 s a piece spent re-reading them; a shortlist 1.2 s on the host | A shortlist about 0.065 s, locally (0.46 s locally before) | Measured run; no host figure after | [M-89](../evidence/04-metric-ledger.md#m-89) |
| Charges of the after-measurement (import plus its first fit) | — | $0.104, 380 calls, none unanswered | Session record, a throwaway copy of Live | [M-90](../evidence/04-metric-ledger.md#m-90) |

### Chart a course while the history is added

Charting a course now works while the person adds their history
([A-155](../evidence/03-claim-index.md#a-155)):
- **Saving the posting queues one reading** of what the fit needs from the posting alone: its
  taxonomy, requirement wording and division, the role, and Jev's questions. The fit then reuses
  that reading.
- **A database lock** keeps the early reading and the fit from rewording the same posting at once.
- **The fit starts when the résumé's save finishes**, through the same check as the Assess press.
  Its loading bar shows its steps even though the run was opened earlier.

The model and Jev calls here are the fit's own, moved earlier. The journeys themselves still call
no model.

### What you're looking for: Navi's four questions

While an import saves, Navi opens in the rail once and asks four fixed questions, in the owner's
order and mostly by tap ([A-156](../evidence/03-claim-index.md#a-156)):
1. What kind of work they are open to: Remote, Hybrid or On-site, any of them.
2. Whether they are willing to relocate.
3. What brings them to Career Navigator: Career change, Looking for new work, First job, or
   Something else, typed.
4. Their desired pay range.

- **Answers are kept as given** on the profile, where they can be changed.
- **Relocation is the application answer** every apply kit fills.
- **A skipped question is unknown, never "no".** It is not asked again.
- **A first Discover search is suggested** the workplace kinds and the low end of the range, labeled
  as coming from Navi.
- **Pay is never put in an application.**
- **No model, Jev or embedding is called.**

**Owner:** "For the import work I want Navi to ask the user on the right some guided questions while
things are being imported …" ([DEC-132](../product/07-decision-log.md#dec-132)). On a Beta walk the
rail opened 2 s after Save and all four were answered by 26 s
([M-90](../evidence/04-metric-ledger.md#m-90), session record, one invented person).

### The first walk, fixed where it broke

Two walks as a new person, one for the onboarding video on 2026-12-10 and one full trace (import,
first fit, résumé) on 2026-12-14, found where the first walk broke or left the next step a guess
([A-157](../evidence/03-claim-index.md#a-157), [DEC-109](../product/07-decision-log.md#dec-109),
[DEC-133](../product/07-decision-log.md#dec-133)):
- The import page shows an approval still waiting in the queue as under way.
- **Accept résumé** is on Apply's résumé card and in the full-screen résumé, under the same rule as
  the résumé page.
- The first-steps bar names the step the posting is at (career history, match, résumé, accept),
  and adds no button on that step's own page.
- After accepting, Apply opens at its top.
- On a phone, the header's account row wraps instead of running off the edge. This one has no test
  (Limited).

## Find work that fits you

A survey of interests, work context and constraints, matched to O*NET directions by code
([A-57](../evidence/03-claim-index.md#a-57)):
- **Opt-in per account.**
- **"Must avoid"** sets an occupation aside only where O*NET rates the condition as usual;
  otherwise it says "verify".
- **One model call** writes plain-language copy, and the directions still show if it fails.
- **Discover receives only** hours, place and schedule from the survey. Navi's looking-for answers
  are a separate source for a first search ([A-156](../evidence/03-claim-index.md#a-156)).

It went to Live on 2026-10-21 and did not change in this release. Its page's own comment still
says it is Beta-only and that production has no way in
([D-18](../evidence/05-discrepancies.md#d-18)).

## Career world

A 3D view of the career as five towns (Three.js, vendored), derived by code from the record. It is
switched on for Live. The text view is the default home; it carries the Upcoming card
([A-72](../evidence/03-claim-index.md#a-72)) and Job Fit Performance
([A-150](../evidence/03-claim-index.md#a-150)).

## Phone app

A Capacitor shell around the site for Android and iOS exists **only on a branch**
([A-60](../evidence/03-claim-index.md#a-60)):
- Android side-load, with a "share a posting to Career Navigator" intent.
- iOS needs a Mac to build.
- It is still not merged or deployed at `e900315`. The site's own phone layout kept changing on
  Live, for example the header's account row
  ([A-157](../evidence/03-claim-index.md#a-157)).

## Capability status

| Capability | Status | Claim |
|---|---|---|
| The living résumé: scope, lifecycle, caps, citation check | Verified | [A-55](../evidence/03-claim-index.md#a-55) |
| Share your living résumé: role cards with Previews, who it's for, how long | Verified | [A-153](../evidence/03-claim-index.md#a-153) |
| Older links: still answer, can only be revoked | Verified (comments lag: [D-78](../evidence/05-discrepancies.md#d-78)) | [A-55](../evidence/03-claim-index.md#a-55), [A-117](../evidence/03-claim-index.md#a-117) |
| A posting answered as a résumé laid out by code | Verified | [A-112](../evidence/03-claim-index.md#a-112) |
| No gap volunteered | Limited (policy and shape, not code) | [A-113](../evidence/03-claim-index.md#a-113) |
| Situational questions as labeled interpretations | Verified | [A-114](../evidence/03-claim-index.md#a-114) |
| Personal and prediction questions; pronouns | Limited (policy and shape) | [A-115](../evidence/03-claim-index.md#a-115) |
| Role lengths by code | Verified | [A-116](../evidence/03-claim-index.md#a-116) |
| What the owner sees, older links included | Verified | [A-117](../evidence/03-claim-index.md#a-117) |
| Education and certifications on every link | Verified | [A-118](../evidence/03-claim-index.md#a-118) |
| Completing outcomes from the same work | Experimental (tried, not adopted) | [A-119](../evidence/03-claim-index.md#a-119) |
| GitHub portfolio: connect, approve, read, make public, Make all public | Verified (GitHub stubbed in tests) | [A-120](../evidence/03-claim-index.md#a-120) |
| At most three artifacts served, cited apart | Verified | [A-121](../evidence/03-claim-index.md#a-121) |
| A document asked about given whole and summarized from itself | Verified | [A-123](../evidence/03-claim-index.md#a-123) |
| Portfolio artifacts never evidence | Verified | [K-34](../evidence/03-claim-index.md#k-34) |
| Secret-bearing files never fetched; secret-looking sections never kept | Verified | [P-34](../evidence/03-claim-index.md#p-34) |
| Repository text untrusted | Limited (not tested against a real model) | [P-35](../evidence/03-claim-index.md#p-35) |
| GitHub reads outside the recorded call boundary | Limited (code read and telemetry, no test; [D-28](../evidence/05-discrepancies.md#d-28)) | [P-36](../evidence/03-claim-index.md#p-36) |
| Private repositories and account-ownership proof | Planned ("for my preparation" unused: [D-30](../evidence/05-discrepancies.md#d-30)) | [A-122](../evidence/03-claim-index.md#a-122) |
| ChatGPT connector: the person's consent choice, eight read tools, a queue-only submit tool | Verified (comments lag: [D-01](../evidence/05-discrepancies.md#d-01)) | [A-56](../evidence/03-claim-index.md#a-56) |
| Assistant submissions added only by the person's approval | Verified | [K-36](../evidence/03-claim-index.md#k-36) |
| Navi over MCP | Experimental (branches only, never on Live) | [A-158](../evidence/03-claim-index.md#a-158) |
| Change Course; careers near my profession | Verified | [A-58](../evidence/03-claim-index.md#a-58) |
| First five; problem-first journeys | Verified | [A-59](../evidence/03-claim-index.md#a-59) |
| Résumé import: deterministic reader; projects placed under a position | Verified | [K-12](../evidence/03-claim-index.md#k-12) |
| An import written, then indexed together; a measured estimate | Verified | [A-154](../evidence/03-claim-index.md#a-154) |
| Chart a course reading the posting while the history is added | Verified | [A-155](../evidence/03-claim-index.md#a-155) |
| Navi's four looking-for questions | Verified | [A-156](../evidence/03-claim-index.md#a-156) |
| A new person's first walk fixed | Verified (the phone header Limited) | [A-157](../evidence/03-claim-index.md#a-157) |
| Find work that fits you | Verified (opt-in; comment lag: [D-18](../evidence/05-discrepancies.md#d-18)) | [A-57](../evidence/03-claim-index.md#a-57) |
| Phone app | Experimental (branch only) | [A-60](../evidence/03-claim-index.md#a-60) |
