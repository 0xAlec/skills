---
name: excalidraw-style
description: Create clean, scannable Excalidraw-style technical and product diagrams using Virgil handwritten typography, a warm paper canvas, restrained semantic accents, real brand logos, and preset icons.
---

# Excalidraw-Style Diagrams

Use this skill when creating architecture, workflow, data-model, before/after comparison, or system-explainer diagrams in the clean Excalidraw visual language established on the PR #19221 waiver guide.

## Visual Language

### Canvas and Surface
- **Background:** Warm off-white paper canvas (`#FAF9F5` or `#FDFBF7`) with generous outer margins and breathing room between bands.
- **Cards:** Crisp white (`#FFFFFF`) rounded rectangles (`8px–10px` radius) with thin, clean strokes (`1.5px–2px`) and no heavy drop shadows.
- **Orchestration / runtime boundaries:** Dashed rounded containers (`stroke-dasharray`, muted slate `#94A3B8` or `#78716C`) with a subtle right-aligned mode label (e.g., `deterministic`).
- **Band separators:** Single thin horizontal rule (`#E2E8F0` / `#D6D3D1`) separating the primary flow from edge-case, recovery, or comparison bands.

### Typography
- **Handwritten primary font (`Virgil`):** Use Excalidraw's `Virgil` font (loaded via local/embedded WOFF2 when rendering to PNG, or native `fontFamily: 1` in `.excalidraw` JSON) for titles, headings, node labels, flow annotations, and bottom invariants.
- **Monospace secondary font (`Cascadia` / `JetBrains Mono` / `SF Mono`):** Use for small uppercase eyebrows (`ACTIVITY 1`, `PR #19221 / WORKFLOW + ACTIVITIES + RECOVERY`), keys, field names, and exact API/metadata identifiers (`key = (...)`, `send_id`, `include_all_metadata=true`).
- **Hierarchy:**
  - Top-left: large handwritten title + small muted monospace subtitle/eyebrow directly underneath.
  - Top-right: one short blue handwritten takeaway (3–6 words) with a subtle hand-drawn curved underline.
  - Card headers: small monospace eyebrow (when numbered) + bold/medium handwritten heading.

### Color Palette (Restrained & Semantic)
Keep 85%+ of the canvas neutral (paper background, white cards, charcoal ink `#1E1E1E`, muted slate `#64748B`). Use semantic accents sparingly for borders, arrows, state pills, and one-line invariants:
- **Blue (`#1D4ED8` / `#2563EB`, soft fill `#EFF6FF`):** Primary flow arrows, top-right takeaway, highlighted active/intended state, and safe/recoverable invariants.
- **Emerald / Teal (`#15803D` / `#0F766E`, soft fill `#ECFDF5`):** Commit, persistence, idempotent no-op, and verified success states.
- **Amber / Ochre (`#B45309` / `#D97706`, soft fill `#FEF3C7`):** Intermediate checkpoints/tokens (`root_ts` pill), retries, warnings, and human-intervention/stop states.
- **Red (`#B91C1C`, soft fill `#FEF2F2`):** Only for genuine failures or destructive states when needed.

### Connectors and Emphasis
- Prefer clean straight or orthogonal arrows with open V-shaped arrowheads and short 1–3 word labels placed beside the line (`start`, `load latest`, `commit`).
- Use subtle hand-drawn curved underlines under 1–2 key phrases per diagram (never underline everything).
- Avoid crossing arrows; rearrange cards or place shared stores (e.g., Postgres, Slack output preview) directly beneath the stages that read/write them so connectors run cleanly downward/upward.

### Icons and Brand Logos
- **External services & infrastructure:** Always use real downloaded brand logos (Slack, Postgres, Temporal, Redis, GitHub, etc.). Never draw DIY brand marks.
- **UI & system symbols:** Always use a preset icon library (Lucide, Tabler, or Heroicons) in crisp `16px–20px` monochrome or semantic-accent strokes (check circle, warning triangle, refresh arrows, pause bars, message bubble, search). Never hand-draw DIY icons.

## Layout Pattern

1. **Header band:** Left title + monospace eyebrow; right underlined takeaway.
2. **Primary flow band (middle):** Left-to-right flow (trigger/caller -> dashed orchestration container with numbered activity/stage cards -> supporting stores and user-visible output cards below).
3. **Failure / recovery / edge-case band (bottom, below a thin horizontal rule):** Section title left, one-line design principle right, followed by a uniform 3–4 column grid of equal-height cards. Each card has:
   - Preset icon + short title
   - Optional mini inline flow (`[saved root_ts] -> [Activity 2 only]`)
   - 1–2 concise lines explaining what happens
   - One colored bottom-aligned invariant (`Never a second root.`, `Never delete Slack messages.`)
4. **Footer:** Left-aligned muted caveat/boundary note; right-aligned subtle scope tag.

For **Before / After** or **Main vs PR** comparisons, use a clean two-column side-by-side layout showing the same concrete example on both sides, with ultra-minimal captions and a subtle blue highlight/border on the intended or new state.

## Copy and Scannability Rules
- Keep labels scannable: no arbitrary option IDs or letters (`A.`, `B.`, `Option 1`).
- Keep captions minimal and concrete; cut filler words and prose paragraphs.
- State exact caveats and unverified boundaries honestly in the footer rather than burying them.

## Output & Verification
- **Editable Excalidraw (`.excalidraw`):** Use native Excalidraw JSON (`fontFamily: 1` for Virgil, `fontFamily: 3` for Cascadia/code, `roughness: 1` or `0` for crisp strokes) when the destination supports editable Excalidraw scenes (such as GitHub PR guide artifacts).
- **Rendered PNGs (Notion, PR descriptions, Slack):** Render via headless Chromium (HTML/SVG with Virgil WOFF2 embedded, `2x` device scale factor, tight balanced padding). Never use Mermaid for Notion pages.
- **Visual check:** Always open and inspect the rendered PNG before publishing to confirm Virgil loaded (no fallback sans-serif or tofu boxes), arrows align cleanly without overlapping text, and card heights/spacing are balanced.
