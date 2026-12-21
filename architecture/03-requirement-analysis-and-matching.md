# Architecture 03 — Requirement analysis and evidence matching

*Live `e900315` (2026-12-21) · narrative: [Applications 01](../applications/01-job-analysis-and-assessment.md) · two language-model calls on this path, both stated exceptions: reading a line that lists several asks ([A-05](../evidence/03-claim-index.md#a-05)) and reading what the job is about, which also orders the qualifications ([A-124](../evidence/03-claim-index.md#a-124), [A-125](../evidence/03-claim-index.md#a-125))*

```mermaid
flowchart TD
  POST[/Person saves a posting: Quick add, Discover Save, or paste/]:::human
  POST --> READ["Rules read every line: ask, about, logistics, unclear; never drop silently; a sentence opening with Or stays with its requirement; title and employer by rules"]:::det
  READ --> SIFT{{Jev, first reading only: is this line a requirement? below 0.5 set aside, retired not deleted}}:::jev
  SIFT --> WORD[Rules reword employer-only names so any candidate could show the work]:::det
  WORD --> KIND[Rules split facts to confirm: degree, eligibility, location, bare years]:::det
  KIND --> FREEZE[(Requirements frozen with a fingerprint; a press against drift is refused and the page says why)]:::store

  PRESS[/Person presses Assess my fit/]:::human
  PRESS --> FREEZE
  FREEZE --> TIER[Rules give each line the posting's own tier: required, nice to have, responsibility, aside]:::det
  TIER --> ABOUT(["One call per posting, the posting alone (Claude Haiku by assignment): what the job is about, what each reader looks for, the order inside each tier"]):::model
  ABOUT --> RANK[(Job summary and requirement order frozen with the reading; an estimate where the posting has no split)]:::store

  subgraph Match["Matching, per requirement"]
    NOM[Three nominators, top 8 each: best sentence, whole story, shared named terms]:::det
    EMB[[Embeddings]]:::ext
    READJ{{Jev reads: story related at least 0.3, then sentences; passage of up to 3 sentences gets credit}}:::jev
    VERD[Direct at 0.5 or above, else supporting; named-tool cap; a story wins at most 3 requirements]:::det
  end
  FREEZE --> DIV(["The posting's long lines listing several asks are read once, in one call (Claude Haiku by assignment)"]):::model
  DIV --> ADMIT["Code keeps an ask only if made of the line's own words plus joining words; the line is retired, its asks appended, the set re-frozen"]:::det
  ADMIT --> NOM
  EMB --> NOM
  NOM --> READJ --> VERD
  VERD --> SEL[(Selection recorded: chosen story and alternates per requirement)]:::store

  SEL --> CORE{{"Jev: is it core? would a recruiter or a hiring manager pass without it? is it about the role, not something a candidate could show? (asked once, cached)"}}:::jev
  CORE --> ASSESS["Strong, light, missing; gap only if a reader would pass: missing at 0.6 or above; light never a deal-breaker; a line about the role or a fact to confirm is never a gap"]:::det
  REV[(Newest résumé read by the recruiter and hiring-manager personas, on the person's press)]:::store -.->|each reader that decided makes its own call| ASSESS
  ASSESS --> FIT[/Job Fit tab: what the role is looking for, four filters, Review with Navi per requirement/]:::human
  RANK --> FIT
  ASSESS --> LIST[/Opportunities list by priority: Apply now, Work on evidence, Low fit; fit label/]:::human
  FIT -->|Review with Navi| CHAT[Gap conversation: see Applications 02]:::det
  CHAT -.->|a saved story is read once by Jev and applied to the job at Save; a gap reviewed to an end is no longer one to review| SEL
  FIT -->|press Write my résumé| WRITE[Résumé flow: see Architecture 04]:::det
  RANK -.->|the order the résumé follows| WRITE

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

**The two model exceptions.** Both were chosen by the product owner over rules, and both run at
assessment, once per posting. The capability test allows exactly these two in the flow's registry
([A-05](../evidence/03-claim-index.md#a-05)).
- Since 2026-10-27 one call reads the posting's long listing lines. Code admits only asks made of the
  line's own words (plus joining words such as "and", "experience", "ability").
- Since 2026-11-11 one call reads the posting alone, never the person's record, for what the job is
  about and what the company, the recruiter and the hiring manager each look for
  ([A-124](../evidence/03-claim-index.md#a-124)). The same call orders the requirements inside the
  tiers the posting gives them. Where the posting has no Required / Nice-to-have split, its order
  is marked an estimate ([A-125](../evidence/03-claim-index.md#a-125),
  [M-92](../evidence/04-metric-ledger.md#m-92)).

Both are assigned Claude Haiku by the seed. Since 2026-12-11 Live's default model is Claude Sonnet
5.5, and whether Live's assignments still hold Haiku is not re-measured
([D-27](../evidence/05-discrepancies.md#d-27)).

**Around them.** A sentence opening with "Or" stays with its requirement
([A-95](../evidence/03-claim-index.md#a-95)). A press against requirements that drifted is refused
and said ([A-128](../evidence/03-claim-index.md#a-128)). A story saved from a gap updates the job's
selection at Save with no new assessment ([A-81](../evidence/03-claim-index.md#a-81)). Job Fit and
the priority list show the result ([A-126](../evidence/03-claim-index.md#a-126)). The chat, the
résumé page and the review page count gaps by theme. The opportunities list counts requirements
([A-78](../evidence/03-claim-index.md#a-78)).

**Calibration note.** The 0.6 threshold and the "light is never a deal-breaker" rule were measured
against the app's *model* reviewer verdicts on one account's résumés (19, then 55). They are not
measured against human hiring outcomes ([M-13](../evidence/04-metric-ledger.md#m-13)–[M-15](../evidence/04-metric-ledger.md#m-15)).
Those verdicts came from gpt-5-mini. Since 2026-12-11 the readers run on Claude Sonnet 5.5, with no
new calibration ([D-51](../evidence/05-discrepancies.md#d-51)).
