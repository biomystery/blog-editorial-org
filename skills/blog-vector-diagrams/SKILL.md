---
name: "Blog Vector Diagrams"
description: "Use when creating publication-grade technical architecture, sequence, pipeline, or causal-analysis diagrams for a blog post or engineering write-up using site-matched SVG, 2x headless browser rendering, and zoomed visual QC."
---
# Blog Vector Diagrams

Create publication-grade technical diagrams (system architecture, trust boundaries, interaction/sequence flows, causal elimination, and layered data pipelines) as hand-crafted SVGs rendered to 2x PNGs and visually inspected before delivery.

## 1. Extract the Site's Visual System
1. Read the target blog or site's CSS stylesheet (or design tokens) to extract exact light-theme colors and fonts:
   - Canvas background, card surface, primary text, secondary text, border, code background, primary accent, secondary accent, muted fill, and highlight/warning accent.
   - Primary sans-serif font (e.g., `Inter`) and monospace font (e.g., `JetBrains Mono`) for paths, commands, endpoints, and schema identifiers.
2. Never invent a conflicting rainbow palette or use AI image generation for diagrams that contain technical labels, arrows, or code identifiers.

## 2. Ground Every Node in the Source Text
1. Read the full source article or specification first.
2. Pick the single diagram type that clarifies the core mechanism:
   - **Layered architecture / trust boundary** for systems with untrusted inputs, agents, and user-owned state.
   - **Sequence / interaction diagram** for multi-actor lifecycles, overrides, and conflict resolution.
   - **Timeline + causal elimination** for empirical investigations and root-cause analyses.
   - **Tiered data-flow + gate** for pipelines with redaction, indexing, and security/audit gates.
3. Keep every number, component name, and boundary 100% faithful to the source. If any example label is illustrative, mark it explicitly in the diagram footer or caption.
4. Use generic placeholders (e.g., `<PRIVATE_VAULT_DIR>`, `<X_HANDLE>`) instead of private paths, hostnames, account names, or internal identifiers.

## 3. Author Clean Structured SVG
1. Use a generous logical canvas (typically 1200 px wide, height scaled to content with ample outer margins and whitespace between zones).
2. Structure the SVG cleanly with `<defs>` (arrow markers, subtle drop shadows if appropriate, font declarations) and grouped layers (`background`, `zones`, `connectors`, `nodes`, `labels`, `footer`).
3. Follow visual hygiene rules:
   - Clear hierarchy: bold section headers, distinct pill badges for statuses/gates, monospace for technical identifiers.
   - Keep connector paths orthogonal or cleanly routed with zero crossings over text labels.
   - Leave comfortable padding inside every box so text never crowds or clips borders.
   - Avoid repeating the article's title as a giant banner; give the diagram a concise, informative header and optional 1-line subtitle or footer legend.

## 4. Render 2x PNG via Headless Browser
1. Render the SVG inside a minimal HTML wrapper using headless Chrome/Chromium or Playwright at `deviceScaleFactor: 2` (producing e.g. 2400 px wide crisp PNGs with real webfont rendering).
2. Verify both the `.svg` source and the 2x `.png` output exist and are non-empty.

## 5. Mandatory Visual QC Loop (Full + Zoomed Crops)
1. Inspect the full rendered PNG visually.
2. Generate zoomed crops of every dense region (labels near box edges, arrow junctions, timelines, footers, badges) and inspect each crop.
3. Fix any defect — text clipping, overlapping labels, misaligned arrows, uneven margins, low contrast, or missing section labels — in the SVG generator, re-render, and re-inspect until every crop is clean.

## 6. Deliver with Placement & Caption
1. Report the exact SVG and PNG paths and pixel dimensions.
2. Recommend where in the post the figure belongs (whether replacing an existing figure or complementing it) and provide a concise caption noting any non-obvious conventions (e.g., illustrative examples, non-to-scale timelines, or mobile tap-to-zoom caveat for wide 1200 px desktop diagrams).
3. When publishing to a blog with revision tracking, append a revision entry documenting the diagram upgrade and remove any unreferenced legacy diagram files.
4. Before replacing an existing figure in a published post, show the owner a comparison of the current figure and the proposed replacement.
