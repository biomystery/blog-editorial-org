# Blog Editorial Org

A small multi-agent **blog editorial organization**: four bots, one human owner, and a set of explicit gates that decide what gets drafted, reviewed, published, and promoted.

This repository packages the roles, reporting lines, workflow checklists, templates, and diagram skill used to run a personal technical blog (a static site such as GitHub Pages) plus X and LinkedIn distribution. Everything here is a sanitized template: private paths, hostnames, account names, and identifiers are replaced with placeholders such as `<PRIVATE_VAULT_DIR>`, `<PUBLIC_BLOG_REPO>`, `<REMOTE_WORKSTATION>`, `<ANALYTICS_URL>`, and `<X_HANDLE>`.

## The core idea

> A multi-bot editorial team works well not because it has many bots, but because roles are few and clear, writing and review are separated, there is a single reporting outlet to the human owner, and every external publishing action is approved by a human.

## The four roles

| # | Role | Owns | Hard constraint |
|---|---|---|---|
| 1 | [Editor-in-Chief](roles/01-editor-in-chief.md) | Collect → Distill → Structure → Feedback loop; orchestration; the single point of contact for the owner | Locks the core judgment, reader + promise, and outline with the owner before any draft starts; keeps the exact model-version ledger |
| 2 | [Evidence & Radar](roles/02-evidence-radar.md) | `evidence-pack.md`; industry / X topic radar | Primary sources only; verify every link; keep first-hand measurements separate from external claims; radar returns a ranked Top 3, not raw notes |
| 3 | [Writer & Visuals](roles/03-writer-visuals.md) | `draft.md`; architecture / sequence diagrams; banner; promo cards | Does not start before the pre-draft gate; 1,200–1,600 body words; never self-approves |
| 4 | [Reviewer & Growth](roles/04-reviewer-growth.md) | Independent cross-model review; publishing prep; X + LinkedIn packs; analytics feedback | Writes separate review files; publishes and posts only after the owner's explicit approval |

### Why four, not six to eight?

The four roles map one-to-one onto the workflow stages: research, drafting and illustration, review and distribution, and editorial coordination. Splitting illustration or social promotion into separate bots adds handoffs without adding independence. Review and growth sit with one role because they happen at different times (before launch vs. after launch) and share the same "does this match the published text?" check.

Consider a fifth bot only when the workload genuinely changes shape, for example a separate high-frequency vertical column that needs daily paper and news tracking, or video / podcast production.

## Diagrams

### Organization architecture

![4-bot editorial organization: reporting and approval topology](docs/org-architecture.png)

*Reporting and approval topology: the human owner works with one Editor-in-Chief; the three specialists coordinate in the group chat and report up; external targets are reached only after human approval. Editable source: [docs/org-architecture.svg](docs/org-architecture.svg).*

### Standard editorial workflow

![Collect-to-feedback editorial pipeline and trust boundaries](docs/editorial-workflow.png)

*Collect → Distill → Structure → pre-draft gate → Draft & Illustrate → independent cross-model review → publish → X / LinkedIn promotion → Day 7 feedback, with three human gates and the private vault vs. public repository boundary. Editable source: [docs/editorial-workflow.svg](docs/editorial-workflow.svg).*

## Reporting and approval topology

The same topology as copyable Mermaid:


```mermaid
flowchart TD
    Owner(["Human owner"])
    EIC["Editor-in-Chief<br/>single point of contact"]
    ER["Evidence & Radar"]
    WV["Writer & Visuals"]
    RG["Reviewer & Growth"]
    Group{{"Group chat<br/>parallel coordination"}}
    DM{{"1:1 chat with owner<br/>approvals and external actions"}}
    Vault[("<PRIVATE_VAULT_DIR><br/>drafts, evidence, reviews")]
    Public[("<PUBLIC_BLOG_REPO><br/>published posts and assets only")]
    Ext["X / LinkedIn / live site"]

    Owner <-->|"decisions, approvals"| DM
    DM <--> EIC
    EIC --- Group
    Group --- ER
    Group --- WV
    Group --- RG
    ER -->|"reports"| EIC
    WV -->|"reports"| EIC
    RG -->|"reports"| EIC
    ER --> Vault
    WV --> Vault
    RG --> Vault
    RG -.->|"only after owner approval"| Public
    RG -.->|"only after owner approval"| Ext
```

## Human-in-the-loop governance

- **Pre-draft gate.** No draft starts until the owner confirms (1) a one-sentence core judgment, (2) the target reader and the promise to that reader, and (3) the outline. See [workflow/01-pre-draft-gate.md](workflow/01-pre-draft-gate.md).
- **Independent review.** The reviewer is a different model from the drafter and writes a separate review file. See [workflow/02-pre-publish-checklist.md](workflow/02-pre-publish-checklist.md).
- **Publish gate.** Nothing is pushed to the public site, and nothing is posted to X or LinkedIn, without the owner's explicit approval. Approvals happen in the 1:1 chat, not the group chat.
- **Feedback.** Day 7 analytics decide whether a post gets a second promotion wave. See [workflow/03-promotion-cadence.md](workflow/03-promotion-cadence.md).

## Quick start

1. Create four agents (or four system prompts) from the files in [`roles/`](roles/). Give each one its reporting line: the three specialists report to the Editor-in-Chief.
2. Choose a private working location, `<PRIVATE_VAULT_DIR>/Blog drafts/<slug>/`, and a public site repository, `<PUBLIC_BLOG_REPO>`. Keep them separate.
3. For each post, create `<slug>/` and have Evidence & Radar fill in [`templates/evidence-pack.template.md`](templates/evidence-pack.template.md).
4. Run the [pre-draft gate](workflow/01-pre-draft-gate.md) with the owner.
5. Writer & Visuals drafts and illustrates; Reviewer & Growth reviews with a different model against the [pre-publish checklist](workflow/02-pre-publish-checklist.md).
6. The Editor-in-Chief presents the draft, figures, and promotion copy to the owner in the 1:1 chat. Publish only after approval.
7. Prepare X and LinkedIn copy from the [templates](templates/) and follow the [promotion cadence](workflow/03-promotion-cadence.md).
8. After publishing, run [post-publish hygiene](workflow/04-post-publish-hygiene.md).

## Promotion flow

```mermaid
flowchart LR
    P["Blog post live"] --> X0["Day 0: X main post<br/>hook + 3 bullets + 16:9 card<br/>no link"]
    X0 --> XR["Day 0: first self-reply<br/>blog link + new takeaway"]
    XR --> LI["Day 1–2: LinkedIn<br/>Tue–Thu morning"]
    LI --> A{"Day 7: analytics review"}
    A -->|"strong long tail"| W["Second wave on X"]
    A -->|"weak traction"| N["Focus on next post"]
```

Details: [workflow/03-promotion-cadence.md](workflow/03-promotion-cadence.md).

## Repository layout

```text
.
├── README.md                         Overview, roles, topology, quick start
├── ARCHITECTURE.md                   Design decisions and governance in depth
├── roles/
│   ├── 01-editor-in-chief.md
│   ├── 02-evidence-radar.md
│   ├── 03-writer-visuals.md
│   └── 04-reviewer-growth.md
├── workflow/
│   ├── 01-pre-draft-gate.md
│   ├── 02-pre-publish-checklist.md
│   ├── 03-promotion-cadence.md
│   └── 04-post-publish-hygiene.md
├── templates/
│   ├── evidence-pack.template.md
│   ├── post-frontmatter.template.yaml
│   ├── x-post.template.md
│   └── linkedin-post.template.md
├── skills/
│   └── blog-vector-diagrams/SKILL.md  Site-matched 2x SVG diagram skill
├── docs/
│   ├── org-architecture.png/.svg     Reporting and approval topology (2x)
│   └── editorial-workflow.png/.svg   Collect-to-feedback pipeline (2x)
├── LICENSE                           MIT
└── .gitignore
```

## License

[MIT](LICENSE).
