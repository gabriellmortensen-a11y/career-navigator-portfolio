# Evidence 02 — Source inventory

Every source this portfolio draws on: what it is, how it was accessed, and which claims rest on it.
None of the private sources is copied into this repository.

| # | Source | Access | Supports | Visibility |
|---|---|---|---|---|
| S1 | **Application repository at Live `3bb67d8`** (2026-12-18): code, tests, governed seed documents, `docs/`, `experiments/`, migrations. Release 2026.10.1 read `79658ad` and the three commits to `00eac95`; release 2026.10.0 read `7322289` (2026-10-24) | Read-only export (`git archive`); static reading by six investigations | All current-system claims (`K-`, `P-`, `A-`); discrepancies `D-01`–`D-78`; static counts `M-138`, `M-142`, `M-144` | Private |
| S2 | **Application git history** (root `0a83529`, 2026-10-03 → `e900315`, 2026-12-21; for release 2026.10.1, Beta to `c1befd7`) | `git log` / `git show` / `git diff` / `git patch-id` / `git merge-base --is-ancestor`; reflog of the Live branches and the host's checkout history for deploy times (read in October) | Dates, triggers, decisions, commit-message measurements; `M-11`, `M-16`–`M-18`, `M-22`–`M-24`, `M-29`, `M-31`, `M-35`–`M-38`, `M-43`–`M-45`, `M-61`–`M-66`, `M-73`–`M-78`, `M-80`; repository counts `M-140`, `M-141` | Private |
| S3 | **Earlier build ("beta4")**, `38f4bbf` → `6a9ab0c` | `git log` / `git show` | Bridge from the baseline; `H-04`–`H-15` hashes | Private |
| S4 | **Baseline case-study source package** (2026-09-30) | Read; a digest was produced | All `H-` claims; `M-01`, `M-02`, `M-32`–`M-34`, `M-42` | Private (contains career records) |
| S5 | **Predecessor repository** (layer documents v2.2 / v3.0 / v3.0) | Headers and structure read | `H-01`, `H-02`, `D-24` | Private (libraries are career records) |
| S6 | **Observability side project** (QC-1 fixture) | Fixture re-summed | `M-01`, `M-02` | Private |
| S7 | **Live database, read-only aggregates** (2026-10-25 and 2026-10-31; not queried for release 2026.12.0) | A read-only transaction; aggregate SQL over the call ledger, résumé runs, reviews, status events, discovery runs and openings, model checks and kits; on 2026-10-31 also requirement divisions, living-résumé turns (counts and costs, never text), chat turns that read the account, portfolio and Growth counts; one role row read in 2026-10 to align the career-evidence import | `M-03`–`M-08`, `M-10`, `M-11`, `M-21`, `M-60`, `M-67`–`M-71`; `K-23`, `P-07`, `P-17`, `D-21`, `D-27`; all dated to the day they were read | Private; only aggregates published |
| S8 | **Live host configuration** (read for releases 2026.10.0 and 2026.10.1; not for 2026.12.0) | Feature-switch names and values only; no secrets read or printed | Which capabilities were on for Live then; later switches rest on session records (S10) | Private |
| S9 | **Live endpoint probe** (2026-10-25; not repeated) | Two unauthenticated GETs on the host's loopback | `A-56`, `D-01` | — |
| S10 | **Session records** (the project notes the implementing agents keep from our working sessions) | Read; cited by subject, never by a name that identifies the hosting | Only where labeled "session record". Claims `K-07`, `K-35`–`K-37`, `P-11`, `P-15`, `P-37`–`P-41`, `P-44`, `P-45`, `A-31`, `A-51`, `A-98`, `A-100`, `A-142`, `A-149`. Metrics `M-12`, `M-21` (Beta probe), `M-30`, `M-46`, `M-47`, `M-53`, `M-58`, `M-79`, `M-81`, `M-82`, and of the new ones `M-84`–`M-88`, `M-90`–`M-94`, `M-96`, `M-101`, `M-102`, `M-109`, `M-110`, `M-113`–`M-117`, `M-119`, `M-121`, `M-122`, `M-124`, `M-126`–`M-133`, `M-135`–`M-137`, `M-139`, `M-143` (suite runs). Decisions whose words no commit carries, and the working rules `DEC-144`–`DEC-147` | Private |
| S11 | **Owner accounts** (GAB-001…005 in S4) | Read | Role framing, the origin of the product, Bounded Fit's adoption, `H-07`, `H-16`, `H-18` | Private; quoted with attribution |
| S12 | **Model-assignment evidence** (`app/documents/seeds/model_assignments_v1.md` in S1) | Read | `M-19`, `M-20`; routing rationale | Private (excerpted in [assets](../assets/examples/model-assignment-excerpt.md)) |
| S13 | **Public landing page** (the product's public site) | Read | Brand framing only | Public |
| S14 | **Beta code** at `c1befd7` (2026-10-31), read for release 2026.10.1. Since 2026-12-14 Beta runs Live's commits, so release 2026.12.0 read no Beta code apart | Read only to tell Beta-only work apart | `A-97`, `A-98`, `A-100` (Experimental) | Private |
| S15 | **Commits since `00eac95`**: 208 non-merge commits to `e900315` (2026-10-31 → 2026-12-21), all in Live's history | `git log 00eac95..e900315`, `git show`; read for their dates, triggers, my words where a commit records them, and the measurements in their messages | Decisions `DEC-76`–`DEC-143`; commit-message measurements among `M-83`–`M-135`; the dates of the new claims and discrepancies | Private |
| S16 | **Code export at Live `e900315`** (2026-12-21): the twelve files changed by `94bd7bd`, `0277f13` and `e900315` (Discover's boards, queue, runs and sources, the pasted-posting reader, two Discover templates and their tests) | Read in full; Discover's claims were read at this commit | The claims and discrepancies resting on those files, among them `A-30`–`A-45`, `A-145`, `A-147`; `M-125`; `D-77` | Private |

## What was deliberately not used

- **Personal career text** of any kind: résumés, evidence pieces, chat transcripts, interview
  material.
- **Employers and job targets** from my applications, and any posting text.
- **Data from any account other than mine.** No aggregate of other users is published.
- **Exact spend limits and rate limits.** The baseline's risk audit says to omit them.
- **The earlier build's Live-user numbers**, pending a consent decision (NG-08).
- **Session URLs, host addresses, file-system paths and environment files.**
- **Live telemetry for release 2026.12.0.** No Live data was queried ([DEC-78](../product/07-decision-log.md#dec-78));
  the earlier aggregates stay dated to the day they were read.
- **Beta-only branches and the phone-app branch, as evidence of what the product does.** Work that is
  only on a branch is named as such ([A-60](03-claim-index.md#a-60), [A-158](03-claim-index.md#a-158))
  and never described as current.
