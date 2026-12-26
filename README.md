![Promo card: Building a 4-Bot Editorial Team for Technical Writing](docs/promo-card.png)

# Blog Editorial Org

This repository is a **platform-agnostic reference blueprint and Markdown template pack**. It has no code dependencies and does not require SSH or a local CLI setup. You can run the same roles, gates, and cross-model review in any multi-agent tool, or even across separate model chat windows.

A small multi-agent **blog editorial organization**: four bots, one human owner, and a set of explicit gates that decide what gets drafted, reviewed, published, and promoted.

This repository packages the roles, reporting lines, workflow checklists, templates, and diagram skill used to run a personal technical blog (a static site such as GitHub Pages) plus X and LinkedIn distribution. Everything here is a sanitized template: private paths, hostnames, account names, and identifiers are replaced with placeholders such as `<EDITORIAL_LIBRARY>`, `<PUBLIC_BLOG_REPO>`, `<REMOTE_WORKSTATION>`, `<ANALYTICS_URL>`, and `<X_HANDLE>`.

## The core idea

> A multi-bot editorial team works well not because it has many bots, but because roles are few and clear, writing and review are separated, there is a single reporting outlet to the human owner, and every external publishing action is approved by a human.
>
> Anyone comfortable working in an agentic style can run this setup alone: four clear roles, one reporting line, separate writing and review, human approval gates, and an external persistence layer that keeps the team's memory outside any single chat or model vendor.

## The four roles

| # | Role | Owns | Hard constraint |
|---|---|---|---|
| 1 | [Editor-in-Chief](roles/01-editor-in-chief.md) | Collect → Distill → Structure → Feedback loop; orchestration; the single point of contact for the owner | Runs Gate 1 as a hard human interrupt: pauses the pipeline and iterates `outline.md` with the owner until the outline is explicitly finalized; keeps the exact model-version ledger |
| 2 | [Evidence & Radar](roles/02-evidence-radar.md) | `evidence-pack.md`; industry / X topic radar | Primary sources only; verify every link; keep first-hand measurements separate from external claims; radar returns a ranked Top 3, not raw notes |
| 3 | [Draft & Visuals](roles/03-writer-visuals.md) | `draft.md`; architecture / sequence diagrams; banner; promo cards | Does not write prose until the owner signs off the finalized `outline.md`; 1,200–1,600 body words; never self-approves |
| 4 | [Review, Publish & Growth](roles/04-reviewer-growth.md) | Independent cross-model review; publishing; X + LinkedIn packs; analytics feedback | Writes separate review files; executes publishing and posts only after the owner's explicit approval, dispatched by the Editor-in-Chief |

## Diagrams

### Organization architecture

![4-bot editorial organization: reporting and approval topology](docs/org-architecture.png)

*Reporting and approval topology: the human owner works with one Editor-in-Chief; the three specialists coordinate in the group chat and report up; all roles read rules from and write files to the External Persistence Layer (Shared Editorial Library); external targets are reached only after human approval; Review, Publish & Growth executes the publish or post. Editable source: [docs/org-architecture.svg](docs/org-architecture.svg).*

### Standard editorial workflow

![Collect-to-feedback editorial pipeline and trust boundaries](docs/editorial-workflow.png)

*Collect → Distill → Structure → pre-draft gate → Draft & Illustrate → independent cross-model review → publish → X / LinkedIn promotion → Day 7 feedback, with three human gates, the External Persistence Layer (playbooks, drafts, archive) and its lessons loop, and the private library vs. public repository boundary. Editable source: [docs/editorial-workflow.svg](docs/editorial-workflow.svg).*

## Reporting and approval topology

The same topology as copyable Mermaid:


```mermaid
flowchart TD
    Owner(["Human owner"])
    EIC["Editor-in-Chief<br/>single point of contact"]
    ER["Evidence & Radar"]
    WV["Draft & Visuals"]
    RG["Review, Publish & Growth"]
    Group{{"Group chat<br/>parallel coordination"}}
    DM{{"1:1 chat with owner<br/>approvals and external actions"}}
    subgraph Library["External Persistence Layer — Shared Editorial Library (Obsidian Vault / Google Drive / Private Git)"]
        PB["playbooks/<br/>rules, style, cadence, retrospectives"]
        IB["drafts/idea-inbox.md<br/>candidate topics"]
        DR["drafts/&lt;slug&gt;/<br/>gate, evidence, drafts, reviews"]
        IB -->|"topics"| DR
        AR["archive/&lt;slug&gt;/<br/>published copy, social copy,<br/>attribution, Day 7 analytics, lessons"]
        PB -->|"feeds"| DR -->|"after publish"| AR
        AR -.->|"lessons & Day 7 findings"| PB
    end
    Public[("&lt;PUBLIC_BLOG_REPO&gt;<br/>published posts and assets only")]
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
    ER <-->|"read rules / write files"| DR
    WV <-->|"read rules / write files"| DR
    RG <-->|"read rules / write files"| DR
    EIC -->|"approved rule changes"| PB
    RG -.->|"executes after owner approval"| Public
    RG -.->|"executes after owner approval"| Ext
```

## Human-in-the-loop governance

- **Pre-draft gate (human interrupt and outline finalization).** Gate 1 is a hard human interrupt, not a passive check. The Editor-in-Chief pauses the pipeline and presents, in the 1:1 chat, (1) a one-sentence core judgment, (2) the target reader and the promise to that reader, and (3) a section-by-section `outline.md`, backed by a verified evidence pack. The outline is revised until the owner explicitly agrees that the structure is final. Until that sign-off, the pipeline stays paused and Draft & Visuals must not write prose. See [workflow/01-pre-draft-gate.md](workflow/01-pre-draft-gate.md).
- **Independent review.** The reviewer is from a different model family than the drafter (document any exception) and writes a separate review file. See [workflow/02-pre-publish-checklist.md](workflow/02-pre-publish-checklist.md).
- **Publish gate.** Nothing is pushed to the public site, and nothing is posted to X or LinkedIn, without the owner's explicit approval. Approvals happen in the 1:1 chat, not the group chat. The Editor-in-Chief obtains the owner's approval in the 1:1 chat; Review, Publish & Growth then executes the publish or post.
- **Feedback.** Day 7 analytics decide whether a post gets a second promotion wave. See [workflow/03-promotion-cadence.md](workflow/03-promotion-cadence.md).

## Quick start

### Prerequisites

- Four agents (or four system prompts), created from the files in [`roles/`](roles/).
- A group chat for parallel coordination, and a 1:1 chat between the owner and the Editor-in-Chief for approvals.
- A private editorial library that all four roles can read and write (see step 2).
- Access to at least two model families, so review can use a different family from drafting.
- A public static-site repository, `<PUBLIC_BLOG_REPO>`, kept separate from the library.

### Steps

1. Create the four roles and give each one its reporting line: the three specialists report to the Editor-in-Chief.
2. Set up the External Persistence Layer using [`templates/editorial-library-structure.md`](templates/editorial-library-structure.md): a private `<EDITORIAL_LIBRARY>` with `playbooks/`, `drafts/` (including `drafts/idea-inbox.md`), and `archive/`, stored in an Obsidian / Markdown vault, Google Drive, or a private Git repo. Seed `playbooks/` with the files in [`workflow/`](workflow/).
3. For each post, create `<EDITORIAL_LIBRARY>/drafts/<slug>/` and have Evidence & Radar fill in [`templates/evidence-pack.template.md`](templates/evidence-pack.template.md).
4. Run the [pre-draft gate](workflow/01-pre-draft-gate.md) as a human interrupt: the Editor-in-Chief writes `outline.md`, iterates it with the owner until the outline is explicitly finalized, and records the sign-off in `gate.md`. Do not start drafting before that sign-off.
5. Draft & Visuals drafts and illustrates; Review, Publish & Growth reviews with a different model family against the [pre-publish checklist](workflow/02-pre-publish-checklist.md).
6. Review, Publish & Growth prepares X and LinkedIn copy from the [templates](templates/) and follows the [promotion cadence](workflow/03-promotion-cadence.md).
7. The Editor-in-Chief presents the draft, figures, and promotion copy to the owner in the 1:1 chat. After approval, the Editor-in-Chief dispatches Review, Publish & Growth to publish.
8. After publishing, run [post-publish hygiene](workflow/04-post-publish-hygiene.md).
9. On Day 7, Review, Publish & Growth runs the analytics review and writes `day7-analytics.md` and `post-mortem.md` in `archive/<slug>/`; the Editor-in-Chief turns lessons into retrospectives and updates `playbooks/` with owner approval.

## External Persistence Layer (Shared Editorial Library)

Bot chats are temporary, and models change. The editorial library keeps the team's durable memory in ordinary files, independent of any chat session or model vendor:

| Bucket | Holds |
|---|---|
| `playbooks/` | Editorial rules, style guide, promotion cadence, diagram standards, and retrospectives that turn failures into rules |
| `drafts/idea-inbox.md` and `drafts/<slug>/` | Idea inbox, gate record, `evidence-pack.md`, `draft.md`, independent `review-<model>.md` files, promotion drafts, working assets |
| `archive/<slug>/` | Final published copy, social copy, attribution ledger, revision notes, Day 7 analytics, and post-mortem lessons |

Day 7 findings and post-mortems flow back into `playbooks/`, so each post leaves the team with better rules. Layout and conventions: [`templates/editorial-library-structure.md`](templates/editorial-library-structure.md).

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

## Placeholder glossary

| Placeholder | Meaning |
|---|---|
| `<EDITORIAL_LIBRARY>` | Root of the private External Persistence Layer (Obsidian / Markdown vault, Google Drive, or private Git repo) |
| `<PUBLIC_BLOG_REPO>` | Public static-site repository that holds only published posts and assets |
| `<REMOTE_WORKSTATION>` | Machine where remote coding CLIs run |
| `<ANALYTICS_URL>` | Analytics dashboard or API for the blog |
| `<X_HANDLE>` | The owner's X account handle |
| `<slug>` | Short folder name for one post, reused in `drafts/`, `archive/`, and `assets/posts/` |
| `<title-slug>` | URL slug derived from the post title, used in `permalink` |
| `<model>` | Reviewer model name, used in `review-<model>.md` |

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
│   ├── editorial-library-structure.md External Persistence Layer layout
│   ├── evidence-pack.template.md
│   ├── post-frontmatter.template.yaml
│   ├── x-post.template.md
│   └── linkedin-post.template.md
├── skills/
│   └── blog-vector-diagrams/SKILL.md  Site-matched 2x SVG diagram skill
├── docs/
│   ├── promo-card.png/.svg           16:9 promo card used as the README banner
│   ├── org-architecture.png/.svg     Reporting, approval, and persistence topology (2x)
│   └── editorial-workflow.png/.svg   Collect-to-feedback pipeline and library loop (2x)
├── LICENSE                           MIT
└── .gitignore
```

## License

[MIT](LICENSE).
