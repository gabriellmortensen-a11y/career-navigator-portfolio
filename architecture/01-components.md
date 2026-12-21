# Architecture 01 — Components and boundaries

*Live `e900315` (2026-12-21) · narrative: [Product 03](../product/03-system-architecture.md)*

```mermaid
flowchart LR
  subgraph Clients
    B[/Person in a browser/]:::human
    RAIL["Navi rail on every page: the chat in a frame, opened from the CN tab"]:::det
    EXT[Chrome extension: fills, never submits]:::det
    GPT[["ChatGPT via MCP: reads; queues evidence the person approves"]]:::ext
    VIS[/Visitor on a living résumé link/]:::human
  end

  subgraph Host["One small Linux host: Beta and Live, one branch line since 2026-12-14"]
    subgraph Web["Web process (accepts work, never runs it)"]
      PAGES[Server-rendered pages and APIs]:::det
      AUTH[Accounts, sessions, extension pairing, OAuth for MCP]:::det
    end
    subgraph Runner["Runner process (lower priority)"]
      OPS["Durable background operations: claim, heartbeat, retry, drain; model work two at a time for everybody, with turns"]:::det
    end
    subgraph Domain["Domain modules"]
      REC[Career record: single writer, Change Documents]:::det
      JOB["Job intake and assessment (Job Fit)"]:::det
      GAP[Gap conversations and Growth plans]:::det
      READS["Career Chat read layer: 14 read-only operations, Jev-routed"]:::det
      RES[Résumé flow]:::det
      DIS["Discovery (board reads, site search, shortlist) and apply kits"]:::det
      JRN["Research, interview coach and reminders, application chat, statuses, Upcoming"]:::det
      SHR["Living résumé, GitHub portfolio, MCP tools and assistant submissions"]:::det
    end
    subgraph Gov["Governed boundary: every model, Jev, embedding, search and scrape call"]
      EXE[Execution: policy version required, no fallback, priced models only]:::det
      ASSIGN[Model assignments document]:::store
      DOCS[Governed policy documents, versioned]:::store
    end
    DB[(PostgreSQL per environment: forced row-level security)]:::store
  end

  subgraph Outside["External services"]
    ANT[["Anthropic: Claude Sonnet 5.5 (default), Claude Haiku 5.5 (assigned)"]]:::ext
    OAI[[OpenAI: embeddings]]:::ext
    JEV[[Jev: typed probability questions]]:::ext
    TAV[[Tavily search]]:::ext
    APF[["Apify: career-site index, job-board site search"]]:::ext
    ATS[[ATS public APIs and robots-permitted employer pages]]:::ext
    GH[[GitHub public API, no credentials]]:::ext
  end

  B --> PAGES
  B --> RAIL
  RAIL --> PAGES
  EXT --> AUTH
  GPT --> AUTH
  VIS --> PAGES
  PAGES -->|enqueue| OPS
  PAGES --> Domain
  OPS --> Domain
  Domain --> EXE
  EXE --> ASSIGN
  EXE --> DOCS
  EXE --> OAI
  EXE --> ANT
  EXE --> JEV
  EXE --> TAV
  EXE --> APF
  DIS -->|"each read recorded as job_board_fetch"| ATS
  SHR -->|"plain HTTP, not recorded"| GH
  READS -->|read only| DB
  Domain --> DB
  EXE -->|one row per call| DB

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

Since 2026-12-14 Beta and Live run the same commits from one branch line, Beta first; only settings
and data differ ([P-39](../evidence/03-claim-index.md#p-39)). From 2026-10-28 to 2026-12-14 Live ran
its own cherry-picked line ([P-37](../evidence/03-claim-index.md#p-37), superseded). Every task
without an assigned model runs on Claude Sonnet 5.5, a host setting since 2026-12-11; OpenAI now
provides only embeddings ([P-40](../evidence/03-claim-index.md#p-40)). The runner runs model work two
at a time for everybody ([P-43](../evidence/03-claim-index.md#p-43)). The rail runs in the browser
around every page and adds no call ([A-106](../evidence/03-claim-index.md#a-106)).

## Boundaries the diagram encodes

| Boundary | Enforced by | Claim |
|---|---|---|
| Accounts never see each other | Forced row-level security; the runtime role owns nothing | [P-12](../evidence/03-claim-index.md#p-12) |
| Every model, Jev, embedding, search and scrape call goes through one boundary | Stage must be governed or declared; no fallback; priced models only; tests forbid provider calls elsewhere. GitHub's public API is read outside it, unrecorded | [P-01](../evidence/03-claim-index.md#p-01), [P-36](../evidence/03-claim-index.md#p-36), [D-28](../evidence/05-discrepancies.md#d-28) |
| The web process never runs slow work | Work is a committed row; the runner claims it | [P-09](../evidence/03-claim-index.md#p-09) |
| Model work shares two slots for everybody | The runner's pick: at most two model jobs at once overall and per person, with turns; work that calls no model never waits | [P-43](../evidence/03-claim-index.md#p-43) |
| Only one module writes career evidence | Change Documents; text-scan test | [K-10](../evidence/03-claim-index.md#k-10), [K-11](../evidence/03-claim-index.md#k-11) |
| Career Chat only reads, and never reads what is excluded | Read operations only, tested by a statement listener; row-level security; no operation reads the written exclusions | [A-102](../evidence/03-claim-index.md#a-102), [P-33](../evidence/03-claim-index.md#p-33) |
| Living-résumé links can only read | The living-résumé engine imports no write path | [A-55](../evidence/03-claim-index.md#a-55) |
| ChatGPT reads, and can only queue evidence the person approves | Eight read tools; a ninth only queues statements and needs a scope only the person's consent answer grants; nothing queued is evidence until the person approves it | [A-56](../evidence/03-claim-index.md#a-56), [K-36](../evidence/03-claim-index.md#k-36) |
| Portfolio artifacts are never evidence, and only those the owner made public are served | Their own tables; a link to evidence only by the owner's approval; served only from repositories approved for the living résumé | [K-34](../evidence/03-claim-index.md#k-34), [A-121](../evidence/03-claim-index.md#a-121) |
| GitHub is read without credentials | Public API only; no token exists to store | [A-120](../evidence/03-claim-index.md#a-120) |
| The extension cannot submit | No submit code path; test `the extension never submits` | [A-39](../evidence/03-claim-index.md#a-39) |
