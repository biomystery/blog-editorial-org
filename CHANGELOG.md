# Changelog

Organization versions describe the editorial blueprint itself: gates, roles, playbooks, and reusable skills. They are separate from a single post's front-matter `revisions:`.

New releases use three-part `vX.Y.Z` tags. The earlier entries below were first recorded with two-part labels; `v1.0` corresponds to `v1.0.0`, and `v2.0` corresponds to `v2.0.0`.

## v2.2.0 — 2026-12-27

Minor release: Layer 2 writing, visual, metadata, and promotion rules consolidated, and layout drift fixed. Approved by the owner.

- Pointed Layer 2 references to the private org repo's `playbooks/`; the public blueprint stays a sanitized export.
- Added the inline citation rule: every figure and table is referenced in the main text with a concise academic-paper-style citation (`(Figure 1)`, `in Table 1`, `as shown in Figure 2`) inside an existing sentence, with no filler introductory sentences.
- Added voice and framing rules: first-person subjective voice for opinions, hypotheses, and tradeoffs; first-person design rationale when introducing structures or gates; no titles built from incidental remarks.
- Added metadata checks: post date matches the actual publish date; the opening paragraph does not spoil later sections; banner is self-explanatory with tight, balanced margins.
- Limited `revisions:` entries to substantive updates.
- Added promotion rules: X builder-angle opening with what was built and the real motivation; generic `vX.Y.Z` labels on shareable promo diagrams; curated LinkedIn posts with a natural governance / production-engineering bridge.
- Clarified Gate 1: research-article outline reviewed section by section; no drafting or revising while the outline is unsettled.
- Fixed layout drift: three-subfolder per-post layout (`assets/`, `notes/`, `promo/`) with only `outline.md` and `publish-ready.md` at the root; gate record in `notes/gate.md`; Canonical Facts anchor table added to the evidence-pack template.
- Unified version labels on the three-part `vX.Y.Z` scheme and updated the README version to `v2.2.0`.
- Replaced `docs/promo-card.svg` with the SVG source of the approved v3 promo card (renders pixel-identical to `docs/promo-card.png`).

## v2.1.0 — 2026-12-26

Minor release: Layer 2 checklist update and figure caption alignment, approved after the post-publish Gate 3 retrospective.

- Added three pre-review hard gates to [workflow/02-pre-publish-checklist.md](workflow/02-pre-publish-checklist.md): a 5–8 row Canonical Facts anchor table at the top of `notes/evidence-pack.md`; full visual asset sync and QC after any core architecture or terminology change (re-render affected PNGs, editable `.svg` sources, and `x-promo-card.png`, then visually verify zero edge crossings, zero text overflow, zero redline terms, strictly ascending Figure numbering, and English-only role names in public `contributions:`); and a controlled tag list (at most 3 tags per post, no orphan tags) together with the three-subfolder per-post working layout (`assets/`, `notes/`, `promo/`).
- Aligned the Figure 1 and Figure 2 captions in [README.md](README.md) and [ARCHITECTURE.md](ARCHITECTURE.md) with the updated diagrams: dual-repo SSOT (Private Org Git Repo for Layers 1–2, Private Vault for Layer 3) and `vX.Y.Z` tags with Gate 3 exact-diff approval and one-way deploy.

## v2.0.0 — 2026-12-25

Formalized 3-gate editorial organization blueprint.

- Single-line reporting: the owner works with the Editor-in-Chief; specialists report up and do not send overlapping recommendations.
- Decoupled external library and reusable skills: durable memory lives in `playbooks/`, `drafts/`, and `archive/`, and repeatable procedures live in the skills / toolbox, including `skills/blog-vector-diagrams/`.
- Hard Gate 1: human interrupt and explicit `outline.md` sign-off before drafting.
- Privacy-first Gate 2: local privacy scan and redaction, then Bot #4 packaging and URL / YAML checks, then a stateless External Reviewer (fresh session, memory off, no project instructions or connectors, different model family), then fixes, then 1:1 publish approval.
- Gate 3 is the post-publish evolution gate: the Editor-in-Chief leads a team retrospective, brings one consolidated proposal, and writes approved playbook or skill changes only after human approval. "No change" is a valid outcome.
- Platform-agnostic operation: no SSH and no local coding CLI are required. Cross-model review can be done by pasting the redacted materials into a fresh chat window of a different model family.

Documentation update — 2026-12-26 (no new version tag):

- Added [Compounding Artifacts & Versioned Maintenance](docs/maintenance.md): dual-repo separation (Private Org Git Repo for Layer 1 and Layer 2, Private Vault for unversioned Layer 3), the three-layer SSOT, `vX.Y.Z` tags plus this changelog, Gate 3 exact-diff approval, and one-way runtime deploy with rollback.
- Added the maintenance diagram [docs/artifacts-maintenance.png](docs/artifacts-maintenance.png).
- Aligned Figure 1 ([docs/org-architecture.png](docs/org-architecture.png)) and Figure 2 ([docs/editorial-pipeline.png](docs/editorial-pipeline.png), also kept under the previous filename `docs/editorial-workflow.png`) with the same model: Private Org Git Repo and Private Vault, Layer 1–3, `vX.Y.Z` pinning at Collect, Gate 3 exact-diff approval, and one-way deploy. Their SVG sources were updated to match.

## v1.0.0 — 2026-12-24

Initial 4-bot baseline, including the first post-publish retrospective.

- Four roles: Editor-in-Chief, Evidence & Radar, Draft & Visuals, and Review, Publish & Growth.
- Private working files kept apart from the public blog repository.
- First post-publish retrospective after the initial published post, used as the baseline for later rule changes.

The `v1.0.0` baseline is recorded here. The repository tag for the formalized blueprint is `v2.0` (equivalent to `v2.0.0`).

## Version-bump criteria

| Change | Version |
|---|---|
| Major (`X`): structural change to Layer 1 (`roles/` and `workflow/`), such as role boundaries, the reporting line, gates, or hard prohibitions | For example `v1.0.0` → `v2.0.0` |
| Minor (`Y`): Layer 2 change (`playbooks/` and `skills/`), such as adding, updating, or pruning a rule or skill | For example `v2.0.0` → `v2.1.0` |
| Patch (`Z`): fixes and typos | For example `v2.0.0` → `v2.0.1` |

A version bump happens only after the owner approves the Gate 3 proposal, or after the owner approves an equivalent blueprint change. Record the new version in this file.
