# Architecture 04 — Résumé planning, writing and review

*Live `e900315` (2026-12-21) · narrative: [Applications 03](../applications/03-resume-planning-writing-review.md) · case study: [02](../case-studies/02-preventing-unsupported-claims.md)*

The **red dashed edges** mark where the job's own text flows. The requirement list reaches the
**selector**, Jev's **related-evidence** and **importance** readings, and the **readers**. The raw
posting reaches the summary **planner** and a code check for copied wording. Neither reaches any
**writer** (bullet, summary, role or merge), the **editor** or **Fix**.

The **amber dashed edges** mark text a model wrote after reading the posting: the planner's needs,
and the brief it builds from them. The summary writers read that brief, without its
employer's-problem field. This is how the posting's vocabulary can reach a summary
([A-83](../evidence/03-claim-index.md#a-83)).

Since 2026-12-11 every model box except the subheadings step runs on Claude Sonnet 5.5, the host's
default; the subheadings step runs on Claude Haiku 5.5 ([P-40](../evidence/03-claim-index.md#p-40), [P-41](../evidence/03-claim-index.md#p-41)).

```mermaid
flowchart TD
  PRESS[/"Person presses Write my résumé: on the résumé page, Apply's card or the list menu; one run per opportunity; refused without an assessment"/]:::human
  SEL["Selection from the frozen reading: chosen story and alternates per requirement; retired stories and roles ended over ten years ago skipped"]:::det
  FLAG["Flagged stories removed; the person's flag overrides"]:::det
  SHARED{{"Jev: do two stories state the same fact? cosine 0.70, then at least 0.85"}}:::jev
  RELATED{{"Jev: related evidence for a requirement with no chosen story; top 8 at 0.5; never counted as covering it"}}:::jev
  MUST["Must-haves of the job's newest reading: their pieces added; the person's Use-it bullets carried in their words"]:::det
  POOL["Per-role pool: chosen and related stories, then the rest, numbered"]:::det

  REQ[("Job requirements R1 to Rn, ranked")]:::store
  POST[("The posting text")]:::store

  subgraph Bullets["Bullets: every role at once"]
    PICK(["Selector picks among the rest by number"]):::model
    COPY["Code copies the stories verbatim"]:::det
    GUARD["Guard: a writer prompt carrying the requirements block is refused"]:::det
    DRAFT(["Writer drafts each bullet as its finished line: story number by schema enum, what was done, at most two results, the line"]):::model
    KEEP(["Selector orders the drafts by number; none cut"]):::model
    LONG{"Longer than two printed lines, 220 characters?"}:::det
    TIGHT(["Writer shortens only those, to at most 25 words, each in its own place"]):::model
  end

  STORE[("Bullets stored UNGROUNDED: chosen, then related, then fill-ins, in ranking order; the person's bullets as their edits; database refuses a cross-role citation")]:::store

  subgraph Summaries["Summaries: started beside the bullets"]
    NEEDS(["Planner reads the posting: purpose and 3 to 5 needs"]):::model
    JOURNEY(["Career journey written once from the stories, when none is saved"]):::model
    MATCH{{"Jev classes each story against each need: direct or transferable, at 0.5"}}:::jev
    EARLY{{"Jev: stories of roles over ten years old that show a must-have become earlier work"}}:::jev
    PLAIN(["Stories, journey and role summaries restated in plain words; kept for reuse"]):::model
    BRIEF(["Planner writes the positioning brief; assertions cite stories by enum (not required)"]):::model
    BCHK{{"Jev reads each brief assertion against its original stories; reported"}}:::jev
    WRITE(["Professional summary writer: three schema fields, each opening with a capital; a guard refuses the opening of any long requirement or posting line"]):::model
    ROLEW(["One writer per role with bullets, all at once: 1 to 3 sentences, held by code"]):::model
    VER{{"Jev reads each sentence against the original stories it cites"}}:::jev
    CODEF["Code flags: opener, figures, tool lists, logistics, copied posting wording, length"]:::det
    PLACE["Placed as written, never replaced; findings kept with the run"]:::det
  end

  subgraph Grouping["Subheadings: every role of five or more bullets"]
    LBL(["Haiku labels each bullet's type of action"]):::model
    JGRP{{"Jev groups the labels down to five"}}:::jev
    NAME(["Haiku names, splits and combines sections; flags bullets that read as one"]):::model
    IMP{{"Jev reads each bullet and subheading against the requirement lines; importance"}}:::jev
    MERGE(["Haiku writes each flagged set as one line from its stories; a direct-evidence story leads"]):::model
    MCHK{{"Kept only if every figure in it is found in the stories, at most 27 words, and, with a direct story, Jev reading it as still stated"}}:::jev
    LAST(["Haiku last pass: three or four bullets a section"]):::model
  end

  PRESS --> SEL
  SEL --> FLAG
  FLAG --> SHARED
  SHARED --> POOL
  FLAG --> RELATED
  RELATED -->|related stories, marked| POOL
  SEL --> MUST
  MUST -->|must-have pieces| POOL
  REQ -.->|requirements without the job title| RELATED
  POOL --> PICK
  REQ -.->|requirements, most important first| PICK
  REQ -.->|requirements| KEEP
  PICK -->|numbers only| COPY
  POOL -->|chosen and related stories, without asking| COPY
  COPY --> GUARD
  GUARD --> DRAFT
  DRAFT --> KEEP
  KEEP -->|an order only| LONG
  LONG -->|yes| TIGHT
  LONG -->|no| STORE
  TIGHT --> STORE

  POST -.->|the posting| NEEDS
  NEEDS --> MATCH
  FLAG -->|unflagged stories of the roles that may get bullets| MATCH
  MATCH -->|matched stories| PLAIN
  JOURNEY --> PLAIN
  MUST -->|must-haves| EARLY
  EARLY -->|earlier work| BRIEF
  NEEDS -.->|the planner's reading of the posting| BRIEF
  PLAIN --> BRIEF
  STORE -->|the bullets| BRIEF
  BRIEF --> BCHK
  BRIEF -.->|brief without the employer's problem| WRITE
  BRIEF -.->|the role's pillars| ROLEW
  PLAIN -->|stories behind the role's bullets| ROLEW
  STORE -->|the role's bullets| ROLEW
  WRITE --> VER
  ROLEW --> VER
  VER --> CODEF
  POST -.->|compared for copied wording| CODEF
  CODEF --> PLACE

  STORE --> COMPS(["Competencies from bullets only; uncited ones dropped; written while the summaries finish"]):::model
  COMPS --> ENR["Enrichment waits for the summaries and stores them as written, UNGROUNDED"]:::det
  PLACE --> ENR
  ENR --> EST["Review phase: page estimate cut; never a job's last bullet or a must-have's last"]:::det
  EST --> LBL
  LBL --> JGRP
  JGRP --> NAME
  NAME --> IMP
  REQ -.->|requirement lines| IMP
  IMP --> MERGE
  MERGE --> MCHK
  MCHK --> LAST
  LAST --> EDIT(["Editor reads every line once; lists what it considered before any error"]):::model
  EDIT --> GATE["Gate: no new figure or name, no negation change, at most 6 words"]:::det
  GATE --> VERIFY(["Editor verify read"]):::model
  VERIFY --> LABEL{{"Jev: repeats labels beside the editor; nothing removed"}}:::jev
  LABEL --> FIT["Printed-page fit after the editor, on the exported PDF: fill-ins, then related, then chosen by importance; never headings or a job's last bullet"]:::det
  FIT --> RCPT["Receipt: each must-have with no bullet; reported"]:::det
  RCPT --> CHECKS["Code checks: first person, a summary under every role, the editor's reading"]:::det
  CHECKS --> PAGE["Written résumé: numbered lines; what it was written for; checks; findings on the summaries; red button where a summary is missing"]:::det
  PAGE --> PERSON[/"Person rewords, reorders, removes (no review starts); presses for the readers, Fix, the red button or Group; uses Navi's bullets; downloads"/]:::human
  PERSON -->|presses for the assessment| REVW(["Two readers, recruiter and hiring manager: rows, calls and must-have checklists; report only"]):::model
  REQ -.->|requirements without eligibility lines; education labeled a risk| REVW
  REVW --> NEXT(["What to do next: actions, e.g. add a missing result"]):::model
  PERSON -->|a reworded line| CITE{{"Jev reads what its new words show: cited only for that; linked to the story they describe"}}:::jev
  PERSON -->|red button| MISS(["Writes only the missing summary from the build's own brief (or a new one when none was kept); findings shown"]):::model
  PERSON -->|Fix a line, at most 2 attempts| FIX(["Line rewrite from its own evidence; never a summary on these résumés"]):::model
  FIX --> FGATE["Gate: numbers, new words, relation and agency"]:::det
  FGATE -->|both readers and a fresh editor reading| REVW
  PERSON -->|Group, on an older résumé| GRP["The same ten steps over that résumé, after its editor; then the page fit"]:::det
  PERSON -->|Use it on a bullet Navi drafted| NAVI["Saved as the person's own edit, outside the writer and the editor"]:::det
  PERSON -->|download, print, preview on Apply| PDF["The same PDF export the page fit measured"]:::det

  linkStyle 8,10,11,21,39,49,63 stroke:#dc2626,stroke-width:2px,stroke-dasharray:5 5
  linkStyle 28,32,33 stroke:#c2410c,stroke-width:2px,stroke-dasharray:3 3

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

**How a press becomes a run.** The Write press, from the résumé page, Apply's card or the list
menu, and two tool functions all start a draft through one service: it checks for a run in flight,
an assessment, a career-gap question and the posting under a lock on the opportunity's row, so two
presses cannot open two runs, and its worker prepares the posting and then writes. The ChatGPT
connection serves no draft tool ([A-161](../evidence/03-claim-index.md#a-161),
[A-37](../evidence/03-claim-index.md#a-37)).

**Where the coverage rules sit.** Every chosen story is written without asking, and so is the
related evidence for a requirement with no chosen story
([A-11](../evidence/03-claim-index.md#a-11), [K-44](../evidence/03-claim-index.md#k-44)). The order
of the requirements, the bullets and the subheadings is the ranking frozen with the assessment
([A-125](../evidence/03-claim-index.md#a-125)). A new résumé carries the readers' must-haves and the
person's own bullets ([A-138](../evidence/03-claim-index.md#a-138)); the grouped page fit does not
protect them ([D-69](../evidence/05-discrepancies.md#d-69)).

**What runs at the same time:**
- The summaries' preparation (needs, the career journey when missing, Jev's classes, earlier work,
  plain words) runs beside the bullets ([A-88](../evidence/03-claim-index.md#a-88)).
- Every role's bullets are written at once.
- The professional summary writer and every role writer run at once.
- Competencies are written while the summaries finish. Enrichment waits for the summaries.
- The editor runs alone in the build, with Jev's repeats labels read beside it. The readers and
  What's Next run later, only when the person presses for them
  ([A-136](../evidence/03-claim-index.md#a-136)).

**Where the "one writer, one editor" rule bends.** The subheadings step writes merged lines after
the bullet writer and before the editor, set by the owner knowingly against the standing rule
([A-99](../evidence/03-claim-index.md#a-99), [K-43](../evidence/03-claim-index.md#k-43),
[D-09](../evidence/05-discrepancies.md#d-09)). Fix re-runs the readers and the editor
([D-70](../evidence/05-discrepancies.md#d-70)). A bullet Navi drafts and the person uses goes onto the
résumé outside both passes ([A-133](../evidence/03-claim-index.md#a-133)).

**What the diagram does not show, because it does not run on Live:**
- **Clause-level grounding.** The run records it as skipped. Two narrower Jev readings were added:
  a merged line must still state the direct-evidence bullet it replaces, and a reworded bullet is
  linked to the story its words describe; neither is a support check against the evidence
  ([K-23](../evidence/03-claim-index.md#k-23)).
- **The older flow's post-hoc checks**: relation, agency, copied phrases, named artifacts and figure
  conflicts ([A-20](../evidence/03-claim-index.md#a-20)).
- **The earlier summary paths**: the four-step summaries and the summary tool. Both are still in the
  code with no caller ([A-101](../evidence/03-claim-index.md#a-101)).
- **The polish experiment** (Beta, closed; [A-97](../evidence/03-claim-index.md#a-97)).
- **Removed Beta labs**: writing-quality measurements, and career themes, major outcomes and the
  evidence timeline. They were removed from Beta on 2026-12-14, when Beta was put on Live's code,
  and remain only on branches ([A-98](../evidence/03-claim-index.md#a-98),
  [A-100](../evidence/03-claim-index.md#a-100)).
