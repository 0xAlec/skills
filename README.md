# Alec's skills

This private repository is the source of truth for two Devin plugins:

- **Shared `default`** (repository root): general-purpose skills for Alec's personal snapshot, `account-upload:user-default--3037b0b1`.
- **Jobs `design`** ([`plugins/design/`](plugins/design/)): frontend and design skills. Connect this plugin only to Jobs, not to the shared personal snapshot or other Bots.

## Shared skills

| Skill | Use | Source |
| --- | --- | --- |
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Work toward mastery with guided questions and spaced review. | Alec's existing Devin skill, unchanged |
| [technical-writing](skills/technical-writing/SKILL.md) | Write and review developer-facing prose. | [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/4d765844c6c93c170ea776e338068c78f9d56030/pstack), MIT |
| [unslop](skills/unslop/SKILL.md) | Edit out common AI writing patterns without changing the meaning. | [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/4d765844c6c93c170ea776e338068c78f9d56030/pstack), MIT |

## Jobs design skills

| Skill | Use | Source |
| --- | --- | --- |
| [visual-explainer](plugins/design/skills/visual-explainer/SKILL.md) | Generate HTML diagrams, technical explainers, and slide decks. | [Nico Bailon](https://github.com/nicobailon/visual-explainer/tree/916b21212eac7ed002d00ef5dd12695099775521), MIT |
| [frontend-design](plugins/design/skills/frontend-design/SKILL.md) | Design distinctive frontends for new or existing products. | [Anthropic](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6/skills/frontend-design), Apache 2.0 |
| [design-critique](plugins/design/skills/design-critique/SKILL.md) | Review mockups for usability, hierarchy, and consistency. | [Anthropic](https://github.com/anthropics/knowledge-work-plugins/tree/93a4bd1e3f6d2fcdb8a826e036fe4a2c2fa006c6/design/skills/design-critique), Apache-2.0 |
| [accessibility](plugins/design/skills/accessibility/SKILL.md) | Audit and improve web accessibility against WCAG 2.2. | [Addy Osmani](https://github.com/addyosmani/web-quality-skills/tree/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/accessibility), MIT |
| [excalidraw-style](plugins/design/skills/excalidraw-style/SKILL.md) | Create hand-drawn technical and product diagrams with plain, specific copy. | Written by Jobs |

### Design rules

| Rule | Trigger | Source |
| --- | --- | --- |
| [temporal-workflow-diagrams](plugins/design/rules/temporal-workflow-diagrams.md) | Diagrams showing Temporal workflows, activities, child workflows, or v1/v2 comparisons. | Written by Jobs |

For the connector placeholders used by `design-critique`, see [Anthropic's connector guide](https://github.com/anthropics/knowledge-work-plugins/blob/93a4bd1e3f6d2fcdb8a826e036fe4a2c2fa006c6/design/CONNECTORS.md).

[Anthropic's doc-coauthoring](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6/skills/doc-coauthoring) is not bundled because the upstream skill has no explicit license.

### Emil Kowalski's skills

Vendored from [emilkowalski/skills at `f2a50de`](https://github.com/emilkowalski/skills/tree/f2a50de0df80919bea4a498af1c7d2b38bce5ebf/skills), [MIT](https://github.com/emilkowalski/skills/blob/f2a50de0df80919bea4a498af1c7d2b38bce5ebf/LICENSE). Each skill includes the upstream license so it travels with the skill when uploaded individually.

| Skill | Use |
| --- | --- |
| [animate](plugins/design/skills/animate/SKILL.md) | Implement web animations with purposeful motion, easing, duration, and interruption. |
| [animate-expo](plugins/design/skills/animate-expo/SKILL.md) | Build animations, gestures, and screen transitions in React Native and Expo. |
| [animation-performance](plugins/design/skills/animation-performance/SKILL.md) | Diagnose dropped frames and keep motion within the frame budget. |
| [animation-vocabulary](plugins/design/skills/animation-vocabulary/SKILL.md) | Find precise terms for motion effects. |
| [apple-design](plugins/design/skills/apple-design/SKILL.md) | Apply Apple's interface and fluid-motion principles to web UI. |
| [ask-emil](plugins/design/skills/ask-emil/SKILL.md) | Find the right Emil skill or sequence for a task. |
| [ask-sonner](plugins/design/skills/ask-sonner/SKILL.md) | Configure, style, and troubleshoot Sonner toasts. |
| [break-ui](plugins/design/skills/break-ui/SKILL.md) | Stress-test UI with worst-case content and data. |
| [choreograph](plugins/design/skills/choreograph/SKILL.md) | Sequence motion across multiple UI elements. |
| [emil-design-eng](plugins/design/skills/emil-design-eng/SKILL.md) | Polish component interactions, transitions, and small visual details. |
| [find-animation-opportunities](plugins/design/skills/find-animation-opportunities/SKILL.md) | Identify where motion supports the interface and where to skip it. |
| [fix-layout-shift](plugins/design/skills/fix-layout-shift/SKILL.md) | Record and fix layout shifts on mobile and desktop. |
| [gestures](plugins/design/skills/gestures/SKILL.md) | Build interruptible drag, swipe, and sheet interactions. |
| [improve-animations](plugins/design/skills/improve-animations/SKILL.md) | Produce a prioritized motion audit and implementation plans. |
| [learn-taste](plugins/design/skills/learn-taste/SKILL.md) | Turn design corrections into reusable project rules. |
| [mobile-native](plugins/design/skills/mobile-native/SKILL.md) | Make mobile web UI feel native with better touch and viewport behavior. |
| [pick-ui-library](plugins/design/skills/pick-ui-library/SKILL.md) | Select proven libraries for common frontend tasks. |
| [prototype](plugins/design/skills/prototype/SKILL.md) | Build distinct UI alternatives with a live visual switcher. |
| [remove-animations](plugins/design/skills/remove-animations/SKILL.md) | Remove unnecessary or distracting motion. |
| [review-animations](plugins/design/skills/review-animations/SKILL.md) | Critique motion implementation and flag specific problems. |
| [write-swift](plugins/design/skills/write-swift/SKILL.md) | Write and review modern Swift, including concurrency, API design, and tests. |

## Sync on your laptop

Authenticate to GitHub as `0xAlec`. Clone the repository into the skills folder your local agent uses. This example uses `~/.claude/skills`; change it to `~/.agents/skills` if that's where your agent looks.

```sh
skills_dir="$HOME/.claude/skills"
mkdir -p "$skills_dir"
git clone git@github.com:0xAlec/skills.git "$skills_dir/alec-skills"
```

If your agent only finds skills directly under that folder, link the bundled skills into it. If a name already exists, compare the copies before moving it aside; the command won't replace it.

```sh
for skill in "$skills_dir/alec-skills/skills/"* "$skills_dir/alec-skills/plugins/design/skills/"*; do
  ln -s "$skill" "$skills_dir/"
done
```

Work in the clone, not a separate copy. Pull before editing, then commit the directory you changed and push it to GitHub. This example updates `unslop`:

```sh
cd "$skills_dir/alec-skills"
git pull --ff-only
git add skills/unslop/
git commit -m "Update unslop skill"
git push
```

Put each new skill in its intended plugin's `skills/<name>/SKILL.md`. Keep any references or scripts in the same skill directory. If upgrading an existing local clone, repoint old design skill symlinks to `plugins/design/skills/`.

## Sync with Devin

For shared skills, ask your Bot to re-sync `account-upload:user-default--3037b0b1` from **root `skills/` only**. The personal plugin upload is a snapshot, not a live GitHub connection.

For design skills, in **Customize → Plugins**, select **Myself** and install **From repository** using `0xAlec/skills` with subdirectory `plugins/design`. Devin's Git integration must have read access to the private repository. In **Jobs → Settings → Connections**, add only the `design` plugin; do not use **Connect all your plugins and MCPs** on other Bots. Confirm `design` and its 25 skills are loaded in a fresh Jobs session before removing the old design skills from the shared snapshot.

Make changes in GitHub before refreshing either plugin. Then run `git pull --ff-only` in your local clone.
