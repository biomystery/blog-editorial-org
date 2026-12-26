# Changelog

Organization versions describe the editorial blueprint itself: gates, roles, playbooks, and reusable skills. They are separate from a single post's front-matter `revisions:`.

## v2.0 — 2026-12-25

Formalized 3-gate editorial organization blueprint.

- Single-line reporting: the owner works with the Editor-in-Chief; specialists report up and do not send overlapping recommendations.
- Decoupled external library and reusable skills: durable memory lives in `playbooks/`, `drafts/`, and `archive/`, and repeatable procedures live in the skills / toolbox, including `skills/blog-vector-diagrams/`.
- Hard Gate 1: human interrupt and explicit `outline.md` sign-off before drafting.
- Privacy-first Gate 2: local privacy scan and redaction, then Bot #4 packaging and URL / YAML checks, then a stateless External Reviewer (fresh session, memory off, no project instructions or connectors, different model family), then fixes, then 1:1 publish approval.
- Gate 3 is the post-publish evolution gate: the Editor-in-Chief leads a team retrospective, brings one consolidated proposal, and writes approved playbook or skill changes only after human approval. "No change" is a valid outcome.
- Platform-agnostic operation: no SSH and no local coding CLI are required. Cross-model review can be done by pasting the redacted materials into a fresh chat window of a different model family.

## v1.0 — 2026-12-24

Initial 4-bot baseline, including the first post-publish retrospective.

- Four roles: Editor-in-Chief, Evidence & Radar, Draft & Visuals, and Review, Publish & Growth.
- Private working files kept apart from the public blog repository.
- First post-publish retrospective after the initial published post, used as the baseline for later rule changes.

The `v1.0` baseline is recorded here. The repository tag for the formalized blueprint is `v2.0`.

## Version-bump criteria

| Change | Version |
|---|---|
| Structural change to a gate, a role, the reporting line, or the pipeline | Major bump, for example `v1.0` → `v2.0` |
| Approved playbook addition or pruning, or a reusable skill change, that changes how the team works but keeps the same structure | Minor bump, for example `v2.0` → `v2.1` |
| Typo fixes and wording clarifications that do not change behavior | No version bump |

A version bump happens only after the owner approves the Gate 3 proposal, or after the owner approves an equivalent blueprint change. Record the new version in this file.
