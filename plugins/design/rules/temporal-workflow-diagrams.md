---
trigger: model_decision
description: "When creating or updating any diagram that shows Temporal workflows, activities, child workflows, or before/after (v1 vs v2) Temporal architecture changes."
---

# Temporal Workflow Diagrams

Whenever drawing or updating a diagram that includes Temporal workflows (Excalidraw, rendered PNG, or HTML/SVG), follow these conventions alongside the `excalidraw-style` skill:

- **Dotted workflow boundaries:** Wrap every Temporal workflow in a dotted rounded container (`strokeStyle: "dotted"` / dotted `stroke-dasharray`) headed by the official Temporal brand icon and the exact workflow name in monospace (e.g., `ClientAgentDeliveryWorkflow`).
- **Solid, individually named activity boxes:** Draw each registered Temporal activity as its own solid-bordered box labeled with its exact registered activity name in monospace. Never merge multiple activities into one generic box or paraphrase registered names.
- **Distinguish helpers/tools and proposed names:** Clearly label non-activity helpers, tools, or in-workflow calls (e.g., `HELPER` / `TOOL`) so they are never confused with registered activities, and explicitly mark any proposed or unimplemented names (e.g., `(proposed)`).
- **Nested dotted child workflows:** When a workflow invokes or reuses another workflow as a child workflow, draw the child as a nested dotted Temporal workflow container with its own Temporal icon and exact workflow name, labeled `child workflow` or `reused`.
- **Delineate what changes vs what is reused (before/after, v1 vs v2):** Keep unchanged/reused workflows and activities in neutral styling (tagged `reused` where helpful) and highlight only the changed or newly added dispatch calls, activities, or workflows in blue (`#1D4ED8` / `#EFF6FF`). Verify against code before marking an existing workflow as removed rather than reused as a child workflow.
