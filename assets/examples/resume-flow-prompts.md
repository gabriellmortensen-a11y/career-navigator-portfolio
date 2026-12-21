# Example — the résumé flow's governed prompts (verbatim)

**What this is:** the governed policy documents behind the recruiter-selects résumé flow, exactly as
seeded in the code at Live `e900315` (2026-12-21). They hold no personal data; `${...}` slots are
filled by code. They are reproduced because they show the design directly:
- the **selector** sees the requirements and answers with **numbers only**;
- the **writer** sees only the stories and its own draft, and must tag each bullet with its story;
- the **merge writer** in the subheadings step sees only stories and their bullets, with direct
  evidence marked.

Context: [Applications 03](../../applications/03-resume-planning-writing-review.md) ·
[Case study 02](../../case-studies/02-preventing-unsupported-claims.md).

*Updated for 2026.12.0: the previous copy was the seed at Live `7322289` (2026-10-24). Since then
the writer's rule grew, a bullet is drafted as its finished line (`did`, `results`, `text`), the
shortening step runs only past two printed lines, and the merge prompt was added.*

## Selector — `resume_recruiter_select` (seed v1)

```text
You are an experienced technical recruiter at the hiring company, screening résumés for this role at about 30 seconds each. Answer in JSON.

<!-- part: select_stories -->
${requirements}THE CANDIDATE'S EVIDENCE:

${evidence}

Which of these evidence items would you want used to write ${what}? Answer only with their numbers.
Return {"numbers": []}
<!-- end -->

<!-- part: select_draft -->
${requirements}A DRAFT OF ${what_upper}, NUMBERED:

${draft}

Which of these would you keep, in the order they should appear? Answer only with their numbers.
Return {"numbers": []}
<!-- end -->

<!-- part: what.summary -->
the summary at the top of the résumé
<!-- end -->

<!-- part: what.role -->
the summary for this role (${label})
<!-- end -->

<!-- part: what.bullet -->
the bullets for this role (${label})
<!-- end -->
```

`${requirements}` holds the job title and the requirements, most important first, in the posting's
own groups: Required, Nice to have, and Also in the posting. `${evidence}` holds whole stories,
numbered. Since 2026-11-05 it holds only the stories selection did not already choose: every chosen
and related story is written without asking ([A-11](../../evidence/03-claim-index.md#a-11),
[K-44](../../evidence/03-claim-index.md#k-44)). The reply is parsed into integers, so nothing the
selector writes reaches the writer.

`select_draft` still asks which drafts to keep. Code reads the answer as an order only: a draft the
selector leaves out follows in the order it was written, and none is cut here; only the printed-page
fit cuts. `what.summary` and `what.role` belong to the earlier summary path, which no Live path
calls ([A-101](../../evidence/03-claim-index.md#a-101)).

## Writer — `resume_flow_writer` (seed v1)

```text
You write résumés. Answer in JSON.

<!-- part: rule -->
Use only the facts, figures and names in the text above. Do not invent or add anything. Keep the kind of work and whose it was as the text says it -- positioned, led, owned, built, or worked with others who built it -- and each result as the text states it: achieved, intended, forecast or found in a test; never turn a result into an aim or an aim into a result. Keep what each detail belongs to, what it does and what it caused, and each figure with what it measured and how (such as across how many tests); give a listed item no action the text does not give it. Keep figures and names as the text writes them, and write a change in words ("fell from 11 to 4", "by 30%"), never with arrows, minus signs or other symbols. Fix spelling, grammar and capitalization, and write in American English even where the text above uses British spelling. Every sentence must read as grammatical English: to shorten, leave out whole details, never the small words (by, of, from, to, the) a sentence needs. Do not write in the first person.
<!-- end -->

<!-- part: task.summary -->
Summarize these stories into a résumé summary: the short paragraph at the top of a résumé.
<!-- end -->

<!-- part: task.role -->
Summarize these stories into a résumé role summary: the short paragraph under the role's title.
<!-- end -->

<!-- part: task.bullet -->
Write one résumé bullet per story, each with the number of the story it is written from. Each bullet is the finished line on the résumé: one accomplishment a reader takes in at a glance, not a summary of the whole story. First give "did": what the person did, in the story's own verb (such as positioned, led, owned, built, or worked with). Then "results": the one or two results the story states that matter most, each in the story's own words with its qualification (such as what it was measured across, or that it was not significant), or none where it states none. Then "text": the bullet, built from what they did, its scope and those results, with a mechanism only where it explains the work, in plain words as one sentence or two clauses joined by a semicolon. It must fit in two printed lines: about ${limit} words, never more than ${most}. Use a recognizable technical term where it explains the work, and say what an internal name does instead of using the name. Connect the details only as the story connects them: say that one thing was done by, through or for another, or that it caused a result, only where the story says so; otherwise give them as separate clauses or a short series of like items.
<!-- end -->

<!-- part: draft.bullet -->
STORIES:

${stories}

${task} ${rule}
Return {"bullets": [{"story": 1, "did": "...", "results": ["..."], "text": "..."}]}
<!-- end -->

<!-- part: draft.text -->
STORIES:

${stories}

${task} ${rule}
Return {"text": "..."}
<!-- end -->

<!-- part: tighten.bullet -->
BULLETS:

${kept}

Each of these bullets runs past two printed lines. Shorten each to at most ${limit} words, keeping them in this order, each with its number, by leaving out the detail it needs least -- a secondary mechanism or a lesser figure -- and cutting repeated words. Keep its accomplishment, whose work it was, its meaningful scope and its main results with their qualifications, and bring in nothing it does not say. Never shorten by dropping articles or joining words, by putting a symbol in place of words, or by turning a sentence into a list after a colon. Where ${limit} words cannot hold the accomplishment and an essential qualification, keep the words they need. ${rule}
Return {"bullets": [{"bullet": 1, "text": "..."}]}
<!-- end -->

<!-- part: tighten.text -->
TEXT:

${kept}

Tighten this into a résumé ${name}: at most ${sentences} sentences, each at most ${words} words, keeping its order. Leave out whole details to fit, never a number you keep. ${rule}
Return {"sentences": ["..."]}
<!-- end -->

<!-- part: name.summary -->
summary
<!-- end -->

<!-- part: name.role -->
role summary
<!-- end -->
```

The writer's template has **no slot for requirements**. Code fills `${stories}` with the stories,
verbatim. `${limit}` is 25 words and `${most}` is 27. The API holds the `story` and `bullet`
numbers to a JSON-schema enum of the numbers actually sent, and a bullet without a valid number is
dropped. Only `text` is stored. On Claude, "at most two results" is said in the schema's
description and held by code: an answer with more is refused whole
([P-42](../../evidence/03-claim-index.md#p-42)).

`tighten.bullet` is sent only the bullets longer than 220 characters, never the person's own. The
summary parts (`task.summary`, `task.role`, `draft.text`, `tighten.text`, `name.*`) belong to the
earlier summary path, which no Live path calls; the professional and role summaries come from a
positioning brief ([A-82](../../evidence/03-claim-index.md#a-82),
[A-101](../../evidence/03-claim-index.md#a-101)).

## Merge writer — `resume_subheadings`, part `merge.direct` (seed v1)

```text
<!-- part: merge.direct -->
STORIES:

${stories}

These ${count} stories each have a bullet on the résumé, shown under each story. Write one résumé bullet that combines them into a single line, replacing those bullets. A story marked "direct evidence" was chosen for this résumé as direct evidence for the job, and it leads the line: the bullet must still state what that story's bullet states now, what the person did and its result, and takes nothing more from that story. The other stories add to it only what fits beside it; where the words run out, it is what they add that goes, never what the direct-evidence story's bullet states. The bullet is the finished line on the résumé: one accomplishment a reader takes in at a glance. First give "did": what the person did in the direct-evidence story (in each, where more than one is marked), in its own verbs. Then "results": the results that story's bullet states now, each in its own words with its qualification, or none where it states none. Then "added": what the other stories add that fits beside them, in those stories' own words, or "" where nothing of theirs fits. Then "text": the bullet, built from "did", its scope and "results", with "added" where the words allow, in plain words as one sentence or two clauses joined by a semicolon, about ${limit} words and never more than ${most}. Connect the details only as the stories connect them.

The bullet must pass all four checks of the owner's bullet rubric:
1. Ownership: it shows what the person personally owned, decided or changed.
2. What it enabled: it names a concrete result or capability the stories state. A goal or aim ("to strengthen"), a responsibility or praise of judgment does not count; a metric is optional.
3. Evidence: the stories support the ownership, the result and the link between them; no fact from anywhere else.
4. Format: 25 words or fewer, in US English.
It should give a recruiter a concrete reason to call: the level the person worked at, the specific decision and what it enabled, a measurable result where the stories give one, in words a recruiter can picture and repeat to a hiring manager.

${rule}
Return {"did": "...", "results": ["..."], "added": "...", "text": "..."}
<!-- end -->
```

Step 8 of the subheadings step sends this, on Claude Haiku, for a flagged set that holds a story
selection chose as direct evidence; the `merge` part, for a set without one, asks the same without
the direct-evidence lines. `${stories}` holds the stories, each with its bullet as it now reads;
`${rule}` is the bullet writer's rule above. There is no slot for the requirements or the posting.
Code keeps the line only when every figure is in the stories and it has at most 27 words, and, for
this part, only where Jev reads it as still stating the direct-evidence bullet and as adding
something from the others ([K-43](../../evidence/03-claim-index.md#k-43)).

**Limits, stated:** "Use only the facts…" and the rubric's "no fact from anywhere else" are
instructions. No code compares a written bullet with its story on Live. Two narrower Jev readings
exist, neither a support check against the evidence: the merged line's "still states" reading
above, and the link from a bullet the person rewords to the story its words describe
([K-23](../../evidence/03-claim-index.md#k-23)).
