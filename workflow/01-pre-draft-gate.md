# Workflow 01 — Pre-draft Gate

**Owner of the gate:** Editor-in-Chief, with the human owner.
**Rule:** never dispatch a draft until the owner has locked all three items below.

## The three items

| # | Item | What "locked" means |
|---|---|---|
| 1 | **One-sentence core judgment** | A single sentence stating the post's main claim. It opens the post and is echoed in the closing section. |
| 2 | **Target reader + promise** | Who the post is for, and what that reader will be able to understand, decide, or do after reading it. |
| 3 | **Outline, backed by a verified evidence pack** | Section-by-section structure with an approximate word budget per section, planned tables and figures, and the total body-word target (1,200–1,600 words for project write-ups). |

## Inputs

- `evidence-pack.md` from Evidence & Radar, with verified primary sources and first-hand measurements separated from external claims.
- Optional: a short list of title candidates.

## Procedure

1. At the start of the post, the team reads the relevant files in `<EDITORIAL_LIBRARY>/playbooks/`. Evidence & Radar prepares `evidence-pack.md` in `<EDITORIAL_LIBRARY>/drafts/<slug>/`, drawing candidate topics from the idea inbox at `<EDITORIAL_LIBRARY>/drafts/idea-inbox.md`.
2. The Editor-in-Chief drafts the three items from the evidence pack.
3. The Editor-in-Chief presents the three items to the owner **in the 1:1 chat**, together with any open questions (for example an unverified model version or an unclear ownership claim).
4. The owner confirms or adjusts each item.
5. Only then does the Editor-in-Chief dispatch Draft & Visuals, passing file paths and the locked items.

## Gate record template

```markdown
## Pre-draft gate — <slug>

Status: proposed | locked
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
1. Opening — core judgment (~150 words)
2. <section> (~N words) — Figure 1: <planned diagram>
3. <section> (~N words) — Table 1: <planned table>
...
N. Closing — echo the core judgment (~100 words)

Total target: ~1,500 body words (range 1,200–1,600)

### Open questions for the owner
- <question>
```
