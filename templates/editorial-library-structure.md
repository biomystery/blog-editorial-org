# Editorial Library Structure (External Persistence Layer)

The **External Persistence Layer** is a shared editorial library that holds the team's durable memory outside any bot's chat context and outside any single model vendor. The four bots are the skeleton. The rules in `playbooks/` are decoupled from those bots, so each author can tailor them to their own writing habits, the way a fitted set of clothes belongs to one person. It can live in an Obsidian / Markdown vault, a Google Drive folder, or a private Git repository. The folder conventions below are the same on all three.

Placeholder: `<EDITORIAL_LIBRARY>` is the root of the library. It is always **private**.

## Folder layout

```text
<EDITORIAL_LIBRARY>/
├── VERSION                         Organization version, for example v1.0 or v2.0
├── CHANGELOG.md                    Approved organization version history
├── playbooks/
│   ├── editorial-rules.md          Gates, review rules, formatting rules, privacy boundary
│   ├── style-guide.md              Voice, length targets, tables, captions, code blocks
│   ├── promotion-cadence.md        Optional distribution notes, not a gate
│   ├── diagram-standards.md        Site palette, 2x rendering, visual QC, figure numbering
│   └── retrospectives/
│       └── YYYY-MM-DD-<topic>.md   What failed, what was fixed, which rule changed
├── skills/
│   └── blog-vector-diagrams/       Reusable toolbox: site-matched SVG, 2x render, visual QC
├── drafts/
│   ├── idea-inbox.md               Candidate topics with angle and evidence links
│   └── <slug>/
│       ├── gate.md                 Locked core judgment, reader + promise, and outline sign-off
│       ├── outline.md              Section-by-section outline; iterated until the owner finalizes it at Gate 1
│       ├── evidence-pack.md        Verified sources and first-hand measurements
│       ├── draft.md                Current working draft
│       ├── review-<model>.md       Independent review files (one per reviewer model)
│       ├── x-post.md               X main post + first self-reply (draft)
│       ├── linkedin-post.md        LinkedIn post (draft)
│       └── assets/                 Figure sources (SVG, scripts), working images
└── archive/
    └── <slug>/
        ├── publish-ready.md        Final published copy
        ├── x-post.md               Social copy as posted
        ├── linkedin-post.md
        ├── evidence-pack.md
        ├── outline.md              Finalized outline signed off at the pre-draft gate
        ├── gate.md                 Gate record, including the outline sign-off
        ├── attribution-ledger.md   Exact model + version per step (mirrors contributions:)
        ├── revisions.md            Post-publish changes (mirrors revisions:)
        ├── day7-analytics.md       Pageviews, referrers, second-wave decision
        ├── post-mortem.md          Lessons learned
        └── assets/                 Live images and editable sources
```

## Two compounding layers

Retrospectives deposit durable material in two places:

1. **Externalized memory and decoupled `playbooks/`.** Rules, decisions, and lessons stay in files the author owns, tailored to that author's habits.
2. **Reusable skills / toolbox.** Repeated procedures, such as the vector-diagram skill, are packaged so the next post can run them again.

Organization versions (`v1.0`, `v2.0`) record approved evolution of these layers. See the blueprint [CHANGELOG.md](../CHANGELOG.md).

## The buckets

| Bucket | Purpose | Written by | Read by |
|---|---|---|---|
| `playbooks/` | Current rules, style, and retrospectives that turn failures into rules | Editor-in-Chief, after the owner approves a Gate 3 proposal | All roles, at the start of each post |
| `skills/` | Reusable skills and checklists | Editor-in-Chief, after the owner approves a Gate 3 proposal | The role that runs that procedure |
| `drafts/` | Idea inbox (`drafts/idea-inbox.md`) and everything in progress for each post | Evidence & Radar, Draft & Visuals, Review, Publish & Growth | The next role in the pipeline; the owner during review |
| `archive/` | Final record of each published post, its promotion, attribution, analytics, and lessons | Review, Publish & Growth, after publishing | Future posts; retrospectives |

## Conventions

1. **Files are the handoff.** Roles pass file paths, not pasted drafts. Any role, on any model, can resume from the files.
2. **One folder per post.** Use the same `<slug>` in `drafts/`, `archive/`, and the public site's `assets/posts/<slug>/`.
3. **Move, don't copy, after publishing.** Move `drafts/<slug>/` to `archive/<slug>/` only after the post is verified live. Then prune one-off intermediate files.
4. **Reviews stay separate.** Reviewers write `review-<model>.md` and never edit `draft.md` directly.
5. **Close the loop at Gate 3.** After publishing, the Editor-in-Chief leads a retrospective and saves `post-mortem.md` in `archive/<slug>/`. One consolidated proposal goes to the owner. "No change" is valid. Only approved playbook or skill updates are written, and an approved behavioral change can bump the organization version.
6. **Keep the public repository separate.** `<PUBLIC_BLOG_REPO>` receives only published posts and their assets. Nothing from the library is committed there.
7. **Privacy.** Store no secrets, tokens, or credentials in the library. Keep personal, employer, or client details out of anything that will be published, and use generic placeholders in shared templates.
8. **Sync caveat.** If the storage backend syncs through a cloud service, remote writes can lag before they appear on other devices. When sending a draft for review on a phone, attach the `.md` file in chat as well.

## Why an external layer

- **Chat context is temporary.** Decisions, evidence, and review findings survive only if they are written down.
- **Models and vendors change.** A file-backed library lets the team switch or mix models without losing history.
- **Handoffs become auditable.** Each step leaves a file that the next role and the reviewer can check.
- **Lessons can compound, after approval.** Retrospectives can turn one-off failures into playbook rules or reusable skills. Whether that beats a single standalone assistant is a hypothesis to test across later posts, not a result already proven.
