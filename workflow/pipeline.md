# Pipeline

Seven stages, with three human gates. Files in `<EDITORIAL_LIBRARY>` are the handoff. Promotion is optional and sits outside the gates.

| Stage | Name | Output | Gate |
|---|---|---|---|
| 1 | Collect | Source notes, logs, and candidate material in `drafts/<slug>/` | |
| 2 | Distill | Core judgment candidates; first-hand evidence separated from external claims | |
| 3 | Structure | `notes/evidence-pack.md` and draft `outline.md` | **Gate 1** before drafting |
| 4 | Draft & Illustrate | `draft.md`, figures, banner | Starts only after Gate 1 sign-off |
| 5 | Independent Review | Local privacy scan, packaged review set, stateless external review, fixes | **Gate 2** before publish |
| 6 | Publish | Published post and assets in `<PUBLIC_BLOG_REPO>`; draft folder moved to `archive/<slug>/` | |
| 7 | Feedback | Post-publish retrospective and, if approved, playbook or skill updates | **Gate 3** |

## Gate placement

- **Gate 1** sits between Structure and Draft & Illustrate. Hard pause. The owner finalizes the core judgment, the reader and promise, and `outline.md`.
- **Gate 2** sits inside Independent Review and before Publish. Local privacy scan and redaction come first. Bot #4 then packages the redacted draft, evidence pack, and checklist and validates live URLs and YAML. A stateless External Reviewer from a different model family audits factual claims and qualifiers. Fixes follow. The owner approves publishing in the 1:1 chat.
- **Gate 3** is Stage 7, after publishing. The Editor-in-Chief leads a four-bot retrospective, brings one consolidated proposal, and writes library changes only after owner approval. "No change" is valid. Approved evolution can bump the organization version.

## Stateless External Reviewer

Drawn as an external node, not as a fifth standing bot. It is used at Gate 2, and optionally at Gate 1 for the outline. Fresh session, memory off, no project instructions or connectors, different model family.

## Library loop

`playbooks/` and reusable skills feed later posts. Gate 3 is the only path that writes retrospective lessons back into those layers, and only with owner approval.

Diagram: [../docs/editorial-pipeline.svg](../docs/editorial-pipeline.svg).
