# Alec's skills

This private repository is the source of truth for Alec's local skills and the personal Devin plugin `account-upload:user-default`. The personal upload does not require enabling enterprise CLI plugins.

| Skill | Use | Source |
| --- | --- | --- |
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Work toward mastery with guided questions and spaced review. | Alec's existing Devin skill, unchanged |
| [visual-explainer](skills/visual-explainer/SKILL.md) | Generate HTML diagrams, technical explainers, and slide decks. | [Nico Bailon](https://github.com/nicobailon/visual-explainer/tree/916b21212eac7ed002d00ef5dd12695099775521), MIT |
| [frontend-design](skills/frontend-design/SKILL.md) | Design distinctive frontends for new or existing products. | [Anthropic](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6/skills/frontend-design), Apache 2.0 |
| [technical-writing](skills/technical-writing/SKILL.md) | Write and review developer-facing prose. | [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/4d765844c6c93c170ea776e338068c78f9d56030/pstack), MIT |
| [unslop](skills/unslop/SKILL.md) | Edit out common AI writing patterns without changing the meaning. | [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/4d765844c6c93c170ea776e338068c78f9d56030/pstack), MIT |
| [design-critique](skills/design-critique/SKILL.md) | Review mockups for usability, hierarchy, and consistency. | [Anthropic](https://github.com/anthropics/knowledge-work-plugins/tree/93a4bd1e3f6d2fcdb8a826e036fe4a2c2fa006c6/design/skills/design-critique), Apache-2.0 |
| [accessibility](skills/accessibility/SKILL.md) | Audit and improve web accessibility against WCAG 2.2. | [Addy Osmani](https://github.com/addyosmani/web-quality-skills/tree/afa8da942115f2961fdbfa80807ea0b232ff6c00/skills/accessibility), MIT |

For the connector placeholders used by `design-critique`, see [Anthropic's connector guide](https://github.com/anthropics/knowledge-work-plugins/blob/93a4bd1e3f6d2fcdb8a826e036fe4a2c2fa006c6/design/CONNECTORS.md).

[Anthropic's doc-coauthoring](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6/skills/doc-coauthoring) is not bundled because the upstream skill has no explicit license.

## Emil Kowalski's skills

Vendored from [emilkowalski/skills at `f2a50de`](https://github.com/emilkowalski/skills/tree/f2a50de0df80919bea4a498af1c7d2b38bce5ebf/skills), [MIT](https://github.com/emilkowalski/skills/blob/f2a50de0df80919bea4a498af1c7d2b38bce5ebf/LICENSE). Each skill includes the upstream license so it travels with the skill when uploaded individually.

| Skill | Use |
| --- | --- |
| [animate](skills/animate/SKILL.md) | Implement web animations with purposeful motion, easing, duration, and interruption. |
| [animate-expo](skills/animate-expo/SKILL.md) | Build animations, gestures, and screen transitions in React Native and Expo. |
| [animation-performance](skills/animation-performance/SKILL.md) | Diagnose dropped frames and keep motion within the frame budget. |
| [animation-vocabulary](skills/animation-vocabulary/SKILL.md) | Find precise terms for motion effects. |
| [apple-design](skills/apple-design/SKILL.md) | Apply Apple's interface and fluid-motion principles to web UI. |
| [ask-emil](skills/ask-emil/SKILL.md) | Find the right Emil skill or sequence for a task. |
| [ask-sonner](skills/ask-sonner/SKILL.md) | Configure, style, and troubleshoot Sonner toasts. |
| [break-ui](skills/break-ui/SKILL.md) | Stress-test UI with worst-case content and data. |
| [choreograph](skills/choreograph/SKILL.md) | Sequence motion across multiple UI elements. |
| [emil-design-eng](skills/emil-design-eng/SKILL.md) | Polish component interactions, transitions, and small visual details. |
| [find-animation-opportunities](skills/find-animation-opportunities/SKILL.md) | Identify where motion supports the interface and where to skip it. |
| [fix-layout-shift](skills/fix-layout-shift/SKILL.md) | Record and fix layout shifts on mobile and desktop. |
| [gestures](skills/gestures/SKILL.md) | Build interruptible drag, swipe, and sheet interactions. |
| [improve-animations](skills/improve-animations/SKILL.md) | Produce a prioritized motion audit and implementation plans. |
| [learn-taste](skills/learn-taste/SKILL.md) | Turn design corrections into reusable project rules. |
| [mobile-native](skills/mobile-native/SKILL.md) | Make mobile web UI feel native with better touch and viewport behavior. |
| [pick-ui-library](skills/pick-ui-library/SKILL.md) | Select proven libraries for common frontend tasks. |
| [prototype](skills/prototype/SKILL.md) | Build distinct UI alternatives with a live visual switcher. |
| [remove-animations](skills/remove-animations/SKILL.md) | Remove unnecessary or distracting motion. |
| [review-animations](skills/review-animations/SKILL.md) | Critique motion implementation and flag specific problems. |
| [write-swift](skills/write-swift/SKILL.md) | Write and review modern Swift, including concurrency, API design, and tests. |

## Sync on your laptop

Authenticate to GitHub as `0xAlec`. Clone the repository into the skills folder your local agent uses. This example uses `~/.claude/skills`; change it to `~/.agents/skills` if that's where your agent looks.

```sh
skills_dir="$HOME/.claude/skills"
mkdir -p "$skills_dir"
git clone git@github.com:0xAlec/skills.git "$skills_dir/alec-skills"
```

If your agent only finds skills directly under that folder, link the bundled skills into it. If a name already exists, compare the copies before moving it aside; the command won't replace it.

```sh
for skill in "$skills_dir/alec-skills/skills/"*; do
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

Put each new skill, including your local visualizer skills, in `skills/<name>/SKILL.md`. Keep any references or scripts in the same skill directory. Link the new directory locally if needed.

## Sync with Devin

After a change lands on GitHub, ask your Bot to re-sync `account-upload:user-default` from `0xAlec/skills`. The Bot needs access to the private repository; the personal plugin upload is a snapshot, not a live GitHub connection.

For a change made in Devin, ask the Bot to work from the GitHub repo and commit the change there before refreshing the personal plugin. Then run `git pull --ff-only` in your local clone. Don't edit the uploaded snapshot directly.
