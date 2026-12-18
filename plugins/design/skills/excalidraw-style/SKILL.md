---
name: excalidraw-style
description: Create clean, scannable Excalidraw-style technical and product diagrams with plain, specific copy, Virgil handwritten typography, a warm paper canvas, restrained semantic accents, real brand logos, and preset icons.
---

# Excalidraw-Style Diagrams

Use this skill when creating architecture, workflow, data-model, before/after comparison, or system-explainer diagrams in the clean Excalidraw visual language established on the PR #19221 waiver guide.

## Visual Language

### Canvas and Surface
- **Background:** Warm off-white paper canvas (`#FAF9F5` or `#FDFBF7`) with generous outer margins and breathing room between bands.
- **Cards:** Crisp white (`#FFFFFF`) rounded rectangles (`8px–10px` radius) with thin, clean strokes (`1.5px–2px`) and no heavy drop shadows.
- **Orchestration / runtime boundaries:** Dotted rounded containers (`strokeStyle: "dotted"` / dotted `stroke-dasharray`, muted slate `#94A3B8` or `#78716C`) for Temporal workflows (see *Temporal Workflow Diagrams* below); dashed rounded containers for other runtime or service boundaries, with a subtle right-aligned mode label when meaningful (e.g., `deterministic`).
- **Band separators:** Single thin horizontal rule (`#E2E8F0` / `#D6D3D1`) separating the primary flow from edge-case, recovery, or comparison bands.

### Typography
- **Handwritten primary font (`Virgil`):** Use Excalidraw's `Virgil` font (loaded via local/embedded WOFF2 when rendering to PNG, or native `fontFamily: 1` in `.excalidraw` JSON) for titles, headings, node labels, flow annotations, and bottom invariants.
- **Monospace secondary font (`Cascadia` / `JetBrains Mono` / `SF Mono`):** Use for small uppercase eyebrows (`ACTIVITY 1`, `PR #19221 / WORKFLOW + ACTIVITIES + RECOVERY`), keys, field names, and exact API/metadata identifiers (`key = (...)`, `send_id`, `include_all_metadata=true`).
- **Hierarchy:**
  - Top-left: large handwritten title + small muted monospace subtitle/eyebrow directly underneath.
  - Top-right (optional): one plain, specific takeaway line with a subtle hand-drawn curved underline. Omit it if it would just be a slogan or repeat the title.
  - Card headers: small monospace eyebrow (when numbered) + bold/medium handwritten heading.

### Color Palette (Restrained & Semantic)
Keep 85%+ of the canvas neutral (paper background, white cards, charcoal ink `#1E1E1E`, muted slate `#64748B`). Use semantic accents sparingly for borders, arrows, state pills, and one-line invariants:
- **Blue (`#1D4ED8` / `#2563EB`, soft fill `#EFF6FF`):** Primary flow arrows, highlighted active/intended state, and safe/recoverable notes.
- **Emerald / Teal (`#15803D` / `#0F766E`, soft fill `#ECFDF5`):** Commit, persistence, idempotent no-op, and verified success states.
- **Amber / Ochre (`#B45309` / `#D97706`, soft fill `#FEF3C7`):** Intermediate checkpoints/tokens (`root_ts` pill), retries, warnings, and human-intervention/stop states.
- **Red (`#B91C1C`, soft fill `#FEF2F2`):** Only for genuine failures or destructive states when needed.

### Connectors and Emphasis
- Prefer clean straight or orthogonal arrows with open V-shaped arrowheads and plain labels beside the line (`start`, `load latest`, `commit`, or a short condition when needed).
- Use subtle hand-drawn curved underlines sparingly (at most 1–2 key phrases per diagram).
- Avoid crossing arrows; rearrange cards or place shared stores (e.g., Postgres, Slack output preview) directly beneath the stages that read/write them so connectors run cleanly downward/upward.

### Icons and Brand Logos
- **External services & infrastructure:** Always use real downloaded brand logos (Slack, Postgres, Temporal, Redis, GitHub, etc.). Never draw DIY brand marks.
- **UI & system symbols:** Always use a preset icon library (Lucide, Tabler, or Heroicons) in crisp `16px–20px` monochrome or semantic-accent strokes (check circle, warning triangle, refresh arrows, pause bars, message bubble, search). Never hand-draw DIY icons.

## Layout Pattern

1. **Header band:** Left title + monospace eyebrow; optional right-aligned takeaway when it adds a real fact.
2. **Primary flow band (middle):** Left-to-right flow (trigger/caller -> orchestration container with numbered activity/stage cards -> supporting stores and user-visible output cards below).
3. **Failure / recovery / edge-case band (bottom, below a thin horizontal rule):** Section title left, plain principle right, followed by a uniform 3–4 column grid of equal-height cards. Each card has:
   - Preset icon + clear title
   - Optional mini inline flow (`[saved root_ts] -> [Activity 2 only]`) when a sequence is clearer visually than in prose
   - Concise, concrete lines explaining the condition and what happens
   - One colored bottom-aligned invariant when the card has a hard rule (`Never a second root.`, `Never delete Slack messages.`)
4. **Footer:** Left-aligned muted caveat/boundary note; right-aligned subtle scope tag.

For **Before / After** or **Main vs PR** comparisons, use a clean two-column side-by-side layout showing the same concrete example on both sides, with minimal captions and a subtle blue highlight/border on the intended or new state.

## Temporal Workflow Diagrams

Whenever a diagram depicts Temporal workflows, follow these structural conventions:

- **Workflow boundaries (dotted containers):** Enclose every Temporal workflow in a dotted rounded container (`strokeStyle: "dotted"` in Excalidraw JSON, or dotted `stroke-dasharray: 2 4` in SVG/CSS). Place the official Temporal brand icon and the exact workflow name in monospace in the container header (e.g., `ClientAgentDeliveryWorkflow`). Add a right-aligned mode tag (such as `deterministic`) only when it clarifies a real constraint.
- **Activities (solid individually named boxes):** Draw each registered Temporal activity as its own solid-bordered white card labeled with its exact registered activity name in monospace (e.g., `client_agent_check_waiver_nudge`). Do not combine multiple activities into one generic card or paraphrase registered names.
- **Non-activity helpers, tools, and proposed names:** Visually and textually distinguish non-activity helpers, tools, or in-workflow calls from registered Temporal activities (for example, with a muted eyebrow such as `HELPER` / `TOOL` / `IN-WORKFLOW` or a softer border/pill). Explicitly mark any unimplemented or proposed workflow, activity, or tool name (e.g., `(proposed)`).
- **Child workflows (nested dotted boundaries):** When a workflow starts or reuses another Temporal workflow as a child workflow, draw the child as a nested dotted Temporal workflow container with its own Temporal icon and exact workflow name, and label the connector `child workflow` (or `reused child workflow`).
- **Before / After and v1 vs v2 delineation:** Show clearly what changes vs what stays reused. Keep unchanged or reused workflows and activities in neutral styling (tagged `reused` where helpful), and highlight only the swapped dispatch call, modified/new activity, or new workflow boundary in blue (`#1D4ED8` / `#EFF6FF`). Always verify in code whether an existing workflow is removed or reused as a child workflow before drawing it as deleted.

## Writing Clean, Slop-Free Copy

Write diagram copy the way a sharp engineer explains a system at a whiteboard: plain, specific, and factual. Never sacrifice a real condition, caveat, or product term for artificial brevity.

### What to Cut
- **Vague marketing and AI buzzwords:** Cut *robust, seamless, comprehensive, leverage, ensure, streamline, end-to-end, scalable, gracefully, orchestrates, intelligent, unified, empowers, unlocks, enhances*.
- **Rhetorical filler and slogans:** Cut *"Not just X, but Y"*, *"It's not X, it's Y"*, *"in order to"*, *"allows users to"*, *"responsible for"*, and punchy-sounding slogans that add no technical fact.
- **Boilerplate prefixes and arbitrary IDs:** Drop *"Overview:"*, *"Key takeaway:"*, *"Summary:"*, *"Note:"*, *"Important:"*, and option letters/numbers (`A.`, `B.`, `Option 1`).
- **Repetition:** Do not repeat a node's title in its body, do not restate what an arrow already shows, and do not write a caption underneath a diagram that summarizes what the reader just saw.

### What to Keep
- **Plain, specific actions:** Use short natural sentences or clear action phrases that say what the system actually does. Use natural sentences whenever fragments or shorthand would hide a condition or make the copy sound telegraphic/canned.
- **Conditions and caveats:** Keep every real trigger, branch condition, failure boundary, and unverified limit intact (e.g., *"Two Slack calls allow a title-only window; permanent failures need a human."*).
- **Exact product and code terms:** Use real field names, status codes, and product labels in monospace (`send_id`, `root_ts`, `409`, `PROCUREMENT`, `WAIVER_SENT`) instead of vague paraphrases.

### Before / After Examples
- **Bad:** `Robust duplicate prevention`
  **Good:** `Retries reuse the same Slack thread`
- **Bad:** `Seamlessly orchestrates end-to-end waiver delivery`
  **Good:** `Posts the thread root, then replies with the latest waiver text`
- **Bad:** `Gracefully handles lost responses to ensure reliability`
  **Good:** `If the Slack response is lost, check history by send_id before retrying`
- **Bad:** `Key takeaway: Unified conflict state management`
  **Good:** `One write lock per conflict; competing sends return 409`
- **Bad:** `Leverages negotiation-level data for comprehensive pricing accuracy`
  **Good:** `Reads negotiation-level PROCUREMENT when request side is blank; finalized bills stay frozen`

### Pre-Render Copy Check
Before exporting or publishing, read every string in the diagram and check:
1. Does every line state a concrete fact, condition, or behavior? Cut any line that only praises or summarizes.
2. Are all real conditions, caveats, and exact product/code terms preserved?
3. Is anything said twice across title, card body, arrow label, or caption? Keep it once, in the clearest place.

## Output & Verification
- **Editable Excalidraw (`.excalidraw`):** Use native Excalidraw JSON (`fontFamily: 1` for Virgil, `fontFamily: 3` for Cascadia/code, `roughness: 1` or `0` for crisp strokes) when the destination supports editable Excalidraw scenes (such as GitHub PR guide artifacts).
- **Rendered PNGs (Notion, PR descriptions, Slack):** Render via headless Chromium (HTML/SVG with Virgil WOFF2 embedded, `2x` device scale factor, tight balanced padding). Never use Mermaid for Notion pages.
- **Visual check:** Always open and inspect the rendered PNG before publishing to confirm Virgil loaded (no fallback sans-serif or tofu boxes), arrows align cleanly without overlapping text, copy reads naturally without repetition or slop, and card heights/spacing are balanced.
