# Editorial Library Structure (External Persistence Layer)

The **External Persistence Layer** is a shared editorial library that holds the team's durable memory outside any bot's chat context and outside any single model vendor. It can live in an Obsidian / Markdown vault, a Google Drive folder, or a private Git repository. The folder conventions below are the same on all three.

Placeholder: `<EDITORIAL_LIBRARY>` is the root of the library. It is always **private**.

## Folder layout

```text
<EDITORIAL_LIBRARY>/
├── playbooks/
│   ├── editorial-rules.md          Gates, review rules, formatting rules, privacy boundary
│   ├── style-guide.md              Voice, length targets, tables, captions, code blocks
│   ├── promotion-cadence.md        Day 0 X → Day 1–2 LinkedIn → Day 7 analytics
│   ├── diagram-standards.md        Site palette, 2x rendering, visual QC, figure numbering
│   └── retrospectives/
│       └── YYYY-MM-DD-<topic>.md   What failed, what was fixed, which rule changed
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

## The three buckets

| Bucket | Purpose | Written by | Read by |
|---|---|---|---|
| `playbooks/` | Current rules, style, cadence, and retrospectives that turn failures into rules | Editor-in-Chief, after the owner approves a rule change | All roles, at the start of each post |
| `drafts/` | Idea inbox (`drafts/idea-inbox.md`) and everything in progress for each post | Evidence & Radar, Draft & Visuals, Review, Publish & Growth | The next role in the pipeline; the owner during review |
| `archive/` | Final record of each published post, its promotion, attribution, analytics, and lessons | Review, Publish & Growth, after publishing | Future posts; retrospectives |

## Conventions

1. **Files are the handoff.** Roles pass file paths, not pasted drafts. Any role, on any model, can resume from the files.
2. **One folder per post.** Use the same `<slug>` in `drafts/`, `archive/`, and the public site's `assets/posts/<slug>/`.
3. **Move, don't copy, after publishing.** Move `drafts/<slug>/` to `archive/<slug>/` only after the post is verified live. Then prune one-off intermediate files.
4. **Reviews stay separate.** Reviewers write `review-<model>.md` and never edit `draft.md` directly.
5. **Close the loop.** Day 7 analytics and post-mortems go into `archive/<slug>/`. Lessons that should change how the team works become a retrospective in `playbooks/retrospectives/` and, if approved by the owner, an update to the relevant playbook.
6. **Keep the public repository separate.** `<PUBLIC_BLOG_REPO>` receives only published posts and their assets. Nothing from the library is committed there.
7. **Privacy.** Store no secrets, tokens, or credentials in the library. Keep personal, employer, or client details out of anything that will be published, and use generic placeholders in shared templates.
8. **Sync caveat.** If the storage backend syncs through a cloud service, remote writes can lag before they appear on other devices. When sending a draft for review on a phone, attach the `.md` file in chat as well.

## Why an external layer

- **Chat context is temporary.** Decisions, evidence, and review findings survive only if they are written down.
- **Models and vendors change.** A file-backed library lets the team switch or mix models without losing history.
- **Handoffs become auditable.** Each step leaves a file that the next role and the reviewer can check.
- **Lessons compound.** Retrospectives turn one-off failures into playbook rules that every later post follows.
