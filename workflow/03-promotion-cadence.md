# Workflow 03 — Optional Distribution Notes (X + LinkedIn)

**Not a gate.** These notes are optional distribution guidance. Gate 3 is the post-publish evolution gate: team retrospective plus human approval before playbook or skill changes. See [gates-and-approvals.md](gates-and-approvals.md).

**Owner:** Review, Publish & Growth prepares; the Editor-in-Chief presents; the human owner approves every post. Before preparing promotion copy, read the promotion cadence and recent retrospectives in `<PRIVATE_ORG_REPO>/playbooks/`.

## Platform roles

| Platform | Audience | Format |
|---|---|---|
| **X** (`<X_HANDLE>`) | Builders and the open-source community | All technical and agent write-ups, from a builder angle. Open with what the owner built and the real motivation, never with a defensive concession that a competing approach is better. Then short bullets + a 16:9 high-contrast card. Blog and repository links go in the **first self-reply**, not the main post. |
| **LinkedIn** | Technical leads, hiring managers, potential clients, peers | Curated high-signal posts only (for example domain + AI, data infrastructure, or flagship agent governance / architecture posts), using a natural governance or production-engineering bridge rather than a forced tie-in. A complete short post: why the problem matters → judgment → what was delivered → proven results and limits. |

## Suggested frequency

- **Blog:** one post every 1–2 weeks, alternating milestone shares and timely commentary.
- **LinkedIn:** 1–2 posts per week, preferably Tuesday–Thursday, 8–10 AM in the owner's time zone. Avoid two long posts in the same week.
- **X:** 2–4 posts per week (one launch post plus one to three follow-ups with a single figure, a measured number, or a short take). A strong post can be re-angled 3–5 days later.

## Per-post schedule

```mermaid
flowchart LR
    P["Blog post live<br/>(after owner approval)"]
    D0["Day 0 — X main post<br/>hook + 3 bullets + 16:9 card<br/>no external link"]
    R0["Day 0 — first self-reply<br/>blog link + non-overlapping takeaway<br/>text only, keep link preview"]
    D1["Day 1–2 — LinkedIn post<br/>Tue–Thu morning<br/>reuse best-performing X hook"]
    D7{"Day 7 — analytics review<br/>pageviews and referrers<br/>from &lt;ANALYTICS_URL&gt;"}
    W2["Second wave<br/>new angle or summary figure on X"]
    NX["Move effort to next post"]

    P --> D0 --> R0 --> D1 --> D7
    D7 -->|"strong long tail"| W2
    D7 -->|"weak traction"| NX
```

| When | Action | Notes |
|---|---|---|
| **Day 0** (launch day) | X main post + first self-reply | Main post has no link. The self-reply promotes the blog and must not repeat the main post or its card. Do not attach an image to a reply that carries a link, so the link preview card stays visible. |
| **Day 1–2** | LinkedIn post | Schedule for a Tuesday–Thursday morning; if Day 1–2 falls outside that window, use the next Tuesday–Thursday slot. Confirm the scheduled time with the owner first; do not post immediately. Put the best-performing X hook in the first two lines. |
| **Day 7** | Analytics review | Pull pageviews and referrers from `<ANALYTICS_URL>`. Strong long-tail posts can get a second wave with a new figure; weak posts are left alone. If analytics are collected, Review, Publish & Growth may save them to `<EDITORIAL_LIBRARY>/archive/<slug>/day7-analytics.md`. The post-publish retrospective itself is Gate 3 and happens after publishing, not only on Day 7. Playbook updates still require owner approval. |

## Approval

Every X and LinkedIn post, reply, and scheduled post requires the owner's explicit approval. Prepare drafts; never publish them on the owner's behalf without that approval.

Templates: [x-post.template.md](../templates/x-post.template.md), [linkedin-post.template.md](../templates/linkedin-post.template.md).

## Promo card content

Shareable promo diagrams express shared memory, versioning, and evolution as general concepts with generic `vX.Y.Z` labels. Do not put the owner's personal version numbers on the image. For the editorial-org card, make the four-bot team and the closed evolution loop obvious, and include the keyword **Evolvable**.
