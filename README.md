![Promo card: Building a 4-Bot Editorial Team for Technical Writing](docs/promo-card.png)

# Blog Editorial Org

This repository is a **platform-agnostic reference blueprint and Markdown template pack**. It has no code dependencies and does not require SSH or a local coding CLI. You can run the same roles, gates, and cross-model review in any multi-agent tool, or across separate model chat windows.

Any reader can run Gate 2 cross-model review by pasting the locally redacted draft, the evidence pack, and the review checklist into a **fresh, memory-off chat window of a different model family**.

A small multi-agent **blog editorial organization**: four bots, one human owner, one stateless external reviewer used at review time, and three human gates that decide what gets drafted, published, and written back into the team's rules.

This repository packages the roles, reporting lines, workflow checklists, templates, and diagram skill used to run a personal technical blog (a static site such as GitHub Pages). Optional X and LinkedIn distribution notes are included, but distribution is not a gate. Everything here is a sanitized template: private paths, hostnames, account names, and identifiers are replaced with placeholders such as `<EDITORIAL_LIBRARY>`, `<PUBLIC_BLOG_REPO>`, `<ANALYTICS_URL>`, and `<X_HANDLE>`.

Current blueprint version: **v2.2.0** (2026-12-27). The **v1.0** baseline (2026-12-24) is recorded in [CHANGELOG.md](CHANGELOG.md).

## The core idea

> A multi-bot editorial team works well not because it has many bots, but because roles are few and clear, writing and review are separated, there is a single reporting outlet to the human owner, and every change to what gets published — or to the team's own rules — is approved by a human.
>
> Anyone comfortable working in an agentic style can run this setup alone: four clear roles, one reporting line, separate writing and review, three human approval gates, and an external library that keeps memory, playbooks, and reusable skills outside any single chat or model vendor.

The compounding bet is deliberate and still being tested: at cold start, a four-bot team can cost more effort than one standalone assistant. The design expects later posts to benefit from rules and skills that earlier retrospectives added, and only after the owner approved them. That is **human-approved evolution**, not automatic self-rewriting.

## The four roles

| # | Role | Owns | Hard constraint |
|---|---|---|---|
| 1 | [Editor-in-Chief](roles/01-editor-in-chief.md) | Collect → Distill → Structure → Feedback loop; orchestration; the single point of contact for the owner | Runs Gate 1 as a hard human interrupt: pauses the pipeline and iterates `outline.md` with the owner until the outline is explicitly finalized. Leads the Gate 3 retrospective and brings one consolidated proposal to the owner. Keeps the exact model-version ledger. |
| 2 | [Evidence & Radar](roles/02-evidence-radar.md) | `evidence-pack.md`; industry / X topic radar | Primary sources only; verify every link; keep first-hand measurements separate from external claims; radar returns a ranked Top 3, not raw notes |
| 3 | [Draft & Visuals](roles/03-writer-visuals.md) | `draft.md`; architecture / sequence diagrams; banner; promo cards | Does not write prose until the owner signs off the finalized `outline.md`; 1,200–1,600 body words; never self-approves |
| 4 | [Review, Publish & Growth](roles/04-reviewer-growth.md) | Local privacy scan and review packaging; publishing after approval; optional promotion packs | Runs the local privacy scan and redaction **before** anything is sent to an external reviewer. Does not replace the stateless External Reviewer. Executes publishing only after the owner's explicit approval, dispatched by the Editor-in-Chief |

### Stateless External Reviewer (not a fifth standing bot)

The External Reviewer is a review-time node, not a member of the daily editorial group.

**Stateless** means: a fresh session, memory off, no project instructions, and no connectors. It is from a **different model family** than the drafter. It receives only the locally redacted draft, the evidence pack, and the review checklist, and it audits factual claims and qualifiers.

It may also review `outline.md` at Gate 1, optionally, under the same isolation. Bot #4 packages the material and checks links and YAML; the external reviewer concentrates on facts and argument.

## Diagrams

### Organization architecture

![4-bot editorial organization: reporting and approval topology](docs/org-architecture.png)

*Reporting and approval topology: the human owner works with one Editor-in-Chief; the three specialists coordinate in the group chat and report up; all roles read tagged rules from the Private Org Git Repo (Layers 1–2 SSOT, `vX.Y.Z`) and write per-post files to the Private Vault (Layer 3 SSOT); one-way targets are reached only after human approval. Editable source: [docs/org-architecture.svg](docs/org-architecture.svg).*

### Standard editorial workflow

![Collect-to-feedback editorial pipeline, three human gates, and stateless external reviewer](docs/editorial-pipeline.png)

*Seven stages: Collect → Distill → Structure → Draft & Illustrate → Independent Review → Publish → Feedback. Gate 1 finalizes `outline.md` before drafting. Gate 2 runs a local privacy scan, then a stateless External Reviewer, then 1:1 publish approval. Gate 3 is the post-publish retrospective and evolution gate: the owner approves the exact Git diff, and approved playbook or skill changes are committed and tagged `vX.Y.Z`, then deployed one-way to runtime. Optional distribution is not a gate. Editable sources: [docs/editorial-pipeline.svg](docs/editorial-pipeline.svg) and [docs/editorial-workflow.svg](docs/editorial-workflow.svg).*

## Reporting and approval topology

The same topology as copyable Mermaid:

```mermaid
flowchart TD
    Owner(["Human owner"])
    EIC["Editor-in-Chief<br/>single point of contact"]
    ER["Evidence & Radar"]
    WV["Draft & Visuals"]
    RG["Review, Publish & Growth"]
    XR["Stateless External Reviewer<br/>fresh session, memory off<br/>different model family"]
    Group{{"Group chat<br/>coordination and Gate 3 retrospective"}}
    DM{{"1:1 chat with owner<br/>approvals"}}
    subgraph Library["External Editorial Library (Obsidian Vault / Google Drive / Private Git) — versioned v1 → v2"]
        PB["playbooks/<br/>decoupled rules tailored to the author"]
        SK["skills/<br/>reusable toolbox"]
        DR["drafts/&lt;slug&gt;/<br/>gate, outline, evidence, drafts, reviews"]
        AR["archive/&lt;slug&gt;/<br/>published copy, attribution,<br/>post-mortem"]
        PB -->|"feeds"| DR -->|"after publish"| AR
        SK -->|"feeds"| DR
        AR -.->|"approved retrospective"| PB
        AR -.->|"approved reusable skill"| SK
    end
    Public[("&lt;PUBLIC_BLOG_REPO&gt;<br/>published posts and assets only")]

    Owner <-->|"decisions, approvals"| DM
    DM <--> EIC
    EIC --- Group
    Group --- ER
    Group --- WV
    Group --- RG
    ER -->|"reports"| EIC
    WV -->|"reports"| EIC
    RG -->|"reports"| EIC
    RG -.->|"after local privacy scan"| XR
    XR -.->|"fact and qualifier findings"| RG
    EIC -->|"approved rule or skill changes"| PB
    RG -.->|"executes after owner approval"| Public
```

## Three human gates

Full procedure: [workflow/gates-and-approvals.md](workflow/gates-and-approvals.md). Pipeline stages: [workflow/pipeline.md](workflow/pipeline.md).

### Gate 1 — Pre-draft Gate (human interrupt and `outline.md` finalization)

Gate 1 is a hard pause before drafting, not a passive check. In the 1:1 chat, the Editor-in-Chief presents:

1. a one-sentence core judgment;
2. the target reader and the promise to that reader;
3. a section-by-section `outline.md`, backed by a verified evidence pack.

An external outline review is optional. The outline is revised until the owner explicitly signs off. Until then, Draft & Visuals must not write prose. See [workflow/01-pre-draft-gate.md](workflow/01-pre-draft-gate.md).

### Gate 2 — Pre-publish Gate (privacy first, then stateless cross-model review, then human approval)

Order is mandatory:

1. **Local privacy scan and redaction first.** Do not send the draft or evidence pack to an external model before this step.
2. **Bot #4 packages** the redacted draft, the evidence pack, and the review checklist, and runs live URL and YAML validation.
3. **Dispatch to a stateless External Reviewer** (fresh session, memory off, no project instructions or connectors, different model family) to audit factual claims and qualifiers. Pasting those three items into a fresh chat window is enough; no local coding CLI is required.
4. **Fixes** from the review, written up in a separate `review-<model>.md`. A cut larger than about 20% gets another independent review of factual qualifiers.
5. **1:1 human publish approval.** Nothing is pushed to the public site without the owner's explicit approval.

See [workflow/02-pre-publish-checklist.md](workflow/02-pre-publish-checklist.md).

### Gate 3 — Post-publish Evolution Gate (team retrospective and human approval)

After the post is published, the Editor-in-Chief leads a short retrospective with the four bots in the group chat. The Editor-in-Chief then brings **one consolidated proposal** to the 1:1 chat: rule additions or pruning for `playbooks/`, or a new reusable skill. **"No change" is a valid outcome.**

Only owner-approved updates enter the external library. An approved structural or behavioral change bumps the organization version with a three-part `vX.Y.Z` tag. See [workflow/04-post-publish-hygiene.md](workflow/04-post-publish-hygiene.md) and [CHANGELOG.md](CHANGELOG.md).

Approvals happen in the 1:1 chat, not the group chat.

## Quick start

### Prerequisites

- Four agents (or four system prompts), created from the files in [`roles/`](roles/).
- A group chat for coordination and the post-publish retrospective, and a 1:1 chat between the owner and the Editor-in-Chief for approvals.
- A private editorial library that all four roles can read and write.
- Access to at least two model families, so review can use a different family from drafting. A second chat window is enough.
- A public static-site repository, `<PUBLIC_BLOG_REPO>`, kept separate from the library.

### Steps

1. Create the four roles. The three specialists report to the Editor-in-Chief, who is the owner's single point of contact.
2. Set up the external library from [`templates/editorial-library-structure.md`](templates/editorial-library-structure.md): private `playbooks/`, `skills/`, `drafts/`, and `archive/`. Tailor `playbooks/` to your own writing habits. Start the organization at `v1.0`.
3. For each post, create `<EDITORIAL_LIBRARY>/drafts/<slug>/` and have Evidence & Radar fill in [`templates/evidence-pack.template.md`](templates/evidence-pack.template.md).
4. Run Gate 1: iterate `outline.md` with the owner until explicit sign-off. Do not draft before that.
5. Draft & Visuals drafts and illustrates from the signed-off outline.
6. Run Gate 2 in order: local privacy scan and redaction, Bot #4 packaging plus URL and YAML checks, stateless External Reviewer, fixes, then 1:1 publish approval.
7. After approval, the Editor-in-Chief dispatches Review, Publish & Growth to publish.
8. After publishing, run Gate 3: group retrospective, one consolidated proposal, owner approval, then write approved changes and bump the version if the criteria in [CHANGELOG.md](CHANGELOG.md) are met.
9. Optional: prepare X and LinkedIn copy from the [templates](templates/) and the [optional distribution notes](workflow/03-promotion-cadence.md). Every outbound post still waits for the owner's approval. This is not Gate 3.

## External library, reusable skills, and versioning

Bot chats are temporary, and models change. The editorial library keeps durable memory in ordinary files, independent of any chat session or model vendor. The rules are **decoupled from the bots**: the four roles are the skeleton, and `playbooks/` can be tailored to each author's habits without rebuilding the team.

Two durable layers compound across posts:

| Layer | Holds |
|---|---|
| Externalized memory and decoupled `playbooks/` | Editorial rules, style, retrospectives, and the decisions in `drafts/` and `archive/` |
| Reusable skills / toolbox | Repeatable procedures, including [`skills/blog-vector-diagrams/`](skills/blog-vector-diagrams/SKILL.md) (site-matched SVG, 2× render, zoomed visual QC) |

| Bucket | Holds |
|---|---|
| `playbooks/` | Editorial rules, style guide, diagram standards, and retrospectives |
| `skills/` | Reusable skills and checklists the team can run again |
| `drafts/<slug>/` | Gate record, `outline.md`, `evidence-pack.md`, `draft.md`, review files, working assets |
| `archive/<slug>/` | Final published copy, attribution ledger, revision notes, and post-mortem lessons |

Organization versions mark approved evolution of gates, roles, playbooks, or skills. New releases use three-part `vX.Y.Z` tags plus [CHANGELOG.md](CHANGELOG.md). See [Compounding Artifacts & Versioned Maintenance](docs/maintenance.md).

## Compounding Artifacts & Versioned Maintenance

Keeping state outside chat prevents silent drift only when every artifact has **one writable Single Source of Truth (SSOT)** and every downstream copy is strictly one-way.

![Compounding artifacts and versioned maintenance: source-of-truth stores, Gate 3 exact-diff approval, and one-way targets](docs/artifacts-maintenance.png)

*Edit only in the source of truth, evolve through Gate 3 exact-diff approval, and project strictly one-way to runtime and public targets.*

- **Dual-repo separation.** Compounding assets (Layer 1 and Layer 2) live in a dedicated **Private Org Git Repo**. The **Private Vault** holds only unversioned per-post files (Layer 3) plus a pointer link to the Org Repo. The blueprint repository is a separate, allowlist-sanitized export and receives **zero private Git history**.
- **Three-layer SSOT.** Layer 1 is the skeleton (`roles/` and `workflow/`). Layer 2 is the compounding toolbox (`playbooks/` and `skills/`). Layer 3 is per-post data (`drafts/<slug>/` → `archive/<slug>/`). Each layer has one writable home.
- **`vX.Y.Z` tags + `CHANGELOG.md`.** Major for Layer 1 skeleton changes, Minor for Layer 2 playbook and skill changes, and Patch for fixes and typos. Each post pins its org `vX.Y.Z` tag at Collect.
- **Gate 3 exact-diff approval.** After publication, the Editor-in-Chief brings one consolidated proposal. "No change" is valid. The owner approves the **exact Git diff** before the change is committed and tagged `vX.Y.Z`.
- **One-way runtime deploy and rollback.** Approved tags deploy one way to runtime profiles and the skills store, then are read back and verified. Rollback is `git revert → new tag → redeploy`, without rewriting history.

Full rules, the storage table, and the deploy checks: [docs/maintenance.md](docs/maintenance.md).

## Optional distribution notes

Distribution is optional and is **not** Gate 3. If the owner wants X or LinkedIn promotion, prepare the copy, confirm timing in the 1:1 chat, and post only after explicit approval. See [workflow/03-promotion-cadence.md](workflow/03-promotion-cadence.md).

## Placeholder glossary

| Placeholder | Meaning |
|---|---|
| `<EDITORIAL_LIBRARY>` | Root of the private external editorial library (Obsidian / Markdown vault, Google Drive, or private Git repo) |
| `<PRIVATE_ORG_REPO>` | The Private Org Git Repo: source of truth for Layer 1 (`roles/`, `workflow/`) and Layer 2 (`playbooks/`, `skills/`) |
| `<PRIVATE_VAULT>` | The Private Vault: source of truth for Layer 3 per-post files (`drafts/<slug>/` and the published archive) |
| `<PUBLIC_BLOG_REPO>` | Public static-site repository that holds only published posts and assets |
| `<ANALYTICS_URL>` | Optional analytics dashboard for the blog |
| `<X_HANDLE>` | The owner's X account handle, used only in optional distribution notes |
| `<slug>` | Short folder name for one post, reused in `drafts/`, `archive/`, and `assets/posts/` |
| `<title-slug>` | URL slug derived from the post title, used in `permalink` |
| `<model>` | Reviewer model name, used in `review-<model>.md` |

## Repository layout

```text
.
├── README.md
├── ARCHITECTURE.md
├── CHANGELOG.md                      Organization versions (vX.Y.Z)
├── roles/
│   ├── 01-editor-in-chief.md
│   ├── 02-evidence-radar.md
│   ├── 03-writer-visuals.md
│   └── 04-reviewer-growth.md
├── workflow/
│   ├── pipeline.md                   Seven stages and three gates
│   ├── gates-and-approvals.md        Gate 1, Gate 2, Gate 3
│   ├── 01-pre-draft-gate.md
│   ├── 02-pre-publish-checklist.md
│   ├── 03-promotion-cadence.md       Optional distribution notes, not a gate
│   └── 04-post-publish-hygiene.md    Includes the Gate 3 retrospective
├── templates/
│   ├── editorial-library-structure.md
│   ├── evidence-pack.template.md
│   ├── post-frontmatter.template.yaml
│   ├── x-post.template.md
│   └── linkedin-post.template.md
├── skills/
│   └── blog-vector-diagrams/SKILL.md
├── docs/
│   ├── promo-card.png/.svg
│   ├── org-architecture.png/.svg
│   ├── editorial-pipeline.png/.svg
│   ├── editorial-workflow.png/.svg   Same pipeline diagram, previous filename
│   ├── maintenance.md                Compounding artifacts and versioned maintenance
│   └── artifacts-maintenance.png     Source-of-truth, Gate 3, and one-way deploy diagram
└── LICENSE
```

## License

[MIT](LICENSE).
