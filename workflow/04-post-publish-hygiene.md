# Workflow 04 — Post-publish Hygiene

**Owner:** Review, Publish & Growth, reporting to the Editor-in-Chief.


## Gate 3 — Post-publish Evolution Gate

After the post is published and the live page is verified:

1. The Editor-in-Chief leads a short retrospective with the four bots in the group chat.
2. The team asks what stalled, what review caught, and whether any lesson should become a playbook rule or a reusable skill.
3. The Editor-in-Chief writes one consolidated proposal. **"No change" is a valid outcome.**
4. The Editor-in-Chief brings that proposal to the owner in the 1:1 chat.
5. Only approved updates are written to `playbooks/` or to the skills / toolbox.
6. If the approved change meets the [version-bump criteria](../CHANGELOG.md), bump the organization version with a three-part `vX.Y.Z` tag and record it in the changelog.

Bots do not update the external library on their own.

## After the site deploy

1. **Verify the live post.**
   - [ ] The live URL returns HTTP 200.
   - [ ] The banner appears once (only from front-matter `image:`).
   - [ ] Figures, tables, captions, and code blocks render correctly on desktop and mobile.
   - [ ] The revision history and contributions sections render if present.
2. **Archive the private draft folder.** After publishing succeeded, Review, Publish & Growth moves `<EDITORIAL_LIBRARY>/drafts/<slug>/` to `<EDITORIAL_LIBRARY>/archive/<slug>/`.
3. **Prune one-off intermediate files.** Remove temporary renders, QC crops, and superseded intermediate drafts. Keep:
   - `publish-ready.md` / `draft.md`
   - `notes/gate.md`
   - `outline.md`
   - `evidence-pack.md`
   - `x-post.md` and `linkedin-post.md`
   - live images and their editable sources (SVG / scripts)
   - review files that document decisions, if the owner wants them retained
4. **Confirm the public repository is clean.** `<PUBLIC_BLOG_REPO>` contains only the published post and `assets/posts/<slug>/`; no drafts, reviews, or promotion files.
5. **Log the work.** Record publication, promotion status, and open follow-ups in the owner's work journal.

## Archive file lifecycle

| File in `archive/<slug>/` | Created by | When |
|---|---|---|
| `publish-ready.md` | Review, Publish & Growth (from the approved draft) | At publishing |
| `notes/gate.md` | Editor-in-Chief | At the pre-draft gate; kept when the folder is archived |
| `outline.md` | Editor-in-Chief | Drafted before Gate 1 and revised until the owner explicitly finalizes it; kept when archived |
| `evidence-pack.md` | Evidence & Radar | Before the pre-draft gate; kept when archived |
| `x-post.md`, `linkedin-post.md` | Review, Publish & Growth | Prepared before launch; final posted versions kept after promotion |
| `attribution-ledger.md` | Editor-in-Chief | At publishing, mirroring front-matter `contributions:` |
| `revisions.md` | Review, Publish & Growth | Whenever a published post is updated, mirroring `revisions:` |
| `day7-analytics.md` | Review, Publish & Growth | Day 7 analytics review |
| `post-mortem.md` | Editor-in-Chief, from the Gate 3 retrospective | After publishing |
| `playbooks/retrospectives/YYYY-MM-DD-<topic>.md` | Editor-in-Chief | After Gate 3, only when the owner approves a rule or skill change |

## Updating a published post

- [ ] Before replacing existing figures, show the owner a comparison of current and proposed figures.
- [ ] New figures continue the post's existing numbering.
- [ ] For a substantive update (content, thesis, figures/banner, or factual corrections), append a new entry to front-matter `revisions:` with date, version, and a short description. Skip minor cosmetic polish (typos, icons, link styling, punctuation).
- [ ] Update `contributions:` if a different model or version contributed to the update.
- [ ] Re-run the relevant parts of the [pre-publish checklist](02-pre-publish-checklist.md), including the privacy scan.
- [ ] Remove unreferenced legacy image files from `assets/posts/<slug>/`.
- [ ] Get the owner's approval before pushing the update.

## Promotion copy drift

After any post update, compare `x-post.md` and `linkedin-post.md` with the published text. Claims that were softened or corrected in review must be corrected in promotion copy too.
