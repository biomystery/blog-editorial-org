# Compounding Artifacts & Versioned Maintenance

Chats expire and underlying models change. Keeping state outside chat prevents silent drift only when every artifact has **one writable Single Source of Truth (SSOT)** and every downstream copy is strictly one-way.

This note describes how the editorial blueprint separates storage, versions compounding rules, and deploys approved changes. It is a generic template. Replace the store names with your own locations; do not commit private paths into this repository.

![Compounding artifacts and versioned maintenance: source-of-truth stores, Gate 3 exact-diff approval, and one-way targets](artifacts-maintenance.png)

*Edit only in the source of truth, evolve through Gate 3 exact-diff approval, and project strictly one-way to runtime and public targets.*

## Dual-repo separation

Compounding assets live in a dedicated **Private Org Git Repo**. The **Private Vault** holds per-post working files only. Runtime and public copies are projections, never sources.

| Store | Role | Holds | Versioned by |
|---|---|---|---|
| **Private Org Git Repo** | SSOT for Layer 1 and Layer 2 | `roles/`, `workflow/`, `playbooks/`, `skills/`, `CHANGELOG.md` | Git commits, `vX.Y.Z` tags, and `CHANGELOG.md` |
| **Private Vault** | SSOT for Layer 3, plus a pointer | `drafts/<slug>/`, `archive/<slug>/`, and a pointer link to the Org Repo | Not versioned by the org tag; each post pins its org `vX.Y.Z` at Collect |
| **Runtime (Outside Git)** | One-way runtime projection | Live bot profiles (from `roles/`) and the skills store (from `skills/`) | Synced only from a tagged Org Repo checkout |
| **Public Blog Repo** | One-way publish target | Published posts and figures, via Gate 2 | Site history; authoritative after publish |
| **Public Blueprint Repo** | One-way sanitized export | Allowlist-only sanitized Layer 1 and Layer 2 template | Generated from milestone tags; zero private Git history |

Rules:

1. The Private Org Git Repo is never made public. It holds the real role prompts, personal playbooks, skills, and changelog.
2. The blueprint repository receives **allowlist-only** file exports from a milestone tag, after a privacy scan and owner approval.
3. Exports copy file contents only. **Zero private Git history** is copied into the blueprint.
4. The blueprint is never hand-edited as a source and never read back upstream. An accepted external suggestion enters the Private Org Git Repo only through owner exact-diff approval.

## Three-layer SSOT

Layers follow the split **code / config / data**:

- **Layer 1 = code** (`roles/` and `workflow/`): the org skeleton — roles, reporting line, gates, and hard prohibitions. Changes rarely.
- **Layer 2 = config and toolbox** (`playbooks/` and `skills/`): compounding standards, checklists, and callable skills. Changes through Gate 3.
- **Layer 3 = data** (`drafts/` → `archive/`): per-post working files. Changes every post and never mutates the org directly.

| Layer | Artifacts | SSOT (only writable copy) | Downstream targets | Version bump |
|---|---|---|---|---|
| Layer 1 | `roles/`, `workflow/` | Private Org Git Repo | Runtime live bot profiles | **Major** (`vX.0.0`) |
| Layer 2 | `playbooks/`, `skills/` | Private Org Git Repo | Tagged checkout of `playbooks/`; runtime skills store | **Minor** (`vX.Y.0`) |
| Fixes and typos | Non-behavioral wording fixes in Layer 1 or Layer 2 | Private Org Git Repo | Same as the modified layer | **Patch** (`vX.Y.Z`) |
| Layer 3 | `drafts/<slug>/` → `archive/<slug>/` | Private Vault | Bots during the post; Public Blog Repo via Gate 2 | Unversioned; pins org `vX.Y.Z` at Collect |

Anti-duplication:

- Layer 1 role prompts tell bots to read `playbooks/` at the post's pinned org tag. They do not embed Layer 2 rules inline.
- Per-post lessons stay in the Private Vault (`post-mortem.md`). Only approved, generalized rules enter the Private Org Git Repo through Gate 3.
- Git tags plus `CHANGELOG.md` are the sole version record. Do not add a separate `VERSION` file or duplicate version strings in the vault pointer.
- At **Collect**, each post records the active org tag (for example `org_version: v2.0.0`). Bots keep reading `playbooks/` and `skills/` against that pinned tag until publication.

## `vX.Y.Z` tags and `CHANGELOG.md`

All Layer 1 and Layer 2 changes share one three-part semantic version, tagged on the Private Org Git Repo and logged in `CHANGELOG.md`:

| Change | Bump |
|---|---|
| Structural change to Layer 1 (`roles/` and `workflow/`): role boundaries, reporting line, gates, or hard prohibitions | **Major** (`X`) |
| Layer 2 change (`playbooks/` and `skills/`): adding, updating, or pruning a rule or skill | **Minor** (`Y`) |
| Fixes and typos that do not change behavior | **Patch** (`Z`) |

Use one commit per approved rule or skill change, so a single rule that adds friction can be reverted without collateral edits.

Earlier changelog entries in this blueprint may use two-part labels such as `v1.0` and `v2.0`. New releases use the three-part `vX.Y.Z` form.

### Rollback

Rollback follows `git revert → new tag → redeploy`. History is never rewritten.

1. Inspect the change with `git diff <old-tag> <new-tag>`.
2. Run `git revert <commit>` in the Private Org Git Repo.
3. Update `CHANGELOG.md` and create a **new** tag, using the bump class of the layer that was reverted.
4. Run the one-way deploy and read-back verification to Runtime (Outside Git).

Git-level revert is mechanical. Rehearse runtime rollback once on a trivial change before treating end-to-end rollback as proven.

## Gate 3 exact-diff approval

Gate 3 runs once per published post. Urgent Layer 1 changes can use an out-of-cycle approval path with the same exact-diff rule.

1. **Post-publish retro.** Using post lessons from the Private Vault, the Editor-in-Chief convenes the specialists and drafts one consolidated proposal. **"No change"** is a valid exit.
2. **Human approves the exact diff.** Proposed edits are staged so the owner reviews the **exact Git diff** in 1:1 chat, not only a chat summary.
3. **Commit and tag `vX.Y.Z`.** Approved changes merge into the Private Org Git Repo, `CHANGELOG.md` is updated, and the release is tagged `vX.Y.Z`.
4. **One-way deploy and verify.** From a clean checkout of tag `vX.Y.Z`, deploy managed role fields to live bot profiles and sync managed skills to the skills store.

## One-way runtime deploy and rollback

- Declare which profile fields and skill names are org-managed. Leave unrelated platform settings and non-org skills untouched.
- After every deploy, read back every managed item and compare it with tag `vX.Y.Z`. Do not rely on a bot saying the deploy succeeded. Log one line: `deployed tag · date · verified yes/no`.
- If verification fails, redeploy the previous verified tag and mark the new tag as not deployed.
- Before pinning a new post's `vX.Y.Z` at Collect, check that runtime profiles, managed skills, and the `playbooks/` checkout match the latest verified tag. Unresolved drift blocks the next post.
- A direct edit in a platform UI is unapproved drift. Log it, then either back-port it through owner diff approval or revert it before the next post begins.

Nothing in Runtime (Outside Git), the Public Blog Repo, or the blueprint repository flows back upstream as a rule source.

## Anti-drift invariants

1. Bots may propose diffs. Only owner-approved diffs are committed, tagged, and deployed.
2. Every artifact has one writable SSOT. The Private Vault holds no copies of playbooks or skills.
3. Runtime and public targets are strictly one-way projections.
4. An in-progress post stays locked to the `vX.Y.Z` tag recorded at Collect.
5. Blueprint exports are allowlist-only snapshots and carry zero private Git history.
