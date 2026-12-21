# Knowledge 01 — The career evidence model

*Knowledge 4.0 · describes Live `e900315` (2026-12-21) · statuses as defined in [COMPATIBILITY](../COMPATIBILITY.md#status-vocabulary)*

**The question this answers:** what is true about a person's career, and in what unit is it held?

## The unit is a role, and a role owns its evidence

A career record is a chronology of **roles**: an employer plus a title, with dates. Every piece of
evidence belongs to exactly one role.

| Object | What it holds | Why it exists |
|---|---|---|
| **Role** | Employer + title, normalized into one key per account | The chronology is the one thing a generated document may never author |
| **Source** | The person's own text, with a locator that is never rewritten | The provenance anchor every claim points back to |
| **Claim** | One assertion, stored as a *verbatim span* of its source | A claim can always be shown in the person's words |
| **Event (story)** | Claims composed into one occurrence, with the reason they belong together | The unit that résumés, interviews and assessments read |
| **Piece** | One item of the person's work as stored (a fragment or a story); search and Jev read it sentence by sentence, each sentence derived by rule | What the person adds and Navi writes onto; its sentences are not stored as records of their own |

The rule that matters most: **evidence from two roles may relate, share concepts and answer the
same requirement, but it may never land in one row.** PostgreSQL enforces this. Composite foreign
keys tie an event, its claims and the link between them to a single role, so the database refuses a
mixed-role event ([K-01](../evidence/03-claim-index.md#k-01)). Since 2026-10-07 the same rule covers
résumé output. A bullet printed under one job cannot cite another job's evidence
([K-02](../evidence/03-claim-index.md#k-02)).

### Why the boundary is in the schema, not in a prompt

In September 2026 the previous build ("Job Fit") could establish a requirement by combining
evidence from two or three unrelated roles. Each combined claim was true in parts, but none was true
of any single piece of work. The product owner's diagnosis was that the system was *manufacturing*
evidence. The fix was to force answers to come from one coherent body of work: "Bounded Fit", which
"became the product through use" ([H-07](../evidence/03-claim-index.md#h-07)).

When the system was extracted into a clean application on 2026-10-03, that lesson stopped being a
retrieval preference. It became a schema constraint, so no future stage, prompt or agent change
could reintroduce it ([K-01](../evidence/03-claim-index.md#k-01)).

## Identity and canonical text

- **One key per role.** The key is `role:employer|title`, with case and whitespace normalized and
  nothing else. "A title differing by a word is a different role until the authoritative record says
  otherwise." The key is unique per account ([K-03](../evidence/03-claim-index.md#k-03)).
- **One locator per source.** Two pieces of evidence may not share a locator. Claim and event keys
  derive from it, so every claim walks back to the text it came from
  ([K-03](../evidence/03-claim-index.md#k-03)). The one-off US-spelling change of 2026-11-02 did
  not rewrite a locator: it wrote each changed source again as a new source, its locator marked as
  the US copy, and retired the old one ([K-37](../evidence/03-claim-index.md#k-37)).
- **A canonical evidence document per story.** It is rendered deterministically: each claim span is
  located in its source, overlapping intervals are merged, and each is rendered once. No
  summarizing, paraphrasing or semantic deduplication happens. The text is hashed, and a corpus
  fingerprint lets later stages detect that the record changed underneath them
  ([K-04](../evidence/03-claim-index.md#k-04)).
- **Retirement, not deletion.** Retired evidence is a tombstone with a reason and, for a correction,
  the replacing story. One function defines "eligible": not retired. Since 2026-12-14 code can also
  follow a retired story through the change that retired it to the live story it became, so a
  bullet written from a piece that was later corrected or merged still finds its story
  ([K-05](../evidence/03-claim-index.md#k-05)).
  - *A place the rule was missed, now fixed.* Until 2026-12-14 the step that fills a résumé's spare
    room with alternates never checked retirement. When it was found (2026-11-09), 8 of the 24
    stories given to the writer for one job had been retired by the person
    ([M-99](../evidence/04-metric-ledger.md#m-99)). It now skips them, with a test
    ([D-44](../evidence/05-discrepancies.md#d-44), fixed in `195a4be`).

## Stories: fragments glued within one role

People add their career in fragments: a résumé line here, a chat answer there. Since 2026-10-13,
fragments within one role that describe the same piece of work are composed into one **story**.

The composition rule:
1. Embeddings shortlist the candidate pairs.
2. Jev, a probability model that answers typed questions, decides "same work?" (at least 0.6).
3. Exact or contained copies are joined without asking.

The story is assembled from the fragments' own words; the replaced fragments are retired with the
reason. Two kinds of piece are never glued: an answer saved in a gap conversation, and a piece the
person approved from a connected assistant (since 2026-11-16). Each stays the record it was saved or
approved as ([K-06](../evidence/03-claim-index.md#k-06)).

Story composition explains a visible number change. When fragments were first glued (2026-10-13),
one account's count went from 176 "evidence pieces" to 86. Nothing was lost; merged stories count once.
The product now says "examples from your experience" ([M-52](../evidence/04-metric-ledger.md#m-52)).

**Keeping one piece per piece of work at the source (since 2026-12-14).** Gluing runs after the
fact. The gap conversation now works earlier: before Navi drafts, Jev reads what the person is
telling against their record, and when it finds the same work, Navi is told to write the draft onto
that piece, every word kept ([K-38](../evidence/03-claim-index.md#k-38)). Pieces saved apart before
this can be joined at the person's Save on a merge card ([K-39](../evidence/03-claim-index.md#k-39)).

**Limits, stated:**
- Gluing runs automatically. It adds no new claims and is reversible, but no person confirms it.
- There is no direct test of the compose operation itself, only of its helpers.
- Writing onto the same piece is the model following an instruction; the tests stand in for Jev and
  the model ([K-38](../evidence/03-claim-index.md#k-38)).
- No code in the app creates a merge card. The app saves and shows one, and the cards used on Live
  were made by a one-off script ([D-41](../evidence/05-discrepancies.md#d-41)).
- An attempt to split already-glued stories was measured and **rejected**. Across 63 jobs ([M-53](../evidence/04-metric-ledger.md#m-53)), splitting
  turned 20 strong requirements light and strengthened 3
  ([K-07](../evidence/03-claim-index.md#k-07)).

## What sits beside the record and is never evidence

The product keeps several kinds of text about a person that are not career evidence. Each has its
own table, none is written through a Change Document, and none can establish a requirement. Any of
it reaches the record only one of two ways: the person tells it to Navi and presses Save, or a
statement from an assistant they connected is approved by them on their own page
([Knowledge 02](02-admission-and-acceptance.md#every-way-in)).

| Kept | What it is | Why it is not evidence | Claim |
|---|---|---|---|
| **An assistant's submitted statements** | What a connected assistant (ChatGPT, over MCP) queued for the person's record, with any source quote it gave | It waits for the person's approval. Nothing that reads evidence reads the queue; a declined statement is kept, so a retry does not come back, and is never evidence | [K-36](../evidence/03-claim-index.md#k-36) |
| **A piece's project and period** | Which project, product, system or initiative a piece was part of, and when it ran, or "I don't remember" kept as a placeholder | Context the person gave beside the piece, outside its evidence text. Navi asks about it; the save card shows it | [K-35](../evidence/03-claim-index.md#k-35) |
| **A record search's result** | The five pieces nearest to what a save card would add, each with Jev's reading of whether it already says it | Proof shown to the person, kept on that turn. It does not block Save | [K-42](../evidence/03-claim-index.md#k-42) |
| **Growth areas and Growth action plans** | A limit the person stated, and for each one an outcome that would get them evidence, with milestones | A plan is work not yet done. The plan call is never shown the record's text, and nothing that writes a résumé, an application or outreach reads a plan. Growth has its own card, never inside an evidence card | [K-28](../evidence/03-claim-index.md#k-28), [K-33](../evidence/03-claim-index.md#k-33) |
| **What they're looking for** | Answers to Navi's four questions while an import saves: kinds of workplace, relocation, what brings them, pay range | Kept on the profile as given. A skipped question is unknown, never "no" | [A-156](../evidence/03-claim-index.md#a-156) |
| **Their words for one opportunity** | Their reason for wanting it, practice answers, and work told to the interview coach, kept with that opportunity | Said for one opportunity and read again only by its preparations and as their stated reasons in application answers. The row does not record the turn it came from ([D-34](../evidence/05-discrepancies.md#d-34)) | [A-70](../evidence/03-claim-index.md#a-70) |
| **An interview's account** | What happened in an interview, saved from a card as the opportunity's conversation | A record of a conversation, not of work | [A-67](../evidence/03-claim-index.md#a-67) |
| **A role reading** | A posting read on its own: the role's purpose, problems and hiring signals | It is about the employer | [A-62](../evidence/03-claim-index.md#a-62) |
| **The career journey and plain words** | A model's summary of the whole career and of each role, and stories restated in plain words, both read by the résumé summaries | Derived text. Jev reads the original stories, never the restatements | [A-86](../evidence/03-claim-index.md#a-86), [A-87](../evidence/03-claim-index.md#a-87) |
| **A situational interpretation** | A living-résumé answer to "what would they do if…", built from comparable recorded decisions | An inference, labeled as one, never in the owner's voice and never written to the record | [A-114](../evidence/03-claim-index.md#a-114) |
| **A GitHub portfolio artifact** | A section or release of a public repository the owner approved | A separate authority: it shows or supports work. The policy says "a repository or its code is not professional experience". It is tied to a piece of evidence only by a link the owner approves | [K-34](../evidence/03-claim-index.md#k-34) |
| **What the career chat reads** | Records read from the account to answer one message | Reading creates nothing. A posting reaches the chat only inside that read, labeled as the employer's words | [K-31](../evidence/03-claim-index.md#k-31), [A-102](../evidence/03-claim-index.md#a-102) |
| **The example walkthrough** | A separate preview account, for the administrator's own sign-in, with an invented person's nine pieces of evidence and a sample posting, labeled "(sample)" | Illustrative claims kept out of every real record by construction. It refuses where experiments are off, as on Live | [A-149](../evidence/03-claim-index.md#a-149) |

## What is legacy

The generation-one corpus imported on 2026-10-03 carries `Body` and `Atom` rows. New evidence writes
no `Body`. The README's chain "source → body → exactly one authoritative role" describes that legacy
data, not the current write path ([D-03](../evidence/05-discrepancies.md#d-03)). The one write of new
`Atom` rows since extraction is the US-spelling change, which copied the atoms of the legacy sources
it rewrote ([K-37](../evidence/03-claim-index.md#k-37), [D-40](../evidence/05-discrepancies.md#d-40)).

## Capability status

| Capability | Status | Claim |
|---|---|---|
| Role boundary enforced by composite foreign keys | Verified | [K-01](../evidence/03-claim-index.md#k-01) |
| Résumé bullets cannot cite another role's evidence | Verified | [K-02](../evidence/03-claim-index.md#k-02) |
| Per-account canonical identity (role key, locator) | Verified | [K-03](../evidence/03-claim-index.md#k-03) |
| Deterministic canonical evidence document, hashed | Verified | [K-04](../evidence/03-claim-index.md#k-04) |
| Retire, never delete; a retired story followed to the one it became | Verified | [K-05](../evidence/03-claim-index.md#k-05) |
| Story composition by Jev within one role; gap answers and assistant-approved pieces never glued | Limited (no direct test of compose) | [K-06](../evidence/03-claim-index.md#k-06) |
| Navi writes onto the piece of the same work | Limited (the model follows an instruction; tests stand in for Jev and the model) | [K-38](../evidence/03-claim-index.md#k-38) |
| Merge card joins two pieces at Save | Limited (no code in the app creates one, D-41) | [K-39](../evidence/03-claim-index.md#k-39) |
| Generic artifact-lineage table | Planned (built and tested, but no production writer) | [K-08](../evidence/03-claim-index.md#k-08) |
| An assistant's statements wait in a queue that is never evidence | Verified (the instructions the assistant is given are untested text) | [K-36](../evidence/03-claim-index.md#k-36) |
| A piece's project and period kept beside it | Verified | [K-35](../evidence/03-claim-index.md#k-35) |
| What they're looking for kept on the profile, never evidence | Verified | [A-156](../evidence/03-claim-index.md#a-156) |
| Growth areas kept apart from evidence | Limited (the boundary test is a text scan) | [K-28](../evidence/03-claim-index.md#k-28) |
| Growth plans and milestones never evidence | Limited (the boundary test names the Growth list's table, which holds the plans, not the milestones' table or the plan modules) | [K-33](../evidence/03-claim-index.md#k-33) |
| Their words for one opportunity, never career evidence | Verified (the turn it came from is not recorded, D-34) | [A-70](../evidence/03-claim-index.md#a-70) |
| An interview's account kept as the opportunity's conversation | Verified | [A-67](../evidence/03-claim-index.md#a-67) |
| Role read from the posting alone | Verified | [A-62](../evidence/03-claim-index.md#a-62) |
| Career journey written when none is saved | Limited | [A-86](../evidence/03-claim-index.md#a-86) |
| Plain words, kept for reuse; Jev reads the originals | Verified | [A-87](../evidence/03-claim-index.md#a-87) |
| Situational questions as labeled interpretations | Verified | [A-114](../evidence/03-claim-index.md#a-114) |
| Portfolio artifacts never evidence | Verified | [K-34](../evidence/03-claim-index.md#k-34) |
| A posting reaches the chat only inside what was read | Limited (no test of a proposal on a turn that read a posting) | [K-31](../evidence/03-claim-index.md#k-31) |
| Career chat read layer | Verified | [A-102](../evidence/03-claim-index.md#a-102) |
| Example walkthrough in a separate preview account | Experimental (usable only where experiments are on) | [A-149](../evidence/03-claim-index.md#a-149) |

## What changed since Knowledge 2.2

Knowledge 2.2 (2026-07-08) was **CareerOS**: a set of hand-maintained Markdown libraries for one
person, in git, at versions 2.0 to 2.3. They covered profile, timeline, project write-ups, metrics,
leadership, interview stories, résumé bullets, application history and narrative. Approval meant
editing a file and committing it.

Since Knowledge 3.0 the record is a multi-tenant database:
- the role boundary is enforced in the schema;
- provenance is carried on every row;
- every change goes through one governed writer, with one named exception
  ([Knowledge 02](02-admission-and-acceptance.md));
- row-level security separates accounts ([Product 06](../product/06-operations-and-privacy.md)).

The libraries' **principle** survives intact: "Every generated artifact must remain
interview-defensible and traceable to verified evidence." Their **contents** are private and are
not reproduced in this portfolio.
