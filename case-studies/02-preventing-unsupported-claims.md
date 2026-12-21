# Case study 02 — Preventing unsupported claims in tailored résumés

**One line:** Instead of catching overreach after a model writes, I changed what the writer is
allowed to see. Selection is done on the job's requirements; writing is done from the selected
evidence only; each bullet is bound to its source by a schema.

**Audience notes.** *Product:* the trade between tailoring and truthfulness. *Technical:* exactly
what each stage receives, and the residual risks. *TPM:* how the "fix it at the source" rule changed
the roadmap.

---

## Customer problem and context

A tailored résumé has to do two things that pull against each other:
- speak to what this job asks for;
- say nothing the person can't back up.

The common approach gives the writer the posting and the person's history and asks for a
"tailored" résumé. It produces confident, relevant text, and it also produces "led" where the
evidence says "supported", figures nobody stated, and the posting's own phrases presented as
experience.

The earlier flow in this product took that approach and then tried to *catch* the problems. The
writer saw each requirement it was answering. Five checks ran afterwards:
- relation and agency preservation;
- phrases copied from the posting;
- named tools claimed but missing;
- conflicting figures;
- optional assertion-level grounding.

On Beta, 52 of 265 bullets carried phrases copied from the requirement, nearly all on one test
account; on Live it was 2 of 220 ([M-43](../evidence/04-metric-ledger.md#m-43)). Grounding alone took 493.5 s of a 14-minute
generation ([M-35](../evidence/04-metric-ledger.md#m-35)). Each catch either dropped a line or
triggered another rewrite.

## My ownership

- **I set the rule** (2026-10-13): defects are fixed at the stage that produces them. A later step
  that notices and rewrites is not a fix. Reviewers and checks may detect and report.
- **I designed the replacement flow by doing it by hand.** I played recruiter and writer myself,
  section by section, and that beat every engineered variant the agents had built. My instruction
  was to reproduce exactly those four steps, and never to pass the writer the recruiter's text about
  what to write ([A-11](../evidence/03-claim-index.md#a-11)).
- **I judged changes by bullets, not by elegance.** A more selective picker produced shorter résumés
  with no reviewer gain, so it was reverted ([A-21](../evidence/03-claim-index.md#a-21)).
- **I found the defects that drove the last changes by reading Live résumés:**
  - a flagged belief-statement leading a role;
  - eligibility-based declines;
  - a near-duplicate bullet;
  - stories selection had chosen that never reached the page, and merged lines that dropped the
    direct evidence (November and December; [A-11](../evidence/03-claim-index.md#a-11),
    [K-43](../evidence/03-claim-index.md#k-43)).

## Constraints

- **One writer pass, one editor pass, no loops.** No regeneration after review
  ([Product 02 §5](../product/02-principles.md#5-one-writer-pass-one-editor-pass-no-loops)).
- **No extra model calls in the build to prevent problems.** Prevention had to come from inputs and
  shapes ([A-17](../evidence/03-claim-index.md#a-17)).
- **Most bullets wins.** A résumé with fewer bullets reads as less evidence
  ([M-18](../evidence/04-metric-ledger.md#m-18)).
- **Low cost and a few minutes per résumé**, for someone applying to many jobs. On gpt-5-mini in
  October the language-model stages cost about $0.11 a résumé
  ([M-03](../evidence/04-metric-ledger.md#m-03)), with a median of 207 s
  ([M-05](../evidence/04-metric-ledger.md#m-05)). Those figures are dated history: the default
  model has been Claude Sonnet 5.5 since 2026-12-11 ([P-40](../evidence/03-claim-index.md#p-40)),
  and the one Sonnet run measured is a different system state, not a cost per résumé
  ([M-115](../evidence/04-metric-ledger.md#m-115)).

## Alternatives considered

| Option | Outcome |
|---|---|
| Writer sees requirements; checks catch overreach | The older flow. Detection was real, but the defects were still produced, and grounding dominated run time ([A-20](../evidence/03-claim-index.md#a-20)) |
| Automatic repair phase after review | Shipped and removed the same day (2026-10-12): it was catch-and-repair, with extra calls on every build |
| Content plan with labeled story parts and evidence-isolated writing | Built on a branch (12 commits); superseded before deployment by the simpler flow |
| Tell the selector which requirement each story shows, and how strongly | Tried on Beta. Bullets fell from 18–20 to 10–13 with no reviewer gain. Reverted in 23 minutes ([M-18](../evidence/04-metric-ledger.md#m-18)) |
| **Recruiter selects by number; writer writes only from what was selected** | **Chosen** |

## Decision and reasoning

**Selection is where the job belongs. Writing is where the evidence belongs.** Keep the two apart.

- **Selection decides coverage.** Every story selection chose for a requirement is written without
  asking, and so is the related evidence chosen for a requirement with no story of its own
  ([A-11](../evidence/03-claim-index.md#a-11), [K-44](../evidence/03-claim-index.md#k-44)).
- **The selector**, a model playing a recruiter, sees the job title, the requirements most
  important first, and the remaining stories numbered. It answers **numbers only**.
- **Code copies the stories verbatim** into the writer's prompt.
- **The writer** sees those stories and its own draft. It never sees the requirements, the posting
  or anything the selector wrote. It is not given the posting's phrasing to borrow.
- **Each bullet must name the story it came from.** The API holds the answer to a schema whose story
  number is an enum of the stories it was given ([A-13](../evidence/03-claim-index.md#a-13)).
- **The database refuses** a bullet that cites another role's evidence
  ([K-02](../evidence/03-claim-index.md#k-02)).
- **The readers and the checks report**; they don't rewrite. The readers run only when the person
  presses for them ([A-136](../evidence/03-claim-index.md#a-136)); three code checks read every
  finished résumé ([A-137](../evidence/03-claim-index.md#a-137)). The one editor pass may only
  change wording, through a code gate: no new figure or name, no negation change, ≤ 6 words
  ([A-16](../evidence/03-claim-index.md#a-16)).
- **Two exceptions to "one writer pass".** Since 2026-11-10 the subheadings step can write two to
  four similar bullets as one line, after the writer and before the editor. I set it knowingly
  against the rule ([D-09](../evidence/05-discrepancies.md#d-09),
  [A-99](../evidence/03-claim-index.md#a-99)). Its writer sees stories, never the requirements, and
  a set holding direct evidence is led by it ([K-43](../evidence/03-claim-index.md#k-43)). And a
  bullet the person takes from Navi goes onto the résumé as their own edit, outside both the writer
  and the editor ([D-64](../evidence/05-discrepancies.md#d-64),
  [A-133](../evidence/03-claim-index.md#a-133)).

The stage-by-stage table, with what each stage receives, is in
[Applications 03](../applications/03-resume-planning-writing-review.md#stage-by-stage-what-each-stage-receives).

## Implementation

Up to four calls per section, sections in parallel, as on Live `e900315`:

| Step | Who | Gets | Answers |
|---|---|---|---|
| 1 | Selector | Requirements + the stories not already chosen, numbered | The story numbers to add |
| 2 | Writer | The chosen, related and picked stories (copied by code) | Each bullet as its finished line, tagged with its story by schema |
| 3 | Selector | Requirements + numbered drafts | An order; no draft is cut |
| 4 | Writer | Only bullets longer than 220 characters | Shorter text, each in its own place |

Then code stores the bullets by tier in the requirement ranking's order
([A-125](../evidence/03-claim-index.md#a-125)), the subheadings step groups long roles, the editor
reads once, and the page is fitted to the printed PDF after the editor
([A-18](../evidence/03-claim-index.md#a-18)). The readers run when the person presses for them.

*Note, 2026-12-21: until 2026-11-05 step 1 picked among every story and step 3 chose which pieces
to keep ([A-11](../evidence/03-claim-index.md#a-11)). Since 2026-10-29 each bullet is drafted as its
finished line ([A-91](../evidence/03-claim-index.md#a-91)). Since 2026-10-28 the summaries are
written separately, from a positioning brief ([A-82](../evidence/03-claim-index.md#a-82),
[A-101](../evidence/03-claim-index.md#a-101)).*

Defects found in use were fixed at the stage that produced them:

| Observed (date) | Producing stage | Change |
|---|---|---|
| A flagged belief-statement opened a role (10-13) | Selection input | Flagged stories removed before the selector sees them; the person can override; since 2026-12-12 also from related evidence ([K-17](../evidence/03-claim-index.md#k-17)) |
| 73% of executive and 96% of role summaries over the readability limit (10-22) | Writer output shape | At most 3 sentences of at most 15 words (2 for a role summary) instead of one text "of at most N words": **0 of 20** over on replay ([M-17](../evidence/04-metric-ledger.md#m-17)). *Superseded on 2026-10-28 by summaries from a positioning brief ([A-101](../evidence/03-claim-index.md#a-101))* |
| 17 bullets from 15 stories, so every bullet after the first split was stored against the wrong story (10-24, [M-56](../evidence/04-metric-ledger.md#m-56)) | Writer output shape | The story number moved into the schema |
| The same fact written twice because two stories said it (10-24) | Writer input | Sentences two stories share reach the writer once (cosine ≥ 0.70, then Jev ≥ 0.85) ([A-14](../evidence/03-claim-index.md#a-14)) |
| Both reviewers declined an above-typical résumé on citizenship and a degree (10-19) | Reviewer input | Eligibility lines never sent; education labeled a risk ([A-04](../evidence/03-claim-index.md#a-04)) |
| Professional summaries opened with a lowercase fragment: 7 of 17 (11-04, [M-107](../evidence/04-metric-ledger.md#m-107)) | Writer output shape | The answer's schema requires each sentence to open with a capital ([A-82](../evidence/03-claim-index.md#a-82)) |
| The selector left out winning stories, and its keep step cut requirements' only bullets (11-05) | Selector input and output | Chosen stories written without asking; the keep step only orders: 49 requirements answered vs 44 on one job ([A-11](../evidence/03-claim-index.md#a-11), [M-102](../evidence/04-metric-ledger.md#m-102)) |
| Merged lines dropped the direct-evidence story: 20 of 29 made (12-11) | Merge input and rule | The direct story marked and leading; a merge kept only where Jev reads it as still stating that bullet: none of 5 dropped it ([K-43](../evidence/03-claim-index.md#k-43), [M-97](../evidence/04-metric-ledger.md#m-97)) |
| Fill-ins printed while chosen stories were cut: 15 cut, 53 fill-ins printed, on ten postings (12-11) | Store order | Bullets stored chosen first, then related, then fill-ins, each in ranking order ([A-125](../evidence/03-claim-index.md#a-125), [M-104](../evidence/04-metric-ledger.md#m-104)) |
| An editor correction pushed a full page onto a third sheet (12-14) | Stage order | The page fitted after the editor, on the words the person downloads: 3 of 3 test résumés on two pages ([A-18](../evidence/03-claim-index.md#a-18), [M-109](../evidence/04-metric-ledger.md#m-109)) |
| Retired stories filled spare room: 8 of 24 stories for one job (11-09) | Selection input | Alternates skip retired stories too ([A-94](../evidence/03-claim-index.md#a-94), [M-99](../evidence/04-metric-ledger.md#m-99)) |

## Verification

- **Unit test:** no writer prompt contains the requirements
  ([A-12](../evidence/03-claim-index.md#a-12)).
- **Schema tests:** bullet attribution and the role constraint.
- **Story attribution:** since 2026-10-24 each bullet carries its story number, held by the schema.
  Before that, attribution was positional and could be wrong ([M-56](../evidence/04-metric-ledger.md#m-56)).
- **Checks on every résumé** ([A-137](../evidence/03-claim-index.md#a-137)): no first person in a
  line the system wrote, a summary under every role, and the editor's reading finished. They report
  only. Over 4,976 stored lines on Beta the first-person check flagged every real first-person line, and
  none of the 13 lines whose "me", "my", "we" or "our" belongs to a name (such as "My Account");
  it was calibrated on those lines
  ([M-105](../evidence/04-metric-ledger.md#m-105)).
- **Live telemetry**, 32 résumés, 2026-10-21 → 10-24, on gpt-5-mini with the readers in every
  build (dated history, not today's cost):
  - mean 17.6 bullets ([M-07](../evidence/04-metric-ledger.md#m-07));
  - about $0.11 in language-model calls per résumé ([M-03](../evidence/04-metric-ledger.md#m-03));
  - median 207 s ([M-05](../evidence/04-metric-ledger.md#m-05)).
- **On Claude Sonnet 5.5**, one Live résumé: 149 s and $0.331 in all
  ([M-115](../evidence/04-metric-ledger.md#m-115)). One run of a different system state; it is not
  set beside the figures above as a trend.

## Results and limitations

**What the design achieves:**
- The writer is not given the posting to copy (posting language can still arrive through saved
  evidence; see limit 5). *Note, 2026-10-31: this holds for the bullet writer. Since 2026-10-28 a
  summary planner reads the posting, and its brief reaches the summary writers by design
  ([A-83](../evidence/03-claim-index.md#a-83)).*
- It can only attribute a bullet to a story it was given.
- It cannot attribute across roles.
- The checks that used to drop lines afterwards became unnecessary, or are kept only for measurement.
  *Note, 2026-12-21: the checks added since report and never change a line
  ([A-137](../evidence/03-claim-index.md#a-137)).*

**What it does not achieve. This design is not hallucination-proof:**
1. **No code compares final text with the evidence on Live.** Every bullet is stored `UNGROUNDED`.
   "Use only the facts in the text above" is an instruction, not a check
   ([K-23](../evidence/03-claim-index.md#k-23)). *Note, 2026-10-31: still true of bullets. Since 2026-10-28 Jev reads each
   summary sentence against the stories it cites and the result is reported, never enforced
   ([A-84](../evidence/03-claim-index.md#a-84)). Note, 2026-12-21: two narrower Jev readings were
   added. A merged line must still state the direct-evidence bullet it replaces, and a reworded
   bullet is linked to the story its words describe. Neither compares a bullet with all of its
   evidence ([K-23](../evidence/03-claim-index.md#k-23)).*
2. **"Supported" → "led" is not checked at build time.** The agency check runs only inside Fix,
   and not on the lines the subheadings step merges ([D-08](../evidence/05-discrepancies.md#d-08)).
3. **The withholding is partly enforced.** It rests on code-built prompts plus a unit test. The
   runtime guard is a substring check with no test of its own, and the declared "forbidden inputs"
   check isn't executed in this flow ([D-07](../evidence/05-discrepancies.md#d-07)).
4. **Strong evidence can still be written weakly.** About 1 in 6 requirements assessed strong came
   out partial or absent on the reviewed résumé, a figure from a Beta commit
   ([M-57](../evidence/04-metric-ledger.md#m-57)). The fix tried for it shortened résumés and was reverted. The
   question is open.
5. **Posting language can still enter through the evidence**, via gap-chat drafts the person saves.
   *Note, 2026-10-31: since 2026-10-28 it can also reach the summaries through the planner's brief
   ([A-83](../evidence/03-claim-index.md#a-83)), and the chat can read a posting when the person asks what it says
   ([K-31](../evidence/03-claim-index.md#k-31)).*
6. **A second writing stage runs after the writer.** The subheadings step's merges are written on
   Claude Haiku; a merge with no direct-evidence story is checked only for figures and length
   ([D-09](../evidence/05-discrepancies.md#d-09)).
7. **Must-haves are not protected on a grouped page.** A new résumé carries the readers'
   must-haves, but the page fit used by every résumé with a long role can cut a must-have's last
   bullet ([A-138](../evidence/03-claim-index.md#a-138),
   [D-69](../evidence/05-discrepancies.md#d-69)).
8. **Navi's bullets skip the writer and the editor.** A bullet the person accepts from Navi goes
   onto the résumé as their own edit. Code says an unstated figure or an overlong line beside the
   draft, but the editor and the written checks don't run on it
   ([D-64](../evidence/05-discrepancies.md#d-64), [A-133](../evidence/03-claim-index.md#a-133)).

**The one deliberate repair step is Fix.** It is person-pressed: the person decides a line should
be repaired. The rewrite passes a deterministic gate covering numbers, new words, relation and
agency. It is named as catch-and-repair, not presented as prevention ([A-17](../evidence/03-claim-index.md#a-17)).
It then runs both readers and a fresh editor reading again, whether or not the person had asked for
the readers ([D-70](../evidence/05-discrepancies.md#d-70)).

## What changed after learning from use

1. **The roadmap changed shape.** Every proposal of the form "add a check that fixes X" became
   "which stage produced X, and what input or shape makes X impossible?". That is why summaries got
   a sentence shape and bullets got a schema.
2. **I stopped optimizing selection precision.** The experiment that made the selector smarter made
   résumés shorter. The measurement rule now is: bullets and stories first, then what reviewers
   find. In November I took the choice of chosen stories away from the selector altogether
   ([DEC-85](../product/07-decision-log.md#dec-85)), and a change now has to do better than Live,
   with gains and losses listed ([DEC-84](../product/07-decision-log.md#dec-84)).
3. **I learned to read the review as an instrument, not a judge.** The reviewers are model
   personas. Their verdicts calibrate the system against itself, which is useful for consistency and
   says nothing about real recruiters ([D-19](../evidence/05-discrepancies.md#d-19)). Their calls
   are now worded as likelihoods, and a fit-band display beside real outcomes is not a
   calibration. Since 2026-12-11 they run on Claude Sonnet 5.5, so verdicts before and after that
   date are not one series ([D-51](../evidence/05-discrepancies.md#d-51)).
4. **Checks were added as reports.** When I asked for cheap deterministic checks, each was built to
   report only; when one found a defect, the stage that produced it was changed. The page count is
   the example: it moved the page fit behind the editor
   ([DEC-122](../product/07-decision-log.md#dec-122), [DEC-127](../product/07-decision-log.md#dec-127)).
5. **Next.** Restore an automated support measurement on Live résumés as a report, not a gate, so the
   residual risk is measured instead of assumed ([Roadmap](../ROADMAP.md)).
