# Gates and Approvals

Three human gates govern the editorial organization. Distribution to X or LinkedIn is optional and is **not** a gate.

Approvals happen in the 1:1 chat between the owner and the Editor-in-Chief. The group chat is for coordination and for the Gate 3 retrospective, not for approvals.

This blueprint is platform-agnostic. It requires no SSH and no local coding CLI. Gate 2 cross-model review can be run by pasting the locally redacted draft, the evidence pack, and the review checklist into a fresh, memory-off chat window of a different model family.

## Gate 1 — Pre-draft Gate: human interrupt and `outline.md` finalization

**When:** after Structure, before any prose is drafted.
**Who:** Editor-in-Chief with the human owner.

1. The Editor-in-Chief pauses the pipeline. This is a hard human interrupt.
2. In the 1:1 chat, the Editor-in-Chief presents:
   - a one-sentence core judgment;
   - the target reader and the promise to that reader;
   - a section-by-section `outline.md`, backed by a verified evidence pack.
3. Optional: a stateless External Reviewer may review the outline under the same isolation rules as Gate 2. This does not replace the owner's sign-off.
4. Iterate until the owner explicitly signs off the finalized outline. Record the sign-off in `notes/gate.md`. Review the outline section by section, and do not draft or revise a draft while the outline is still being settled.
5. Only then does the Editor-in-Chief dispatch Draft & Visuals.

Details: [01-pre-draft-gate.md](01-pre-draft-gate.md).

## Gate 2 — Pre-publish Gate: local privacy scan, stateless External Reviewer, human publish approval

**When:** after Draft & Illustrate, before publishing.
**Who:** Review, Publish & Growth packages; the stateless External Reviewer audits facts; the owner approves.

Run these steps **in this order**:

1. **Local privacy scan and redaction first.** Scan the draft, figures, and evidence pack for private paths, hostnames, personal details, secrets, and confidential material. Redact before anything leaves the private library. Do not send unredacted material to an external model.
2. **Bot #4 packages** the redacted draft, the evidence pack, and the review checklist, and runs live URL checks and YAML validation.
3. **Dispatch to a stateless External Reviewer.** Stateless means a fresh session, memory off, no project instructions, and no connectors. Use a different model family from the drafter. Give it only the redacted draft, the evidence pack, and the checklist. It audits factual claims and qualifiers. Pasting those materials into a fresh chat window is sufficient.
4. **Fixes.** Findings go in `review-<model>.md`. The reviewer does not edit `draft.md` directly. If the draft was cut by more than about 20%, run another independent review focused on factual qualifiers.
5. **1:1 human publish approval.** The Editor-in-Chief presents the reviewed draft to the owner. Review, Publish & Growth publishes only after explicit approval.

The External Reviewer is not a fifth standing bot and does not join the daily group chat.

Details: [02-pre-publish-checklist.md](02-pre-publish-checklist.md).

## Gate 3 — Post-publish Evolution Gate: team retrospective and human approval

**When:** after the post is published.
**Who:** Editor-in-Chief leads; the four bots discuss; the owner approves any library change.

1. The Editor-in-Chief leads a short retrospective with the four bots in the group chat.
2. The Editor-in-Chief consolidates the discussion into **one proposal**: additions or pruning for `playbooks/`, and/or a new or revised reusable skill. **"No change" is a valid outcome.**
3. The proposal goes to the owner in the 1:1 chat.
4. Only approved updates are written into the external library.
5. An approved change that meets the version criteria bumps the organization version with a three-part `vX.Y.Z` tag. See [../CHANGELOG.md](../CHANGELOG.md).

Bots must not rewrite `playbooks/` or skills on their own.

Details: [04-post-publish-hygiene.md](04-post-publish-hygiene.md).
