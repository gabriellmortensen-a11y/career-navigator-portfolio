# Architecture 06 — Measurement and feedback

*Live `e900315` (2026-12-21) · narrative: [Product 05](../product/05-quality-and-measurement.md), [Product 06](../product/06-operations-and-privacy.md)*

```mermaid
flowchart TD
  subgraph Work["Every call"]
    CALL[Any model, Jev, embedding, search or scrape call]:::det
    GOV[Governed boundary: policy version or declared exemption; priced models only; no fallback]:::det
    LEDGER[(model_execution: stage, policy version, model, tokens incl. cached and reasoning, cost incl. billed answers that could not be used, seconds, outcome, context hash; never the prompt)]:::store
    RUNS[(Run records: phases with calls, cost, seconds)]:::store
    USE[(Bullet use: each written bullet and what became of it)]:::store
  end
  CALL --> GOV --> LEDGER
  CALL --> RUNS
  RUNS --> USE

  subgraph Read["Readers"]
    SPEND[Spend and failures by day, stage, model, account]:::det
    FLOWS[How the system flows: 72 capabilities, 10 flows, 30-day cost]:::det
    AVR[Assessment vs review: predicted reader calls against reviewer verdicts]:::det
    BUL[Bullets written and wasted, per résumé and added up]:::det
    ALERT[Alerts every 15 minutes: failed work, work running over 30 minutes, failed calls, daily spend, host health]:::det
  end
  LEDGER --> SPEND
  LEDGER --> FLOWS
  RUNS --> AVR
  USE --> BUL
  LEDGER --> ALERT
  ALERT --> MAIL[/Owner emailed when the set of problems changes/]:::human

  subgraph Loops["Feedback loops"]
    MC[Model check: replay real prompts through candidates under a cap; deterministic scores; noise floor]:::det
    CAND[[Candidate models]]:::ext
    REC[Recommend the cheapest within 0.10; never switch]:::det
    PRESS[/Person presses Use this/]:::human
    ASSIGN[(New version of the model assignments document)]:::store
    HOST[/Host setting for the default model: no version, no model check/]:::human
    CAL[/Thresholds updated by hand in code from Assessment vs review/]:::human
    OUT[(Status history: applied, interviewing, rejected)]:::store
  end
  LEDGER --> MC
  MC --> CAND --> REC --> PRESS --> ASSIGN --> GOV
  HOST -. 2026-12-11 switch went this way .-> GOV
  AVR --> CAL
  OUT -. not yet connected to calibration .-> CAL

  subgraph Release["Release loop"]
    SUITE[Full suite: ship.sh before Beta; the agents' rule before Live]:::det
    BETA[Deploy to Beta]:::det
    LOOK[/Owner uses it on Beta/]:::human
    LIVE["The same commit deployed to Live on the owner's word: backup, drain, document snapshot, probe, automatic rollback"]:::det
  end
  SUITE --> BETA --> LOOK --> LIVE
  LOOK -. finds defects in use .-> SUITE

  classDef det fill:#eef2f7,stroke:#475569,color:#111827
  classDef jev fill:#ede9fe,stroke:#6d28d9,color:#111827
  classDef model fill:#dbeafe,stroke:#1d4ed8,color:#111827
  classDef human fill:#dcfce7,stroke:#15803d,color:#111827
  classDef store fill:#fef9c3,stroke:#a16207,color:#111827
  classDef ext fill:#ffedd5,stroke:#c2410c,color:#111827
```

The capability and flow counts are [M-138](../evidence/04-metric-ledger.md#m-138); the bullet counts are
[P-13](../evidence/03-claim-index.md#p-13) and, for their first reading, [M-101](../evidence/04-metric-ledger.md#m-101).

**Gaps the diagram makes visible:**
- Status history does not feed calibration.
- Per-call seconds are missing for the writer, selector, readers and résumé summary calls, and an
  interview-coach turn stores no time on the turn ([P-17](../evidence/03-claim-index.md#p-17),
  [D-21](../evidence/05-discrepancies.md#d-21)).
- Model check has not been run on Live ([P-07](../evidence/03-claim-index.md#p-07)), and the largest
  routing change since, the default model on 2026-12-11, was a host setting that wrote no version
  of the assignments document ([D-52](../evidence/05-discrepancies.md#d-52)).
- The assessment's thresholds were calibrated against readers that ran on gpt-5-mini; the readers
  run on Claude Sonnet 5.5 since 2026-12-11, and no re-calibration is recorded
  ([D-51](../evidence/05-discrepancies.md#d-51)).
- A model named only in the seed file never reaches an existing database's assignments document,
  so the routing loop starts from what Admin › Models holds ([D-27](../evidence/05-discrepancies.md#d-27)).
- GitHub reads for the portfolio go around the governed boundary and write no ledger row
  ([P-36](../evidence/03-claim-index.md#p-36), [D-28](../evidence/05-discrepancies.md#d-28)). ATS reads also go around it but are
  recorded, and so are the Apify searches and Tavily; the Apify rows hold an estimate, not the bill
  ([D-56](../evidence/05-discrepancies.md#d-56)).
- No alert reads work waiting in the queue ([D-55](../evidence/05-discrepancies.md#d-55)).
- Since 2026-12-14 the release loop deploys the same commit to Beta and then to Live
  ([P-39](../evidence/03-claim-index.md#p-39)). From 2026-10-28 to 2026-12-14 it ended on Live's own
  branch, rebuilt from Beta's commits by cherry-pick ([P-37](../evidence/03-claim-index.md#p-37), superseded).
