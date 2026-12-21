# Knowledge 02 — Admission and acceptance

*Knowledge 4.0 · describes Live `e900315` (2026-12-21)*

**The question this answers:** how does information become part of someone's career record, and
who decides?

## The rule

> A model may propose. Only a person may approve.

This rule predates the current application. It appears in the first version of the previous build's
agent instructions (August 2026), and it survived every rebuild since
([H-03](../evidence/03-claim-index.md#h-03)). What changed is how it is enforced. It used to be prose
that agents were asked to follow. Today it is a single writer with a versioned contract, and the
database refuses writes that break it.

Two later paths tested the rule:
- **Assistants the person connects** (since 2026-11-16) keep it. An assistant can only queue a
  statement; the person's press on their own page approves it
  ([K-36](../evidence/03-claim-index.md#k-36),
  [DEC-98](../product/07-decision-log.md#dec-98)).
- **The US-spelling change** (2026-11-02) is one of three named exceptions (with automatic story
  composition and a brought résumé accepted as is; see
  [Where the implementation and the rule still disagree](#where-the-implementation-and-the-rule-still-disagree)). The owner approved it in
  writing, and an agent ran it once as one operation, with no in-app press and no per-item review
  ([K-37](../evidence/03-claim-index.md#k-37), [D-45](../evidence/05-discrepancies.md#d-45),
  [DEC-76](../product/07-decision-log.md#dec-76)).

## One writer, four operations

Authoritative rows (source, claim, event, link) are written through a **Change Document**. One
module writes them for every path a person presses. There are four operations:

| Operation | What it does | Who triggers it |
|---|---|---|
| **ADD** | Writes a new story from the person's text, one claim per span they ticked or the save card carries | A person's press: Apply, Save, Approve, or Approve evidence on an assistant's statement |
| **COMPOSE** | Glues fragments of the same work, within one role, into one story | The system (Jev decides), during job preparation |
| **RETIRE** | Retires a story; a correction names its replacement | A person: "by saying it is wrong and pressing Save", by Update existing record on an assistant's statement, or by saving a merge card |
| **RESPELL** | Writes again, in US spelling, each source that held a British spelling, with its atoms, claims and story links; retires the old rows naming the change | Ran once, on the owner's written approval (2026-10-31), by an agent's script on 2026-11-02. Spelling only, no model call ([K-37](../evidence/03-claim-index.md#k-37)) |

How a Change Document moves from proposal to record:
1. **Admission is deterministic.** The contract is checked in code: the required fields are present,
   every span is a *verbatim substring* of the text, and length limits hold. No model is involved
   ([K-10](../evidence/03-claim-index.md#k-10)).
2. **The contract is frozen at proposal.** Its version and hash are stored on the change, so applying
   it later re-validates against the rules the person saw, not today's rules.
3. **One press admits and writes.** Indexing follows in the same press for a single addition. For a
   résumé import it runs once, after every piece is written (since 2026-12-14). For a statement
   approved from an assistant it runs as background work after the commit. If indexing fails, the
   evidence stays authoritative and the step can be run again
   ([K-10](../evidence/03-claim-index.md#k-10)).
4. **Refusals are kept.** Database checks require an applied change to say what it wrote and a
   refused change to say why.

**RESPELL is not the governed writer.** It records its own Change Document with its own frozen
contract, and it is refused whole if any span would no longer be found. But it builds the new rows
itself, outside the ADD path and the evidence contract's inspection, and nothing in the app calls
it. The source of the British spellings (an earlier build's second import, and the chat's own
drafts) was fixed: the evidence chat now drafts in US English
([M-83](../evidence/04-metric-ledger.md#m-83), [M-84](../evidence/04-metric-ledger.md#m-84)).

**Enforcement and its limits.** A test fails the build if any other module constructs an
authoritative row ([K-11](../evidence/03-claim-index.md#k-11)). It is a text scan with an
allowlist, not a structural guarantee:
- It does not cover the legacy importers.
- It cannot see rows built by copying a row's class, which is how the respelling writes them. The
  scan passes with that module outside its allowlist
  ([D-40](../evidence/05-discrepancies.md#d-40)).
- It has produced a false positive: a background runner's `threading.Event()` tripped it, so the
  import was renamed.

The modules added since 2026-10-31 that touch evidence (assistant submissions, the coach's evidence
tools, a piece's project context) write through the change path or only their own tables.

## Every way in

| Path | Who proposes | The human decision | Status |
|---|---|---|---|
| **Add Evidence** page | The person writes; sentences are offered by rule | Tick spans → Propose → Apply | Verified |
| **Résumé import** | A deterministic parser (no model); an optional editor model *suggests* wording. A project section after the last job is read as projects, each placed under the position its heading names | The import page shows every job, with editable employer and title; accept or reject each suggestion; choose the position for a project no heading names ("Don't save it" is a choice); Approve, which saves as background work | Verified ([K-12](../evidence/03-claim-index.md#k-12)) |
| **Evidence chat (Navi)** | One governed model call proposes an add, correction, enrichment or retirement. Before it drafts in a gap conversation, Jev looks for the same work on the record ([K-38](../evidence/03-claim-index.md#k-38)); before it offers a new piece tied to nothing, Navi asks whether it is part of a piece already there ([K-40](../evidence/03-claim-index.md#k-40)) | Save, and for an addition, **confirm the role** (the chat's guess is preselected and marked): the owner asked that it confirm the role even when it thinks it knows. In an opportunity's chat the person can edit a new piece's draft first, and their words are saved ([DEC-102](../product/07-decision-log.md#dec-102)). The card shows the role, the project and when it ran ([K-35](../evidence/03-claim-index.md#k-35)), and offers "Search my record for this" ([K-42](../evidence/03-claim-index.md#k-42)) | Verified ([K-13](../evidence/03-claim-index.md#k-13)); the edit step has no test |
| **Guided gap discovery** (inside the chat) | One question per turn; *code* decides when to stop; one gap open at a time | One consolidated proposal, then Save. "Stopping is never saving." | Verified ([A-08](../evidence/03-claim-index.md#a-08)) |
| **Gap panel** on a résumé review | The person types; a model checks it against the requirement | "Save all" is the only act that creates evidence | Verified, but the "closes the gap" verdict is a model judgment ([K-14](../evidence/03-claim-index.md#k-14)) |
| **Brought résumé, "Accept as is"** | The same parser, queued as background work | One press on the review page. **There is no proposal page**, which contradicts the importer's own docstring | Limited ([D-05](../evidence/05-discrepancies.md#d-05)) |
| **Story composition** | Jev "same work" | **None**: automatic, no new claims, reversible. Gap answers and assistant-approved pieces are never composed | Limited ([K-06](../evidence/03-claim-index.md#k-06)) |
| **Merge card** (since 2026-12-14) | A card whose text becomes the joined piece (the cards on Live put the older piece first, then the newer one, word for word; no app code enforces that) | Save writes the joined piece and retires both earlier pieces, each naming it, within one job. **No code in the app creates a merge card**; the ones on Live were made by a one-off script ([D-41](../evidence/05-discrepancies.md#d-41)) | Limited ([K-39](../evidence/03-claim-index.md#k-39)) |
| **Connected assistant** (MCP, since 2026-11-16) | The assistant queues statements through one tool, allowed only if the person chose "Allow reading and submitting" on the consent page. It is asked to send whole statements of career history, never clarifications, and may name records a statement replaces | On Evidence › Third-Party Agent Evidence Approval, per statement: **Approve evidence** under a job they choose, **Update existing record** (adds it and retires every named record still in force, each saying what replaced it), **Add as new**, or **Decline**; or **Approve all pending**, which never updates a record. Each card shows the statement in full, the assistant's source excerpt as a quote, and what approving adds | Verified ([K-36](../evidence/03-claim-index.md#k-36)); what the assistant is told is untested text |
| **Interview coach's evidence tools** (since 2026-11-13) | Jev reads whether a message describes the person's own work (0.5) and drops sentences about the coaching (0.4). One model call parses what was told into pieces of work, keeping a fact only where its words are in the reply; Jev searches the record in that job for each piece; *code* proposes reuse, amend or add | Each proposal is its own card, saved or dismissed alone through the same Save | Verified ([K-41](../evidence/03-claim-index.md#k-41), [A-65](../evidence/03-claim-index.md#a-65)) |
| **Application chat** (since 2026-10-27; additions since 2026-10-30) | Jev reads every sentence that tells their work, gathered across the question's turns; *code* offers it once, when the reply asks nothing more, as an addition to the piece the answer is told from or as a new piece. The writer may name what "it" refers to, and code keeps that only if every one of their words survives | The card shows what is added on its own, then the whole piece with the addition highlighted; Save | Verified ([A-75](../evidence/03-claim-index.md#a-75)); the evidence chat's figure check is not run on these offers ([D-36](../evidence/05-discrepancies.md#d-36)) |
| **A line the person says is wrong** (interview coach, since 2026-10-25) | *Code* finds the record text: a footnote number, a quoted sentence, or a unique run of four or more of their words. The coaching model cannot offer a removal. Saying the coach missed work on their record is never taken as a dispute | Save: a correction to that exact text, only the words they named when they name part of a sentence | Verified ([A-69](../evidence/03-claim-index.md#a-69)) |
| **Respelling** (once, 2026-11-02) | An agent's script, on the owner's written approval | **None in the app** ([D-45](../evidence/05-discrepancies.md#d-45)) | Verified as a one-off ([K-37](../evidence/03-claim-index.md#k-37)) |

Saving a job posting (Quick add, flagship occupations) is not an evidence path. A requirement
"guides; it is never a source of career claims."

**Reading is not a way in either.** Since 2026-10-28 the career chat can read the person's account
to answer a question: opportunities, reviews, postings, résumés sent, stage history. Reading writes
nothing, and a test checks that every statement it sends is a read
([A-102](../evidence/03-claim-index.md#a-102)). A posting's text reaches the chat only inside that
read, when the person asks what it says, labeled as the employer's words. Anything to add still goes
through a proposal and Save ([K-31](../evidence/03-claim-index.md#k-31)). The connected assistant's
eight read tools write nothing either; only its one submit tool writes, and only to the queue.

## Corrections, duplicates and flags

- **Corrections are built by code.** The chat proposes only *wrong* and *right*. Code builds the
  corrected story by exact replacement, records it, and retires the old one with `replaced_by`. An
  empty *right* means removal (2026-10-24). Since 2026-12-14 the correction card shows the piece
  once, as tracked changes: words coming out struck through where they stood, words going in
  highlighted after them, compared word by word by code with no model call
  ([K-15](../evidence/03-claim-index.md#k-15), [DEC-117](../product/07-decision-log.md#dec-117)).
- **A disputed part comes out, not the whole piece.** In the interview coach, when the person names
  only part of a sentence as wrong, code takes only those words out of the record's own wording.
  The whole piece is retired only when what they named is nearly all of it (85% of its words). The
  disputed words leave every draft at once and never reach a later call
  ([A-69](../evidence/03-claim-index.md#a-69)).
- **Duplicates are removed conservatively.** Only word-for-word copies are taken. A differently
  worded piece that Jev calls "the same work" is never removed for the person
  ([K-16](../evidence/03-claim-index.md#k-16)).
- **The same work is kept as one piece** (since 2026-12-14). In a gap conversation Jev looks for the
  same work before Navi drafts, and Navi writes the new detail onto that piece, every word kept;
  only work the person places in another role, or calls separate, becomes a new piece
  ([K-38](../evidence/03-claim-index.md#k-38)). Before offering a piece tied to nothing, Navi asks
  whether it belongs to the nearest piece; a piece that already says it all is shown and nothing is
  offered ([K-40](../evidence/03-claim-index.md#k-40)). Two pieces already saved apart can be
  joined, all words kept, on a merge card the person saves
  ([K-39](../evidence/03-claim-index.md#k-39), [DEC-119](../product/07-decision-log.md#dec-119)).
- **Already on the record.** For the evidence chat, a deterministic phrase-overlap test runs first,
  then Jev's `COVERS` question; an addition the record already says in full is not offered. The
  coach's evidence tools search the record for the same work and propose reuse when an entry already
  says it all ([K-41](../evidence/03-claim-index.md#k-41)). On any save card the person can also ask
  for proof: "Search my record for this" shows the five nearest pieces and whether each already says
  it, as a report ([K-42](../evidence/03-claim-index.md#k-42)).
- **An addition shows what it adds.** Since 2026-10-30 the card shows the added words on their own,
  then the whole piece as Save will leave it, with the addition highlighted. Nothing is written
  before Save ([A-75](../evidence/03-claim-index.md#a-75)).
- **Flagged evidence is not used.** A deterministic reading flags a story that generalizes, measures
  nothing and names no act. The person's Flag or Unflag overrides it either way. Flagged stories are
  excluded from résumé bullets, from the stories the professional and role summaries are written
  from (since 2026-10-28), from related evidence (since 2026-12-12), and from shared links. The
  product owner decided this on 2026-10-14, after a résumé opened a role with a flagged
  belief-statement ([K-17](../evidence/03-claim-index.md#k-17)). The résumé-side test is a source
  inspection; the related-evidence test is behavioral.
- **Restore is planned, not built.** The RETIRE contract says reversal is "clearing `retired_at`",
  but no code path un-retires evidence today ([K-18](../evidence/03-claim-index.md#k-18)).

## Failures that shaped this

Each failure was fixed at the stage that produced it; none was patched downstream.

1. **Work filed under the wrong job** (2026-10-07). A synthetic test résumé put two quantified
   results under a 2011 role.
   - *Cause:* the parser ran one job into the next, and a role chosen in Add Evidence was created
     undated.
   - *Fixed at:* the parser (it now reports unplaced text instead of guessing), role creation (it
     keeps stated dates), and a new schema constraint on bullets ([K-02](../evidence/03-claim-index.md#k-02)).
2. **A cleanup script bypassed tenancy while it was being built** (2026-10-05).
   - *What happened:* a script connected as the schema owner deleted 17,183 rows across 50 tables
     ([M-55](../evidence/04-metric-ledger.md#m-55)) for
     every account. The re-import then nearly resurrected 215 of 221 retired events.
   - *Changed in the same commit:* row-level security forced, a runtime role that owns nothing, an
     account stamped by default, imports that require an explicit account, and retirements carried
     through re-import. What could not be restored is documented,
     not re-pinned ([P-12](../evidence/03-claim-index.md#p-12)).
3. **A double press recorded a story twice**, and "remove the duplicate" offered to retire a
   differently worded piece (2026-10-16).
   - *Fixed at:* Save now claims the turn atomically before writing, and duplicate removal takes only
     exact copies ([K-16](../evidence/03-claim-index.md#k-16)).
4. **The chat filed an addition under its own guess of the role** (2026-10-22).
   - *Fixed at:* Save files an addition only under the role shown on the card, which the person
     confirms or changes (the chat's guess is preselected and marked)
     ([K-13](../evidence/03-claim-index.md#k-13)).
5. **The application chat used what the person told it and offered nothing to save** (2026-10-30).
   The product owner's words: "doing a great job of taking in what I am saying to update the
   answers to the questions I am trying to answer but its not updating the evidence record when
   something is discovered, like it should" (`75cba31`).
   - *Fixed at:* the chat's turn. Code offers their words for the record
     ([A-75](../evidence/03-claim-index.md#a-75)).
6. **Correcting part of a draft's evidence fell apart** (2026-10-30). Only a footnote or a quote of
   most of a line was recognized, so a disputed phrase was read as new work and offered for the
   record. The product owner's words: "I found that there is an error in one and tried to fix it
   and it falls apart at that point" (`aa49142`).
   - *Fixed at:* how code finds the disputed text. A unique phrase of four or more of their words
     names the line, only the named part comes out, and saying something is wrong is never taken as
     work they told ([A-69](../evidence/03-claim-index.md#a-69)).
7. **British spellings the person never wrote** (found 2026-10-31). The record held them in 59 of
   175 sources from one import of an earlier build, and the chat's drafts sometimes used them
   ([M-83](../evidence/04-metric-ledger.md#m-83)).
   - *Fixed at:* the chat's drafting, which now writes US English. The record itself was corrected
     once, as new rows with the old ones retired, on the owner's written approval
     ([K-37](../evidence/03-claim-index.md#k-37)). That correction is a data repair outside the
     single writer, and is named as one ([D-40](../evidence/05-discrepancies.md#d-40),
     [D-45](../evidence/05-discrepancies.md#d-45)).
8. **Coaching feedback offered as career evidence** (2026-11-05). The coach built its offer from the
   whole reply, so feedback and instructions could be offered for the record.
   - *Fixed at:* what the coach reads as work. Only sentences Jev reads as the person's own work
     count, and sentences about the coaching are dropped
     ([K-41](../evidence/03-claim-index.md#k-41), [DEC-83](../product/07-decision-log.md#dec-83)).
9. **A new detail saved as a second piece beside its same work** (2026-12-14). The owner: "how does
   the current evidence I entered not fit in with older evidence … This is a miss."
   - *Fixed at:* Navi's input. Jev looks for the same work before Navi drafts, and Navi is told to
     write onto that piece ([K-38](../evidence/03-claim-index.md#k-38)). Pieces already saved apart
     were offered as merge cards ([K-39](../evidence/03-claim-index.md#k-39)).

## Where the implementation and the rule still disagree

Some things listed here as limited are deliberate, and they are named rather than hidden:
- Story composition writes without a person's press.
- A brought résumé is recorded without its proposal page
  ([D-05](../evidence/05-discrepancies.md#d-05)).
- Concept indexing at apply time is a model choosing concepts from a vector shortlist. It predates
  the "Jev selects" rule ([P-05](../evidence/03-claim-index.md#p-05)).
- The US-spelling change was made without an in-app press, outside the single writer
  ([D-45](../evidence/05-discrepancies.md#d-45), [D-40](../evidence/05-discrepancies.md#d-40)).
- **Approve all pending** approves every pending statement it counts, including any on later pages
  (25 a page) the person has not seen; those are filed under the assistant's suggested job when it
  names one of the person's jobs ([D-43](../evidence/05-discrepancies.md#d-43)).
- A statement approved from an assistant is the assistant's wording. No code compares it with the
  quoted source; the card asks the person to use the quote to check it
  ([D-42](../evidence/05-discrepancies.md#d-42)).
- The coach's evidence tools drop a parsed fact whose words aren't in the reply, and replace a
  restatement that adds a figure with the person's words. That is a catch-and-repair step; it is
  named in the code but keeps no count ([D-46](../evidence/05-discrepancies.md#d-46)).
- Offers from the application chat skip the figure check the evidence chat runs on its proposals
  ([D-36](../evidence/05-discrepancies.md#d-36)).
- Merge cards are saved and shown, but nothing in the app makes one
  ([D-41](../evidence/05-discrepancies.md#d-41)).

*Superseded:* until 2026-11-05 the interview coach offered the person's words on any turn where its
call offered nothing, so an offer could come before its follow-up questions. That path was replaced
by the work-statement reading and then the evidence tools
([K-41](../evidence/03-claim-index.md#k-41)).

See [Discrepancies](../evidence/05-discrepancies.md).
