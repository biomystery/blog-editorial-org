# Workflow 02 — Pre-publish Checklist (Gate 2)

**Owner:** Review, Publish & Growth packages the review. A **stateless External Reviewer** audits factual claims and qualifiers. The human owner approves publishing.
**Rule:** block publishing until every item passes. Gate 2 order is mandatory. See [gates-and-approvals.md](gates-and-approvals.md).

This blueprint is platform-agnostic and requires no SSH and no local coding CLI. Paste the locally redacted draft, the evidence pack, and this checklist into a fresh, memory-off chat window of a different model family.

## Required order

1. **Local privacy scan and redaction first.** Scan `draft.md`, figures, and `evidence-pack.md` before any external model sees them. Redact private paths, hostnames, personal details, secrets, and confidential material.
2. **Bot #4 packages** the redacted draft, the evidence pack, and this checklist, and runs live URL validation and YAML validation.
3. **Dispatch to a stateless External Reviewer:** fresh session, memory off, no project instructions, no connectors, different model family. It receives only those three packaged items and audits factual claims and qualifiers.
4. **Fixes.** Record findings in `review-<model>.md`. Do not edit `draft.md` directly during review.
5. **1:1 human publish approval.**

## Pre-review hard gates

Run these before the draft is packaged for review. Any failure blocks the handoff to Gate 2.

- [ ] **Canonical Facts anchor table.** `notes/evidence-pack.md` starts with a 5–8 row Canonical Facts anchor table. Every number, version, date, and fact in the draft, figures, and promotion copy is checked against this single reference.
- [ ] **Full visual asset sync and QC.** After any change to the core architecture or terminology, re-render every affected PNG, its editable `.svg` source, and `x-promo-card.png` before review. Inspect each image visually and confirm: zero edge crossings, zero text overflow, zero redline terms, strictly ascending Figure numbering, and English-only role names in the public `contributions:`.
- [ ] **Controlled tags and working layout.** Tags follow the controlled tag list in section 3 below. Each post's private working folder uses the three-subfolder layout: `assets/` (figure sources and working images), `notes/` (gate record, evidence pack, working drafts, reviews, specs, post-mortem). Only `outline.md` and `publish-ready.md` sit at the folder root, and `promo/` (promotion drafts such as `x-post.md` and `linkedin-post.md`).

## Reviewer independence

- [ ] Local privacy scan and redaction happened **before** the external review.
- [ ] The External Reviewer ran in a fresh session, with memory off, and with no project instructions or connectors.
- [ ] The reviewer model is from a **different model family** than the drafting model. If only one model family is available, the exception is documented in the review file.
- [ ] Review findings are in a separate `review-<model>.md` file.
- [ ] If the draft was condensed by more than about 20%, a fresh independent review checked factual qualifiers and definitions.

## 1. Technical accuracy and parity

- [ ] Claims about code, configuration, or behavior match the actual repository or system.
- [ ] Repository tests pass where applicable.
- [ ] If a public project README is referenced, its claims match the post with no drift.
- [ ] Numbers in the text match the evidence pack.
- [ ] Qualifiers were not strengthened beyond the evidence (for example, a limited test becoming a universal claim).

## 2. Links and facts

- [ ] Every external URL was opened and returns a live page. Bot #4 does this before dispatch.
- [ ] No fabricated statistics, quotes, or sources.
- [ ] First-hand experience is clearly separated from external reports.

## 3. Figures, tables, and formatting

- [ ] Figures and tables match the body text and numbers.
- [ ] Every figure and table is referenced in the main text with a concise, academic-paper-style inline citation (for example `(Figure 1)`, `in Table 1`, or `as shown in Figure 2`), placed inside an existing sentence with no extra filler or introductory sentence, in order of appearance.
- [ ] Figure numbering is consistent within the post.
- [ ] Architecture / sequence diagrams are present where the post explains a system or human–agent flow.
- [ ] No leftover vault syntax (for example Obsidian `![[...]]` embeds) or private paths.
- [ ] The banner appears only in front-matter `image:`, is text-free and 3.6:1, is immediately self-explanatory with tight, balanced margins (no excessive empty border), does not repeat the title, and is not repeated in the body.
- [ ] Captions and disclosures use the site's explicit caption style (for example `{:.note}`).
- [ ] Table captions sit below their tables.
- [ ] Copyable prompts and commands are in fenced code blocks.
- [ ] `permalink` matches the title slug.
- [ ] The post `date` matches the actual publish date.
- [ ] The title states the post's actual point and is not built from a small incidental remark.
- [ ] Tags come from the owner's small, fixed controlled tag list, defined in the private playbooks (for example a handful of topic pillars); at most 3 tags per post; no orphan tags outside that list; any new tag needs the owner's explicit approval. No extra categories were added.
- [ ] Front-matter YAML parses cleanly. Bot #4 checks this before dispatch.
- [ ] Body length is within the agreed budget (typically 1,200–1,600 words for project write-ups).

## 4. Disclosure and attribution

- [ ] If an agent helped build or draft the work, the post discloses it early.
- [ ] `contributions:` lists the exact model name and verified version for every contributor, with Figures and Banner attributed separately.
- [ ] No model version was guessed.

## 5. Privacy and IP (local, before external review)

- [ ] No work or client secrets, internal domains, or confidential details.
- [ ] No personal or third-party personal details, and no personal names that should stay private.
- [ ] No private paths, hostnames, private network domains, vault identifiers, tokens, or keys.
- [ ] Images contain no private information (check screenshots and diagram labels).
- [ ] The copy sent to the External Reviewer is the redacted copy.

## 6. Structure and voice

- [ ] The opening paragraph does not spoil later sections.
- [ ] Opinions, hypotheses, and tradeoffs are written in a subjective first-person voice ("I think", "in my experience", "to me").
- [ ] When the post introduces a system structure or controls such as gates, it briefly explains in the first person why the owner designed it that way.
- [ ] The core judgment opens the post and is echoed at the end.
- [ ] The post delivers the promise made to the target reader.
- [ ] If the core judgment or central example is weak, the post goes back to the Editor-in-Chief to revisit structure.

## 7. Owner approval

- [ ] The Editor-in-Chief presented the final draft and figures to the owner in the 1:1 chat (with the `.md` attached for phone review).
- [ ] The owner explicitly approved publishing.
- [ ] After approval, Review, Publish & Growth (dispatched by the Editor-in-Chief) executes the publish.
