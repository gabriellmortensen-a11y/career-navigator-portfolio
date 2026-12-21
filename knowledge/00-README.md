# Knowledge — what is true about the person

**Section version: Knowledge 4.0** (2026-12-21) · supersedes Knowledge 3.1 (2026-10-31), Knowledge
3.0 (2026-10-25) and the Knowledge layer v2.2 ("CareerOS", 2026-07-08) · describes Live `e900315`
(2026-12-21) · see [COMPATIBILITY](../COMPATIBILITY.md)

The Knowledge section answers: **what is true about a person's career, how does information become
part of the record, and how does the system avoid claiming more than the record shows?** It depends
on no other section. Product and Applications depend on it.

| # | Document | Answers |
|---|---|---|
| 01 | [The career evidence model](01-evidence-model.md) | Roles, sources, claims, stories; the role boundary; identity and canonical text; what sits beside the record and is never evidence, including an assistant's statements waiting for approval and the project a piece belongs to |
| 02 | [Admission and acceptance](02-admission-and-acceptance.md) | Proposal vs record; the single writer and its four operations; every way in, including a connected assistant and the interview coach's evidence tools; corrections, duplicates, same work, flags |
| 03 | [Provenance and support](03-provenance-and-support.md) | Earlier conclusions vs facts; whose each record is; stated vs inferred; how support is controlled in writing; direct and related evidence; what checks do and don't do |
| 04 | [Incomplete information](04-incomplete-information.md) | Not-established states; years; roles that ended more than ten years ago; gaps; career breaks; unreadable postings; silence on a shared record |

## The three rules this section stands on

1. **A model may propose; only a person may approve** ([Knowledge 02](02-admission-and-acceptance.md)).
   Since 2026-11-16 this also covers assistants the person connects: they can only queue
   statements, and only the person's approval adds one
   ([K-36](../evidence/03-claim-index.md#k-36)). One change to the person's own words was made without
   an in-app press, and it is named: the US-spelling change of 2026-11-02, run once on the owner's
   written approval ([K-37](../evidence/03-claim-index.md#k-37),
   [D-45](../evidence/05-discrepancies.md#d-45)).
2. **Evidence from two roles never composes into one claim**, and the database enforces it
   ([Knowledge 01](01-evidence-model.md)).
3. **Unknown is never "no", and nothing is invented to fill a gap**
   ([Knowledge 04](04-incomplete-information.md)).

## What changed since Knowledge 3.1

Knowledge 4.0 is a major version because it adds a way in from outside the app, a fourth write
operation, and new rules for how the record is read. The unit of evidence, the role boundary and
the three rules above hold. Everything below was checked against the code at `3bb67d8`
(2026-12-18), and again at Live `e900315` where a file it rests on changed.

| 3.1 (2026-10-31) | 4.0 (2026-12-21) |
|---|---|
| Every way in was a page or a chat inside the app | An assistant the person connects (ChatGPT, over MCP) can queue statements if the person allowed submitting on the consent page. Nothing queued is evidence. The person approves each one on their own page, and records it would replace are retired only when they press Update existing record ([K-36](../evidence/03-claim-index.md#k-36), [Knowledge 02](02-admission-and-acceptance.md#every-way-in)) |
| One writer, three operations: ADD, COMPOSE, RETIRE | A fourth, RESPELL, ran once: the record's British spellings, which the owner never wrote, were written again in US spelling as new rows and the old rows retired. It was written outside the single writer, and the test that guards the writer cannot see it ([K-37](../evidence/03-claim-index.md#k-37), [D-40](../evidence/05-discrepancies.md#d-40)) |
| The interview coach offered the person's own words, by code, when its call offered nothing | Only statements of the person's career work become evidence. The coach's evidence tools parse what was told, search the record for the same work, and propose reuse, amend or add, each as a card the person saves ([K-41](../evidence/03-claim-index.md#k-41)) |
| Duplicates: only word-for-word copies were removed | Still so. In addition, Navi writes new detail onto the piece of the same work before drafting ([K-38](../evidence/03-claim-index.md#k-38)), asks before offering a piece tied to nothing ([K-40](../evidence/03-claim-index.md#k-40)), and any save card can search the record to show whether it already says it ([K-42](../evidence/03-claim-index.md#k-42)). A merge card joins two pieces at the person's Save, but no code in the app makes one yet ([K-39](../evidence/03-claim-index.md#k-39), [D-41](../evidence/05-discrepancies.md#d-41)) |
| A correction showed what was wrong and what was right | The correction card shows the piece once, as tracked changes ([K-15](../evidence/03-claim-index.md#k-15)) |
| Kept beside the record: Growth, plans, words for one opportunity, interpretations, portfolio artifacts, what the chat reads | Also: assistant statements waiting for approval, the project and period a piece belongs to ([K-35](../evidence/03-claim-index.md#k-35)), what the person is looking for, and an invented preview account for the example walkthrough ([Knowledge 01](01-evidence-model.md#what-sits-beside-the-record-and-is-never-evidence)) |
| Years counted only from the person's words; employment dates never used | The person can say they did it the whole time they held a role, and Navi then writes the fact with that role's dates ([K-26](../evidence/03-claim-index.md#k-26)). A role that ended more than ten years ago never counts toward a requirement in the résumé review or in Navi ([K-47](../evidence/03-claim-index.md#k-47)) |
| No Live bullet was read against the evidence | Still none against the evidence. Two narrower Jev readings were added: a merged bullet must still state its direct-evidence bullet ([K-43](../evidence/03-claim-index.md#k-43)), and a reworded bullet follows the story its new words describe ([K-45](../evidence/03-claim-index.md#k-45)). Related evidence reaches the writer marked and is never counted as covering a requirement ([K-44](../evidence/03-claim-index.md#k-44)) |
| Flagged stories were left out of bullets, summaries and shared links | Also left out of related evidence ([K-17](../evidence/03-claim-index.md#k-17)) |

## What changed since Knowledge 3.0

Knowledge 3.1 added content and changed no rule.

| 3.0 (2026-10-25) | 3.1 (2026-10-31) |
|---|---|
| The evidence chat proposed additions, corrections and retirements | The interview coach and the application chat also offered the person's own words, by code, as an addition to their record or to the piece an answer rests on. A line the person says is wrong became a correction to that exact text. Every one still went through their Save and the Change Document. (The coach's part was replaced in November 2026; see the 4.0 table above) |
| Growth areas were the one list kept apart from evidence | Also kept apart: Growth action plans, the person's words for one opportunity, living-résumé interpretations, GitHub portfolio artifacts, and what the career chat reads |
| Earlier conclusions carried a label in nine coaching policies | Every record the chat reads also says whose it is: the person's record, the employer's words, an estimate, a simulated reviewer, unverified research ([Knowledge 03](03-provenance-and-support.md#every-record-the-chat-reads-says-whose-it-is)) |
| No Live résumé text was read against the evidence | Bullets still were not. Since 2026-10-28 each summary sentence is read by Jev against the stories it cites, and the result is reported ([Knowledge 03](03-provenance-and-support.md#how-support-is-handled-in-résumé-writing)) |
| Flagged stories were left out of résumé bullets and shared links | Also left out of the stories résumé summaries are written from ([K-17](../evidence/03-claim-index.md#k-17)) |
| *Tune my evidence* counted years its own way | That page was retired on 2026-10-30. Career Direction's role pages keep its reading, and its years rule ([Knowledge 04](04-incomplete-information.md#years-are-counted-only-from-what-the-person-said)) |

## What changed since Knowledge 2.2

| 2.2 (2026-07-08) | 3.0 (2026-10-25) |
|---|---|
| Hand-maintained Markdown libraries for one person, in git | A multi-tenant PostgreSQL record with row-level security |
| "Verified evidence" meant a person edited and committed a file | A Change Document with a deterministic contract, applied by a person's press |
| Libraries by topic (projects, metrics, stories, bullets) | Roles → sources → verbatim claims → stories; topic views are derived, not stored |
| Principle: "Every generated artifact must remain interview-defensible and traceable to verified evidence" | **Same principle.** Each bullet now names its story by schema, and the database refuses a cross-role citation |
| Major / minor / patch versioning of libraries | Per-row provenance, versioned contracts and governed policy documents |

The 2.2 libraries' contents are private career records and are **not** reproduced in this portfolio.
Only their structure and purpose are described.
