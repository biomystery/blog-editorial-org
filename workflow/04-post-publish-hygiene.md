# Workflow 04 — Post-publish Hygiene

**Owner:** Reviewer & Growth, reporting to the Editor-in-Chief.

## After the site deploy

1. **Verify the live post.**
   - [ ] The live URL returns HTTP 200.
   - [ ] The banner appears once (only from front-matter `image:`).
   - [ ] Figures, tables, captions, and code blocks render correctly on desktop and mobile.
   - [ ] The revision history and contributions sections render if present.
2. **Archive the private draft folder.** Move `<PRIVATE_VAULT_DIR>/Blog drafts/<slug>/` to `<PRIVATE_VAULT_DIR>/Blog drafts/published/<slug>/` only after publishing succeeded.
3. **Prune one-off intermediate files.** Remove temporary renders, QC crops, and superseded intermediate drafts. Keep:
   - `publish-ready.md` / `draft.md`
   - `evidence-pack.md`
   - `x-post.md` and `linkedin-post.md`
   - live images and their editable sources (SVG / scripts)
   - review files that document decisions, if the owner wants them retained
4. **Confirm the public repository is clean.** `<PUBLIC_BLOG_REPO>` contains only the published post and `assets/posts/<slug>/`; no drafts, reviews, or promotion files.
5. **Log the work.** Record publication, promotion status, and open follow-ups in the owner's work journal.

## Updating a published post

- [ ] Before replacing existing figures, show the owner a comparison of current and proposed figures.
- [ ] New figures continue the post's existing numbering.
- [ ] Append a new entry to front-matter `revisions:` with date, version, and a short description.
- [ ] Update `contributions:` if a different model or version contributed to the update.
- [ ] Re-run the relevant parts of the [pre-publish checklist](02-pre-publish-checklist.md), including the privacy scan.
- [ ] Remove unreferenced legacy image files from `assets/posts/<slug>/`.
- [ ] Get the owner's approval before pushing the update.

## Promotion copy drift

After any post update, compare `x-post.md` and `linkedin-post.md` with the published text. Claims that were softened or corrected in review must be corrected in promotion copy too.
