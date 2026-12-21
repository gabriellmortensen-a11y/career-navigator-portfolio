# Architecture 02 — Evidence admission and acceptance

*Live `e900315` (2026-12-21) · narrative: [Knowledge 02](../knowledge/02-admission-and-acceptance.md)*

```mermaid
flowchart TD
  subgraph Paths["Ways in"]
    ADD[/Person writes on Add Evidence/]:::human
    IMP[Résumé file: deterministic parser, no model; a project section placed under a position]:::det
    CHAT([Evidence chat, Navi: proposes add, correct, enrich or retire]):::model
    GAPD([Guided gap discovery asks one question per turn, one gap at a time]):::model
    TALK[/Person tells the interview coach or the application chat about their work, or says a line is wrong/]:::human
    AST[[A connected assistant submits statements over MCP, if the person allowed submitting]]:::ext
  end

  IMP --> SUG([Editor suggests wording only; never a claim change]):::model
  SUG --> PROP[/Person reviews every job; edits employer and title; accepts or rejects suggestions; places each project/]:::human
  CHAT --> SW{{"In a gap conversation, Jev: the same work as a piece on the record? If so, Navi writes onto it, every word kept"}}:::jev
  SW --> REF{{Jev: already covered? A piece tied to nothing: Navi asks where it belongs}}:::jev
  GAPD --> STOP[Code decides each requirement part and when to stop]:::det
  STOP --> ONE[One consolidated proposal; facts accounted for by code]:::det
  TALK --> HEARD{{"Jev: does the message tell their own work? Does it say a line is wrong?"}}:::jev
  HEARD -->|coach: tells work| PARSE(["Coach's tools: one call parses pieces of work; a fact is kept only in their own words"]):::model
  PARSE --> FIND{{Jev: the same work on the record, in that job}}:::jev
  FIND --> DEC["Code proposes reuse, amend or add, each its own card"]:::det
  HEARD -->|application chat: tells work| OFFER["Code gathers their sentences across the question's turns and offers them once: added to the piece the answer rests on, or new"]:::det
  HEARD -->|says a line is wrong| DISP["Code resolves the line from a footnote number, a quote or a phrase; the change offered is to that exact record text, only the words named"]:::det
  OFFER --> REF
  REF --> FIG[Figures the person never said are reported, not removed]:::det
  ONE --> FIG
  FIG --> PICK[/"Person confirms or changes the role (guess preselected), sees the project and period, may edit a job chat's draft, and presses Save"/]:::human
  DEC --> PICK
  DISP --> PICK
  PICK -.->|optional| SRCH{{"Search my record: five nearest pieces, Jev reads whether each already says it; a report"}}:::jev
  ADD --> TICK[/Person ticks verbatim spans/]:::human
  AST --> Q[(Submission queue: never evidence; nothing that reads evidence reads it)]:::store
  Q --> APPR[/"On their own page: Approve evidence under a job, Update existing record, Add as new, Decline, or Approve all pending"/]:::human

  PROP --> CD
  PICK --> CD
  TICK --> CD
  APPR --> CD
  CD[Change Document: contract checked in code, spans verbatim, version and hash frozen]:::det
  CD -->|refused| REFU[(Kept with its reason)]:::store
  CD -->|admitted| APPLY[/Applied by the same person's press: Apply, Save or Approve/]:::human
  APPLY --> WRITE[(Source, claims, story: one role per row, composite foreign keys)]:::store
  WRITE --> DOCU[Canonical evidence document, hashed]:::det
  WRITE --> EMB[["Embeddings: in the press; after every piece for an import; as background work for an approved statement"]]:::ext
  WRITE --> CON([Concept indexing: model picks from a vector shortlist]):::model

  subgraph Auto["No person in the loop: named exception"]
    NEAR[Cosine-near fragment pairs within one role; gap answers and approved statements left apart]:::det
    SAME{{Jev: same piece of work? at least 0.6}}:::jev
    COMP[COMPOSE: a new story from the fragments' own words; fragments retired with reason]:::det
  end
  WRITE --> NEAR --> SAME --> COMP --> WRITE

  subgraph Once["Once, outside the single writer: named exception"]
    RESP["RESPELL, 2026-11-02: British spellings written again in US spelling as new rows, old rows retired; the owner's written approval, no in-app press"]:::det
  end
  RESP --> WRITE

  RET[/"Person says it is wrong, or updates a record from a statement: RETIRE; the replacement is named"/]:::human --> WRITE
  MRG[/"Person saves a merge card: the card's text becomes the piece; two pieces of the same work retired"/]:::human --> WRITE
  FLAG[/Person flags or unflags a story/]:::human --> FL[(Flag overrides the deterministic reading)]:::store
  FL -.->|excluded from| OUT[Résumés, related evidence and living-résumé links]:::det

  subgraph Never["Never a way in"]
    GRW[Growth areas, action plans and milestones]:::det
    INT[Living-résumé answers, situational interpretations included]:::det
    ART[GitHub portfolio artifacts and their owner-approved links]:::det
    JS[Interview cards, and the person's words kept for one opportunity]:::det
    RD[What the career chat or a connected assistant read]:::det
    CTX[A piece's project and period; what the person is looking for]:::det
    EX[The example walkthrough's preview account]:::det
  end
  Never -.->|never| CD
  GRW -.->|"I've done this now: the person tells the chat"| CHAT

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

**New since 2026.10.1:**
- **A connected assistant can submit, and only the person adds.** Statements wait in a queue that is
  never evidence. Approval on the person's own page writes through the same Change Document as Save,
  and records a statement would replace are retired only on Update existing record
  ([K-36](../evidence/03-claim-index.md#k-36)).
- **The coach's evidence tools** parse what was told, search the record for the same work, and
  propose reuse, amend or add; only statements of career work count
  ([K-41](../evidence/03-claim-index.md#k-41), [A-65](../evidence/03-claim-index.md#a-65)).
- **The application chat** gathers what the person tells across a question's turns and offers it
  once ([A-75](../evidence/03-claim-index.md#a-75)).
- **One piece per piece of work.** Navi writes onto the same-work piece before drafting
  ([K-38](../evidence/03-claim-index.md#k-38)), asks where a piece tied to nothing belongs
  ([K-40](../evidence/03-claim-index.md#k-40)), and a merge card joins two pieces at Save
  ([K-39](../evidence/03-claim-index.md#k-39)).
- **The save card** shows the role, the project and the period ([K-35](../evidence/03-claim-index.md#k-35))
  and offers a search of the record as proof ([K-42](../evidence/03-claim-index.md#k-42)).
- **Imports** place projects under a position and index every piece together after writing
  ([K-12](../evidence/03-claim-index.md#k-12), [K-10](../evidence/03-claim-index.md#k-10)).
- **RESPELL** ran once ([K-37](../evidence/03-claim-index.md#k-37)).

Unchanged from 2026.10.1: a line the person says is wrong is resolved by code, and the coaching
model cannot offer a removal ([A-69](../evidence/03-claim-index.md#a-69)). Growth plans, living-résumé
interpretations, portfolio artifacts, interview cards, the person's words for one opportunity and
what the chat reads are never a way in ([Knowledge 01](../knowledge/01-evidence-model.md#what-sits-beside-the-record-and-is-never-evidence)).

**Not shown, because they are known exceptions rather than the design:**
- "Accept as is" on a résumé the person brought records it through the parser and approve step,
  queued as background work, **without** the proposal page ([D-05](../evidence/05-discrepancies.md#d-05)).
- Offers from the application chat and cards from the coach's evidence tools skip the figure check
  that the evidence chat runs; the coach's tools drop or replace an unsupported fact instead, and
  keep no count ([D-36](../evidence/05-discrepancies.md#d-36),
  [D-46](../evidence/05-discrepancies.md#d-46)).
- A statement approved from an assistant is not compared with the person's quoted words
  ([D-42](../evidence/05-discrepancies.md#d-42)).
- Approve all pending also approves statements on pages the person has not opened
  ([D-43](../evidence/05-discrepancies.md#d-43)).
- No code in the app creates a merge card ([D-41](../evidence/05-discrepancies.md#d-41)).
- The single-writer test cannot see how RESPELL wrote its rows
  ([D-40](../evidence/05-discrepancies.md#d-40)).
