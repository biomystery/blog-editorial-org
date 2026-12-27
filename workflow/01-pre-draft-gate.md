# Workflow 01 — Pre-draft Gate

**Owner of the gate:** Editor-in-Chief, with the human owner.
**Rule:** Gate 1 is a hard **human interrupt**, not a passive check. See also [gates-and-approvals.md](gates-and-approvals.md). The pipeline stays paused, and Draft & Visuals (Bot #3) must not write any prose, until the owner explicitly agrees that the section-by-section outline is final. Do not draft or revise a draft while the outline is still being settled.

## Human interrupt and outline finalization

Gate 1 is not a rubber stamp. It is a hard stop before any prose is drafted.

1. The Editor-in-Chief pauses the pipeline and drafts the three gate items.
2. The Editor-in-Chief writes a section-by-section outline to `<EDITORIAL_LIBRARY>/drafts/<slug>/outline.md`, backed by `evidence-pack.md`, and presents it in the 1:1 chat together with the core judgment and the target reader + promise.
3. Optional external outline review: the Editor-in-Chief may send `outline.md` and the evidence pack to a stateless External Reviewer (fresh session, memory off, no project instructions or connectors, different model family) after a local privacy scan. This review does not replace the owner's sign-off.
4. The owner and the Editor-in-Chief iterate on `outline.md`, reviewing it section by section, until the structure is explicitly finalized. Each revision stays in `outline.md`; the pipeline does not move on because the outline merely looks reasonable.
5. The owner signs off the finalized outline. Record that sign-off in `notes/gate.md` (`Status: locked`, with the date).
6. Until that explicit agreement, the pipeline stays paused. Draft & Visuals is forbidden from writing prose, and the Editor-in-Chief does not dispatch the draft.
7. Only after the finalized `outline.md` is signed off does Draft & Visuals receive the brief to start writing, following that outline.

Reshaping a short outline takes minutes; fixing a structural flaw after a full draft is expensive. A strong idea still stays paused at the outline stage until the structure is final.

## The three items

| # | Item | What "locked" means |
|---|---|---|
| 1 | **One-sentence core judgment** | A single sentence stating the post's main claim. It opens the post and is echoed in the closing section. |
| 2 | **Target reader + promise** | Who the post is for, and what that reader will be able to understand, decide, or do after reading it. |
| 3 | **Research-article outline, backed by a verified evidence pack** | Section-by-section structure in research-article form (claim, evidence, figures and tables, discussion) with an approximate word budget per section, planned tables and figures, and the total body-word target (1,200–1,600 words for project write-ups). |

## Inputs

- `evidence-pack.md` from Evidence & Radar, with verified primary sources and first-hand measurements separated from external claims.
- Optional: a short list of title candidates.

## Procedure

1. At the start of the post, the team reads the relevant files in `<PRIVATE_ORG_REPO>/playbooks/`. Evidence & Radar prepares `notes/evidence-pack.md` in `<EDITORIAL_LIBRARY>/drafts/<slug>/`, drawing candidate topics from the idea inbox at `<EDITORIAL_LIBRARY>/drafts/idea-inbox.md`.
2. The Editor-in-Chief drafts the three items from the evidence pack and writes the section-by-section outline to `<EDITORIAL_LIBRARY>/drafts/<slug>/outline.md`.
3. The Editor-in-Chief **interrupts** the pipeline and presents the three items, including `outline.md`, to the owner **in the 1:1 chat**, together with any open questions (for example an unverified model version or an unclear ownership claim).
4. The owner confirms or adjusts each item. The Editor-in-Chief revises `outline.md` and presents it again until the owner explicitly agrees that the outline is final.
5. Record the sign-off in `notes/gate.md`. Only then does the Editor-in-Chief dispatch Draft & Visuals, passing file paths, the locked items, and the approved `outline.md`.

## Gate record template

```markdown
## Pre-draft gate — <slug>

Status: proposed | revising | locked
Locked on: YYYY-MM-DD

### Title candidates
- <title option 1>
- <title option 2>

### 1. Core judgment
<one sentence>

### 2. Target reader + promise
- Reader: <who>
- Promise: <what the reader gets>

### 3. Outline, backed by a verified evidence pack (with word budget)

The working outline lives in `outline.md`. This section records the finalized version after the owner signs off.

Outline file: `outline.md`
Outline finalized and signed off by the owner: yes | no
1. Opening — core judgment (~150 words)
2. <section> (~N words) — Figure 1: <planned diagram>
3. <section> (~N words) — Table 1: <planned table>
...
N. Closing — echo the core judgment (~100 words)

Total target: ~1,500 body words (range 1,200–1,600)

### Open questions for the owner
- <question>
```
