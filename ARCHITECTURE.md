# Architecture

This document explains the design decisions behind the 4-bot editorial organization and the rules that keep it reliable.

## Diagrams

![4-bot editorial organization: reporting and approval topology](docs/org-architecture.png)

*Figure A. Reporting and approval topology, including the External Persistence Layer ([SVG source](docs/org-architecture.svg)).*

![Collect-to-feedback editorial pipeline and trust boundaries](docs/editorial-workflow.png)

*Figure B. Standard editorial workflow with human gates, the External Persistence Layer and its lessons loop, and the private / public boundary ([SVG source](docs/editorial-workflow.svg)).*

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
        AR -.->|"lessons & Day 7 findings"| PB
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
- **Feedback loop:** Day 7 analytics and post-mortems are saved in `archive/<slug>/`. Lessons that should change team behavior become retrospectives, and owner-approved changes update `playbooks/`.
- Layout and conventions: [templates/editorial-library-structure.md](templates/editorial-library-structure.md).
- If the library syncs through a cloud file service, writes made over SSH can lag before they reach the owner's other devices. When sending a draft for review on a phone, attach the `.md` file in chat as well as saving it in the vault.

### 3.1 End-to-end workflow (Mermaid)

```mermaid
flowchart TD
    PLAY[("playbooks/")]
    subgraph Private["External Persistence Layer: &lt;EDITORIAL_LIBRARY&gt;/drafts/&lt;slug&gt;/"]
        C["1 Collect"] --> D["2 Distill"] --> S["3 Structure<br/>reader + promise, outline backed by evidence pack"]
        S --> G1{{"Human gate 1<br/>Human interrupt: finalize outline.md"}}
        G1 -.->|"revise outline until owner agrees"| S
        G1 --> DR["4 Draft & Illustrate"] --> RV["5 Independent cross-model review"]
        RV -.->|"revise"| DR
        RV -.->|"rethink structure"| S
    end
    RV --> G2{{"Human gate 2<br/>Pre-publish approval (1:1)"}}
    subgraph Public["Public site repo and external channels"]
        PB["6 Publish to blog<br/>executed by Review, Publish & Growth"] --> G3{{"Human gate 3<br/>Promotion approval (per post)"}}
        G3 --> PR["X (Day 0) + LinkedIn (Day 1–2)"] --> FB["7 Feedback (Day 7 analytics)"]
    end
    G2 --> PB
    FB -.->|"next cycle"| C
    ARCV[("archive/&lt;slug&gt;/")]
    PLAY -->|"rules"| S
    PLAY -->|"rules"| RV
    PB -.->|"move to archive after publish"| ARCV
    FB -.->|"Day 7 findings & post-mortem"| PLAY
```

## 4. Writer / reviewer separation

- The **Draft & Visuals** role drafts. The **Review, Publish & Growth** role reviews, using a model from a **different model family** than the drafter. If only one model family is available, document the exception in the review file.
- The reviewer **never edits `draft.md` directly** during review. Findings go into a separate file, `review-<model>.md`, in the private draft folder.
- No role approves its own work. The drafter does not sign off the draft; the reviewer does not publish without the owner's approval.
- **Re-review after major condensation.** Any cut larger than about 20% gets a second independent review focused on factual qualifiers. Condensing tends to drop hedges (for example, "tested on the two setups we used" becoming "works on any setup") or edge cases in definitions.
- If the core judgment or central example is weak, the reviewer sends the post back to the Editor-in-Chief to revisit structure, not just wording.

## 5. Attribution ledger and revision history

Each published post carries front matter that records who did what:

- `contributions:` lists each step (idea / data, draft, review, figures, banner) with the **exact model name and version**. Figures and banner are attributed separately. If a version is unknown, ask the owner; never guess.
- `revisions:` is an optional list rendered by the post layout as a collapsible revision history. Append a new entry whenever a published post is updated, and show "Updated YYYY-MM-DD" in the header if the layout supports it.

See [templates/post-frontmatter.template.yaml](templates/post-frontmatter.template.yaml).

## 6. Token discipline when delegating

When the Editor-in-Chief or a specialist hands reading, writing, or review work to remote coding CLIs on `<REMOTE_WORKSTATION>` (for example Claude Code, Codex, or Antigravity) or to teammate bots:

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
- private paths, hostnames, private network domains, vault identifiers, SSH key paths, tokens, or API keys;
- internal agent or chat identifiers.

Use placeholders such as `<EDITORIAL_LIBRARY>`, `<PUBLIC_BLOG_REPO>`, `<REMOTE_WORKSTATION>`, `<ANALYTICS_URL>`, and `<X_HANDLE>`.

## 9. Promotion flow (Mermaid)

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
