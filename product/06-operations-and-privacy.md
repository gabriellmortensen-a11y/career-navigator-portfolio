# Product 06 — Operations and privacy

*Product 5.0 · describes Live `e900315` (2026-12-21)*

## Release process

```text
change on a work branch ─► full local suite (ship.sh) ─► Beta deploy ─► product owner uses it on Beta
                                                                              │
                         Live deploy of the same commit (deploy.sh --confirm) ◄─ full suite on that commit,
                         on the product owner's word                              the agents' rule
```

| Rule | Since | Why |
|---|---|---|
| Every change goes to Beta first; Live only after I've looked at it on Beta | 2026-10-14 | That day, several direct-to-Live changes broke things I found while using Live ([DEC-22](07-decision-log.md#dec-22)) |
| Full suite on the exact Live code before any Live deploy, run once, not again after every small fix | 2026-10-19; 2026-11-11 | I had asked for "no suite" pushes for speed, then reversed it; later: "dont run full suites over and over again." ([DEC-90](07-decision-log.md#dec-90)) |
| Never stop running jobs to deploy | 2026-10-30 | "I have some jobs running. Dont stop them to deploy. Make sure its all clear first" ([DEC-147](07-decision-log.md#dec-147)) |
| Beta and Live run the same code and schema; only the labs differ (replaced on 2026-10-28) | 2026-10-21 → 10-27 | I wanted parity between the two, so that one test run is enough |
| Live is its own line: rebuilt from Beta's approved commits by cherry-pick, with its own copies of migrations, and without the evidence timeline, career themes and major outcomes (replaced on 2026-12-14) | 2026-10-28 → 12-14 | "Leave the evidence timeline, career themes, and major outcomes off of live." (my words, `88123b4`; [P-37](../evidence/03-claim-index.md#p-37), superseded; [DEC-50](07-decision-log.md#dec-50)) |
| Beta and Live run the same commits from one branch line, Beta first; the Beta-only labs are on neither | 2026-12-14 | "I dont use beta labs at all" ([P-39](../evidence/03-claim-index.md#p-39), [DEC-121](07-decision-log.md#dec-121)) |

`ship.sh` encodes the first half: a clean tree, the full suite (it refuses on failure), push, then a
Beta deploy. It stops there: "the step between Beta and Live is a person opening the product"
([P-11](../evidence/03-claim-index.md#p-11)). Live has run from branches of approved commits since 2026-10-14: `live-approved`
until 2026-10-25, a branch per release from 2026-10-28, and since 2026-12-14 the commit Beta ran.

**What enforces what.** `deploy.sh` runs no tests, so the full suite before a Live deploy is the
agents' rule, not code. In practice every recorded full run since about 2026-12-08 has carried known
local failures, three at first and five later, which also fail on unchanged Live code against the
local test database; their cause is not recorded ([D-57](../evidence/05-discrepancies.md#d-57)). The last recorded count was 4,704
passed and 5 failed, on `af84408` (2026-12-18), the parent of `3bb67d8`, Live before `e900315`; the run before
the `e900315` deploy is recorded only as "the five known failures" ([M-143](../evidence/04-metric-ledger.md#m-143)). Two kinds of
exception are on record: a last small change rerun with its own tests on top of a suite run on its
parent, and the 2026-12-11 model switch, which went to Live with targeted tests only, by my choice
([DEC-112](07-decision-log.md#dec-112), [D-52](../evidence/05-discrepancies.md#d-52)). That a deploy followed my look at Beta is my word; git records the
commits, not the approvals ([P-11](../evidence/03-claim-index.md#p-11)).

## Deploy

`deploy.sh` runs these steps ([P-10](../evidence/03-claim-index.md#p-10)):
1. Checks out a **named commit** on the server. It never syncs a laptop folder, which "is how an
   unrelated half-finished change once reached a production server".
2. Backs up the database before every deploy.
3. Runs migrations before the restart. Migrations are additive.
4. **Drains** running background work for up to 5 minutes. Unfinished work resumes in the next
   runner.
5. Optionally publishes the governed policy documents with the service stopped, after a snapshot
   of the versions in force. All documents publish, or none do.
6. Restarts web and runner, probes the site, and **rolls back automatically** on failure: documents
   first, then code.

Limits: the database is not restored automatically (the restore command is printed). The shell
script itself is untested; only the document publish and restore is.

**Running jobs.** Because I asked never to stop running jobs for a deploy ([DEC-147](07-decision-log.md#dec-147)), the
agent checks the runner's list of work in flight before a Live deploy, and waits. A job preparation's
"running" state cannot be used for that check: it also covers runs waiting for the person's next
step, and some old rows still read "running" ([D-61](../evidence/05-discrepancies.md#d-61)).

**Backups.** Every deploy dumps the database before it changes anything, and nightly dumps are kept
by a retention rule I set on 2026-12-12: the newest of each of the last 14 days, the first of this
month and of the three months before, the newest, and the deploy's restore point. The retention rule
is a host script outside the repository ([P-45](../evidence/03-claim-index.md#p-45), [DEC-116](07-decision-log.md#dec-116)). It came from a nearly full
backup disk: the first clean-up removed 636 old backups and took disk use from 88% to 30%, and every
kept dump was checked readable ([M-137](../evidence/04-metric-ledger.md#m-137)).

## Background work

- **Accepting work.** Accepted work is a database row committed before the request answers. It used
  to be an in-memory task: on 2026-10-08 a deploy restarted Live 3 seconds after a posting was
  added, and its indexing vanished while the row kept saying "running".
- **Running work.** Rows are claimed with `SKIP LOCKED`, heartbeat every 20 s, and are recovered
  after interruption ([P-09](../evidence/03-claim-index.md#p-09)). Work resumed after a deploy is timed from its own start, so
  it is not failed as overdue.
- **A separate runner process.** Since 2026-10-19 a separate, lower-priority process runs the work.
  Before that, a résumé preparation running in the web process made pages take 4–6 s instead of
  about 1 s on a 2-core host ([M-29](../evidence/04-metric-ledger.md#m-29)).
- **One queue for model work.** Work that calls a model runs two at a time for everybody together,
  never more than two for one person. A free slot goes to the person with the least running, then
  to the one served longest ago, then to the oldest work. Work that calls no model never waits. The
  page header says so ([P-43](../evidence/03-claim-index.md#p-43)). I set the limit on 2026-12-10 from a measurement on Live: the
  runner is one Python process on a two-core host, and more at once was not faster
  ([M-135](../evidence/04-metric-ledger.md#m-135), [DEC-107](07-decision-log.md#dec-107)). Before that each person had two slots and there was no overall
  limit. Turn-taking is tested, including with two accounts against the database, but has not yet
  run with two real people.
- **The unlimited account, switched off.** I had asked to run my own work without the limit. The
  path exists in code (an account named in a host setting takes no slot), was tried on Live for six
  minutes on 2026-12-09, and is switched off on both servers ([P-44](../evidence/03-claim-index.md#p-44)).
- **A slot is given back when a claim fails.** Until 2026-12-08 each failed claim kept a slot. After
  database restarts the runner held every slot and claimed nothing for about 12 hours on Live and
  Beta, while it reported itself running ([M-136](../evidence/04-metric-ledger.md#m-136)). The cause is fixed in the runner
  ([P-43](../evidence/03-claim-index.md#p-43)); no alert reads waiting work yet ([D-55](../evidence/05-discrepancies.md#d-55)).
- **A refused press is a run of its own.** When the requirements a job was frozen with no longer
  match, the refused press is recorded as a failed run, and the loading bar and the Job Fit tab say
  why and that pressing again won't help ([A-128](../evidence/03-claim-index.md#a-128)).
- **Kinds of work.** 39 kinds use the same mechanism ([M-138](../evidence/04-metric-ledger.md#m-138)). New since Product 4.1:
  reading a posting for the assessment, the readers on the person's press, the résumé subheadings,
  indexing pieces approved from a connected assistant, the discovery shortlist, Job Fit Performance's
  fit and the interview reminders.

## Monitoring

- **Spend and failures:** by day, stage, model and account, plus the latest failures.
- **Bullets written and wasted:** per résumé and added up, counts and ids only ([P-13](../evidence/03-claim-index.md#p-13)).
- **Alerts every 15 minutes:** failed or abandoned work, work running over 30 minutes, repeated
  failed calls, daily spend over a threshold, and host health. The owner is emailed when the set of
  problems changes ([P-20](../evidence/03-claim-index.md#p-20)). No rule reads work waiting in the queue ([D-55](../evidence/05-discrepancies.md#d-55)), and
  refused Jev readings show only as failed calls ([D-54](../evidence/05-discrepancies.md#d-54)).
- **Request logs:** one line per request carrying a request id and account id, with a warning at
  ≥ 2 s; a 500 page shows its request reference.
- **`/healthz`:** answers 503 when the database can't be read.

## Tenancy and privacy

**Separation is enforced by the database, not by queries** ([P-12](../evidence/03-claim-index.md#p-12)):
- Forced row-level security on every owned table.
- Each row's account defaults from the session setting, so an insert with no account fails.
- The runtime role is neither owner nor superuser. Unset means no rows.
- Background jobs re-declare the account they work for.

| Data | Handling |
|---|---|
| Prompts | Not stored. Only a hash and sizes per call; a past prompt can be rebuilt by re-running the stage's code with sending disabled |
| Model outputs | Stored per call, protected by row-level security |
| Search providers | Rows keep the query and a result count, never pages or keys. The job-board site search sends only job titles and places ([P-14](../evidence/03-claim-index.md#p-14)) |
| Job-discovery queries | Built from roles, kinds of work and places; health, disability and accommodation terms are dropped, and the person is told |
| Hosted job index | Never sent résumé or evidence text; results never shared across accounts |
| Living résumé links | Made on the Sharing screen, where no role is ticked for a new link ([A-153](../evidence/03-claim-index.md#a-153)). Token stored as a digest; scope computed on the server before retrieval; per-link spend cap; draft until activated; open for a chosen time or until turned off; revocable. The scope also covers the profile's education and certifications, never a credential's number or a note, and the portfolio artifacts the owner made public ([A-55](../evidence/03-claim-index.md#a-55), [A-118](../evidence/03-claim-index.md#a-118)). The owner sees what each visitor asked and how each answer was derived ([A-117](../evidence/03-claim-index.md#a-117)) |
| GitHub portfolio | Public repositories only, read through GitHub's public API with no token stored. Nothing is read until the owner approves a repository; each artifact stays private until they make it public ("Make all public" does it for one repository at once, each noted in its history). Files that could hold secrets are never fetched, and a section that looks like one is never kept ([A-120](../evidence/03-claim-index.md#a-120), [P-34](../evidence/03-claim-index.md#p-34)). Repository text reaches a model only as a labeled, untrusted block ([P-35](../evidence/03-claim-index.md#p-35)). Links to evidence are suggested by Jev and decided by the owner ([K-34](../evidence/03-claim-index.md#k-34)). Disconnecting stops all serving at once |
| Career Chat reads | Read-only operations under the same row-level security as every page; a test checks nothing is written. Never read, by having no operation that reads them: secrets, security records, raw provider payloads, prompts, other accounts, admin data, a model's or Jev's working, saved answers about work authorization, sponsorship, age, pay, logistics and self-identification, and connections' contact details ([A-102](../evidence/03-claim-index.md#a-102), [P-33](../evidence/03-claim-index.md#p-33)). The document listing coverage describes Beta-only pages ([D-29](../evidence/05-discrepancies.md#d-29)) |
| ChatGPT connector | The person chooses on the consent page: read and submit, read only, or don't allow. Eight read tools run under row-level security; a ninth only queues evidence statements, and nothing queued is evidence until the person approves it on their own page ([A-56](../evidence/03-claim-index.md#a-56), [K-36](../evidence/03-claim-index.md#k-36)). Audit keeps tool, account, client, outcome, time and size, never arguments or answers. Some code comments still call it Beta-only ([D-01](../evidence/05-discrepancies.md#d-01)) |
| Database backups | One before every deploy and nightly dumps, kept by the retention rule above ([P-45](../evidence/03-claim-index.md#p-45)) |
| API keys | Read from the environment or key files outside the repository; setter scripts read them with hidden input; never logged |
| Your data | Settings › Your data: export, delete by category, close account |

**Open findings.** This review found two security and privacy findings that are not yet fixed. Their
details are withheld from this public version until they are fixed
([D-02](../evidence/05-discrepancies.md#d-02), [D-17](../evidence/05-discrepancies.md#d-17)).

## Incidents and what changed

| Date | Incident | Change at the source |
|---|---|---|
| 2026-09-28 (earlier build) | A deploy override skipped the release proof and shipped untested code | Removed after 26 hours: "never push to Live without the tests being complete, without my approval" ([H-11](../evidence/03-claim-index.md#h-11)) |
| 2026-10-05 | While tenancy was being built, an agent's cleanup script, connected as the schema owner (which bypasses row-level security), deleted 17,183 rows across 50 tables | Forced RLS, a non-owner runtime role, account-stamped defaults, explicit-account imports. Lost measurement artifacts documented, not re-created ([H-17](../evidence/03-claim-index.md#h-17)) |
| 2026-10-08 | Accepted work vanished on restart | Durable operations |
| 2026-10-14 | Several direct-to-Live changes broke things in use | Beta first; Live from approved commits |
| 2026-10-14 | Jev calls recorded at $0, some calls unrecorded, failures erased by rollbacks | Every transport records itself; Jev priced; failures written on their own transaction ([P-18](../evidence/03-claim-index.md#p-18)) |
| 2026-10-19 | Pages slow while background work ran | Separate runner process |
| 2026-12-02 → 12-08 | Each failed claim kept a runner slot; after database restarts the runner claimed nothing for about 12 hours on Live and Beta while reporting itself running ([M-136](../evidence/04-metric-ledger.md#m-136)) | The slot is given back when a claim fails (`ec27aee`, [P-43](../evidence/03-claim-index.md#p-43)). Detection is still open: no alert reads waiting work ([D-55](../evidence/05-discrepancies.md#d-55)) |
| 2026-12-09 | Sixteen jobs at once on Live made the runner slower, not faster ([M-135](../evidence/04-metric-ledger.md#m-135)) | Rolled back after 6 minutes; then two model jobs at a time for everybody ([DEC-107](07-decision-log.md#dec-107)) |
| 2026-12-11 | OpenAI retired the default model; résumé runs on Live failed for 28 minutes ([M-133](../evidence/04-metric-ledger.md#m-133)) | Claude Sonnet 5.5 as the default, and Claude sent schemas it accepts ([P-40](../evidence/03-claim-index.md#p-40), [P-42](../evidence/03-claim-index.md#p-42)). No failover yet ([D-53](../evidence/05-discrepancies.md#d-53)) |
| 2026-12-12 | Jev's prepaid credits ran out; every Jev reading was refused for about 11 hours, and runs carried on ([M-139](../evidence/04-metric-ledger.md#m-139)) | Credits added. Runs are still not marked when their readings were refused ([D-54](../evidence/05-discrepancies.md#d-54)) |
| 2026-12-12 | The backup disk was nearly full ([M-137](../evidence/04-metric-ledger.md#m-137)) | A retention rule ([P-45](../evidence/03-claim-index.md#p-45)) |
| 2026-12-13 | A paid answer the app could not use was recorded at $0, found on Claude's editor answers | It is recorded with what it cost (`7f66c13`, [P-03](../evidence/03-claim-index.md#p-03)) |
| 2026-12-18 | A press the job preparation refused ended as if it had worked | The refused press is a failed run of its own, said on the page (`3157961`, [A-128](../evidence/03-claim-index.md#a-128)) |
