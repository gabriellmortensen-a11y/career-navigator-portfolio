# Example — one requirement, end to end (synthetic)

**What this is:** a hand-built illustration of how data moves through the system, using an invented
person (a logistics program manager) and an invented posting. **It is not system output.**
The *shapes* (field names, states, thresholds, the order of steps) are taken from the code at Live
`e900315` (2026-12-21). The *content* is fictional, so nothing here is anyone's career record.

## 1. Evidence enters (Knowledge 02)

The person writes on Add Evidence:

> At Northwind Freight I ran the carrier onboarding program. I cut onboarding from 21 days to 9 by
> moving document checks into a shared portal, and I trained 14 regional coordinators on it.

**Sentences are offered by rule; the person ticks the spans** and gives the entry a name, which becomes
its locator. The Change Document's contract checks, in code, that every span is a verbatim
substring:

```json
{
  "operation": "ADD",
  "supplied": {
    "role_id": "17",
    "locator": "carrier-onboarding",
    "text": "At Northwind Freight I ran the carrier onboarding program. I cut onboarding from 21 days to 9 by moving document checks into a shared portal, and I trained 14 regional coordinators on it.",
    "spans": [
      "I ran the carrier onboarding program",
      "I cut onboarding from 21 days to 9 by moving document checks into a shared portal",
      "I trained 14 regional coordinators on it"
    ]
  },
  "admission": {
    "ready": true,
    "missing_required": [],
    "problems": [],
    "missing_optional": [{"field": "occurred", "label": "…"}],
    "unknown_fields": []
  }
}
```

The person presses Apply. The source, three claims and one story are written, all carrying `role_id = 17`.
A claim citing another role's source would be refused by PostgreSQL.

**The same words told to Navi instead** would reach the same Change Document through the chat's
Save, on a card that shows the role (Navi's guess preselected, the person confirms it), the project and
when it ran. This text names its program, so Navi would not ask which project it was part of
([K-35](../../evidence/03-claim-index.md#k-35)). Had the person already saved a piece about the same
program, Navi would have written the new detail onto that piece instead of offering a second one
([K-38](../../evidence/03-claim-index.md#k-38)). Told to an assistant the person connected, the same words
would wait in a queue until the person approved them on their own approval page
([K-36](../../evidence/03-claim-index.md#k-36)).

## 2. A posting is read (Applications 01)

The invented posting has the line: *"Experience improving partner onboarding processes, ideally with
self-service tooling."*

| Step | Kind | Result |
|---|---|---|
| Line label | Code | `ask` |
| "Is this a requirement?" | Jev | 0.93 (kept; < 0.5 would be set aside) |
| Employer-only names | Code | none to reword |
| Fact or requirement | Code | requirement (not degree, eligibility, location or bare years) |

## 3. Evidence is matched (Architecture 03)

| Step | Kind | Result |
|---|---|---|
| Nominators (best sentence, whole story, named terms) | Embeddings + code | The person's onboarding story nominated by best sentence and whole story |
| "Is the story related?" | Jev | 0.88 (≥ 0.3) |
| "Does this sentence establish the requirement?" | Jev | "I cut onboarding from 21 days to 9 by moving document checks into a shared portal" → 0.71 |
| Verdict | Code | **direct** (≥ 0.5) → requirement **strong** |
| "Would a recruiter pass without it?" | Jev | 0.42 (not a deal-breaker even if it were missing) |

## 4. The résumé is written (Applications 03)

Selection chose the person's story as direct evidence for this requirement, so it is written without
asking the selector. The selector (a model playing a recruiter) sees `R1…Rn` and only the role's
other stories, and picks by number among them, for example `{"numbers": [2, 5]}`. Code copies the
chosen stories' own words into the writer's prompt, numbered afresh; the person's onboarding story is number 1. The writer
never sees R1…Rn. It answers in a fixed shape: what the person did, at most two results, then the line.

```json
{"bullets": [
  {"story": 1,
   "did": "ran the carrier onboarding program",
   "results": ["cut onboarding from 21 days to 9", "trained 14 regional coordinators"],
   "text": "Cut carrier onboarding from 21 to 9 days by moving document checks into a shared portal; trained 14 regional coordinators."}
]}
```

`story` must be one of the numbers sent. The bullet is stored with the event id of the person's story, under
role 17, in state `UNGROUNDED`.

## 5. What would be caught, and what would not

| If… | What happens on Live |
|---|---|
| the writer cited role 22's evidence under role 17 | **Refused by the database** (composite foreign key) |
| the writer answered `{"story": 9, …}` when only 1 to 3 were sent | **Dropped** (schema enum) |
| the writer wrote "Led a company-wide onboarding transformation" | **Not caught at build time.** The agency check runs only inside Fix. A reader may report it if the person presses for the recruiter and hiring-manager assessment; the readers never see the record |
| the writer wrote "Cut onboarding by 60%" (a figure the person never stated) | **Not caught at build time** on this flow. The editor's gate would refuse it only if the *editor* introduced it |
| the grouping step merged this bullet with a similar one into a line that no longer says what this bullet says about onboarding | **Not kept.** A merged line must still state the direct-evidence bullet (Jev, 0.5 or more) and hold no figure its stories lack (code); here Jev reads it as no longer stating the bullet, so both bullets stay ([K-43](../../evidence/03-claim-index.md#k-43)) |
| the person reworded the bullet to describe the training only, and another of their stories is about that training | **The bullet follows that story** (Jev reads the new words) ([K-45](../../evidence/03-claim-index.md#k-45)) |

This is why the design is described as controlled inputs plus attribution, and **not** as
hallucination-proof ([Case study 02](../../case-studies/02-preventing-unsupported-claims.md#results-and-limitations)).
