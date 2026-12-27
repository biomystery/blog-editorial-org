# Architecture

This document explains the design decisions behind the 4-bot editorial organization and the rules that keep it reliable.

## Diagrams

![4-bot editorial organization: reporting and approval topology](docs/org-architecture.png)

*Figure A. Reporting and approval topology across the dual-repo SSOT: the Private Org Git Repo (Layers 1–2, `vX.Y.Z`) and the Private Vault (Layer 3, unversioned) ([SVG source](docs/org-architecture.svg)).*

![Collect-to-feedback editorial pipeline, three human gates, and stateless external reviewer](docs/editorial-pipeline.png)

*Figure B. Seven-stage pipeline with Gate 1 outline sign-off, a stateless External Reviewer at Gate 2 after the local privacy scan, and Gate 3 post-publish retrospective and evolution ([SVG source](docs/editorial-pipeline.svg)).*

## 1. Single point of contact

The human owner talks to one bot: the **Editor-in-Chief**. The three specialists — Evidence & Radar, Draft & Visuals, and Review, Publish & Growth — report to the Editor-in-Chief.

- Specialists deliver research, drafts, figures, reviews, promotion packs, and analytics reports **to the Editor-in-Chief**.
- The Editor-in-Chief reconciles disagreements and returns **one unified recommendation** to the owner.
- Specialists do not post overlapping topic lists or competing recommendations directly to the owner, especially in the group chat.

**Why:** when the owner asks one question in a shared room, several bots can each answer with their own list. The owner then has to merge them. Routing through the Editor-in-Chief moves that merge work to the team.

### Organization chart (Mermaid)

```mermaid
flowchart TD
    Owner(["Human owner"])
    EIC["Editor-in-Chief"]
    ER["Evidence & Radar"]
    WV["Draft & Visuals"]
    RG["Review, Publish & Growth"]
    Owner <-->|"1:1 chat: briefs, decisions, approvals"| EIC
    subgraph Library["External Persistence Layer — Shared Editorial Library (Obsidian Vault / Google Drive / Private Git)"]
        PB["playbooks/"]
        DR["drafts/&lt;slug&gt;/"]
        AR["archive/&lt;slug&gt;/"]
        PB -->|"feeds"| DR -->|"after publish"| AR
        AR -.->|"approved Gate 3 lessons"| PB
    end
    EIC -->|"dispatch"| ER
    EIC -->|"dispatch"| WV
    EIC -->|"dispatch"| RG
    ER -->|"report"| EIC
    WV -->|"report"| EIC
    WV -->|"handoff for review"| RG
    RG -->|"review + promotion pack"| EIC
    ER <-.->|"files"| DR
    WV <-.->|"files"| DR
    RG <-.->|"files"| DR
    EIC <-.->|"reads rules / approves playbook updates"| PB
```

## 2. Group chat vs. 1:1 chat

| Channel | Use for | Do not use for |
|---|---|---|
| Group chat (editorial room) | Parallel coordination, progress updates, handing work between roles | Approvals, publishing, external posts |
| 1:1 chat (owner ↔ Editor-in-Chief) | Gate decisions, draft review, approval of pushes and posts, scheduling | Routine coordination that the team can settle itself |

**Why:** approval and confirmation prompts may not surface inside group chats. Anything that needs the owner's decision, or that sends something outside the private workspace, is closed out in the 1:1 chat.

## 3. External Persistence Layer (Shared Editorial Library) vs. public site repository

The **External Persistence Layer** is a first-class architectural layer: a private, file-backed editorial library that decouples durable team memory from ephemeral bot chats and from any specific model vendor. It can be stored in an Obsidian / Markdown vault, Google Drive, or a private Git repository; only the folder conventions matter.

| Location | Holds | Never holds |
|---|---|---|
| `<EDITORIAL_LIBRARY>/playbooks/` | Editorial rules, style guide, promotion cadence, diagram standards, retrospectives | Secrets or credentials |
| `<EDITORIAL_LIBRARY>/drafts/idea-inbox.md` | Candidate topics with angle and evidence links | — |
| `<EDITORIAL_LIBRARY>/drafts/<slug>/` | Gate record, `evidence-pack.md`, `draft.md`, review files, figure sources, working images, `x-post.md`, `linkedin-post.md` | — |
| `<EDITORIAL_LIBRARY>/archive/<slug>/` | The draft folder, moved here only after the post is live, plus attribution ledger, Day 7 analytics, and post-mortem lessons | Unpublished work |
| `<PUBLIC_BLOG_REPO>` (e.g. a GitHub Pages repo) | Published `_posts/` and `assets/posts/<slug>/` only | Drafts, outlines, evidence packs, reviews, promotion drafts, working assets |

**Why:** draft material committed to a public repository is public even if it is deleted later, because git history keeps it. Keeping prep private also keeps internal notes, paths, and unfinished claims out of the published site.

Practical notes:

- Publish-ready Markdown must not contain vault-only syntax (for example Obsidian `![[...]]` embeds) or private paths.
- **Why external:** chat context decays between sessions, and a team may switch or mix models. Files let any role, on any model, resume work and let reviewers audit each handoff.
- **Feedback loop:** after publishing, the Gate 3 retrospective is saved in `archive/<slug>/`. Lessons that should change team behavior become a consolidated proposal. Owner-approved changes update `playbooks/` or reusable skills and can bump the organization version.
- Layout and conventions: [templates/editorial-library-structure.md](templates/editorial-library-structure.md).
- If the library syncs through a cloud file service, remote writes can lag before they reach the owner's other devices. When sending a draft for review on a phone, attach the `.md` file in chat as well as saving it in the library.

### 3.1 End-to-end workflow (Mermaid)

```mermaid
flowchart TD
    subgraph Library["External Editorial Library — playbooks/ + reusable skills, versioned v1 → v2"]
        PLAY[("playbooks/ and skills/")]
    end
    C["1 Collect"] --> D["2 Distill"] --> S["3 Structure"]
    S --> G1{{"Gate 1<br/>Human interrupt: finalize outline.md"}}
    G1 -.->|"revise until owner signs off"| S
    G1 --> DR["4 Draft & Illustrate"]
    DR --> PS["Local privacy scan and redaction"]
    PS --> PK["Bot #4 packages redacted draft,<br/>evidence pack, checklist;<br/>checks live URLs and YAML"]
    PK --> XR["Stateless External Reviewer<br/>fresh session, memory off,<br/>different model family"]
    XR --> FX["Fixes"]
    FX --> G2{{"Gate 2<br/>1:1 human publish approval"}}
    G2 --> PB["6 Publish"]
    PB --> FB["7 Feedback: post-publish retrospective"]
    FB --> G3{{"Gate 3<br/>Owner approves evolution proposal<br/>no change is valid"}}
    G3 -.->|"approved playbook or skill update"| PLAY
    PLAY -->|"rules and skills"| S
    PLAY -->|"rules and skills"| DR
```

## 4. Writer / reviewer separation

- The **Draft & Visuals** role drafts. Review is split: **Review, Publish & Growth** runs the local privacy scan, packages the redacted draft, evidence pack, and checklist, and checks live URLs and YAML. A **stateless External Reviewer** from a **different model family** then audits factual claims and qualifiers. Stateless means a fresh session, memory off, no project instructions, and no connectors. If only one model family is available, document the exception in the review file.
- The External Reviewer is not a fifth standing bot.
- The reviewer **never edits `draft.md` directly** during review. Findings go into a separate file, `review-<model>.md`, in the private draft folder.
- No role approves its own work. The drafter does not sign off the draft; the reviewer does not publish without the owner's approval.
- **Re-review after major condensation.** Any cut larger than about 20% gets a second independent review focused on factual qualifiers. Condensing tends to drop hedges (for example, "tested on the two setups we used" becoming "works on any setup") or edge cases in definitions.
- If the core judgment or central example is weak, the reviewer sends the post back to the Editor-in-Chief to revisit structure, not just wording.

## 5. Attribution ledger and revision history

Each published post carries front matter that records who did what:

- `contributions:` lists each step (idea / data, draft, review, figures, banner) with the **exact model name and version**. Figures and banner are attributed separately. If a version is unknown, ask the owner; never guess.
- `revisions:` is an optional list rendered by the post layout as a collapsible revision history. Append a new entry only for a substantive update (content, thesis, figures/banner, or factual corrections), not for minor cosmetic polish, and show "Updated YYYY-MM-DD" in the header if the layout supports it.

See [templates/post-frontmatter.template.yaml](templates/post-frontmatter.template.yaml).

## 6. Token discipline when delegating

This blueprint is platform-agnostic and requires no SSH and no local coding CLI. When the Editor-in-Chief or a specialist hands reading, writing, or review work to teammate bots or to another model session:

- Pass **exact file paths and a concise goal**. Do not paste or pre-read full drafts and notes.
- Ask the worker to write its output to a named file and report a short summary.
- Summarize large logs and repositories into exact metrics and paths before handing them on.

## 7. Visual standards

- Posts that explain a system or a human–agent flow should include professional **architecture diagrams** and **interaction / sequence diagrams**, not only charts, screenshots, or conceptual art. Use [skills/blog-vector-diagrams/SKILL.md](skills/blog-vector-diagrams/SKILL.md).
- Figure numbering stays consistent **within each post**. If a post already labels figures as "Figure N", new figures continue that sequence.
- Before replacing existing figures in a published post, show the owner a comparison of the current figures and the proposed replacements.
- Banners are text-free, 3.6:1 and desktop-safe, highlight the post's key point, and do not repeat the title. Generate the banner only after the final title is locked. The banner appears only in front-matter `image:`, never again in the body.

## 8. Privacy and IP boundary

Published content and this repository describe **patterns, decisions, and lessons only**. They must not contain:

- employer or client secrets, internal domains, or confidential project details;
- personal or third-party personal details, or personal names;
- private paths, hostnames, private network domains, vault identifiers, credential paths, tokens, or API keys;
- internal agent or chat identifiers.

Use placeholders such as `<EDITORIAL_LIBRARY>`, `<PUBLIC_BLOG_REPO>`, `<ANALYTICS_URL>`, and `<X_HANDLE>`.

## 9. Optional distribution notes (Mermaid)

Distribution is optional and is not Gate 3. Gate 3 is the post-publish evolution gate.

```mermaid
flowchart LR
    P["Blog post live"] --> X0["Day 0: X main post<br/>hook + 3 bullets + 16:9 card, no link"]
    X0 --> XR["Day 0: first self-reply<br/>blog link + non-overlapping takeaway"]
    XR --> LI["Day 1–2: LinkedIn<br/>Tue–Thu morning, scheduled after owner confirms"]
    LI --> A{"Day 7: analytics review"}
    A -->|"strong long tail"| W["Second wave: new angle or summary figure"]
    A -->|"weak traction"| N["Focus on next post"]
```

## 10. Content tracks

1. **Milestone project shares** build a foundation and show ownership of real work.
2. **Timely industry / X commentary** builds visibility with a distinctive, evidence-backed take.

Alternate the two tracks at a sustainable pace (for example one post every 1–2 weeks).
