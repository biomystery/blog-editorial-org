# Workflow 02 — Pre-publish Checklist

**Owner:** Reviewer & Growth (independent, cross-model).
**Rule:** block publishing until every item passes. Record findings in `review-<model>.md`; never edit `draft.md` directly during review.

## Reviewer independence

- [ ] The reviewer model is different from the drafting model (ideally a different model family).
- [ ] Review findings are in a separate `review-<model>.md` file.
- [ ] If the draft was condensed by more than about 20%, a fresh independent review checked factual qualifiers and definitions.

## 1. Technical accuracy and parity

- [ ] Claims about code, configuration, or behavior match the actual repository or system.
- [ ] Repository tests pass where applicable.
- [ ] If a public project README is referenced, its claims match the post with no drift.
- [ ] Numbers in the text match the evidence pack.

## 2. Links and facts

- [ ] Every external URL was opened and returns a live page.
- [ ] No fabricated statistics, quotes, or sources.
- [ ] First-hand experience is clearly separated from external reports.

## 3. Figures, tables, and formatting

- [ ] Figures and tables match the body text and numbers.
- [ ] Figure numbering is consistent within the post.
- [ ] Architecture / sequence diagrams are present where the post explains a system or human–agent flow.
- [ ] No leftover vault syntax (for example Obsidian `![[...]]` embeds) or private paths.
- [ ] The banner appears only in front-matter `image:`, is text-free and 3.6:1, and is not repeated in the body.
- [ ] Captions and disclosures use the site's explicit caption style (for example `{:.note}`).
- [ ] Table captions sit below their tables.
- [ ] Copyable prompts and commands are in fenced code blocks.
- [ ] `permalink` matches the title slug.
- [ ] Tags come from the site's existing tags; no extra categories were added.
- [ ] Front-matter YAML parses cleanly.
- [ ] Body length is within the agreed budget (typically 1,200–1,600 words for project write-ups).

## 4. Disclosure and attribution

- [ ] If an agent helped build or draft the work, the post discloses it early.
- [ ] `contributions:` lists the exact model name and verified version for every contributor, with Figures and Banner attributed separately.
- [ ] No model version was guessed.

## 5. Privacy and IP

- [ ] No work or client secrets, internal domains, or confidential details.
- [ ] No family, student, or third-party personal details, and no personal names that should stay private.
- [ ] No private paths, hostnames, private network domains, vault identifiers, tokens, or keys.
- [ ] Images contain no private information (check screenshots and diagram labels).

## 6. Structure

- [ ] The core judgment opens the post and is echoed at the end.
- [ ] The post delivers the promise made to the target reader.
- [ ] If the core judgment or central example is weak, the post goes back to the Editor-in-Chief to revisit structure.

## 7. Owner approval

- [ ] The Editor-in-Chief presented the final draft, figures, and promotion copy to the owner in the 1:1 chat (with the `.md` attached for phone review).
- [ ] The owner explicitly approved publishing.
