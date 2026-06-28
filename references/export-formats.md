# Export Formats

Use these templates when turning a Rams review into reusable guidance for coding agents.

## Shared content blocks

Every export should include:

1. **Principles block** — the ten Rams principles in concise operational form.
2. **Directives block** — 3–5 project-specific imperatives: `When X, do Y, because Z`.
3. **Removal block** — what the agent must avoid adding.
4. **Evidence block** — the artifact/source reviewed and the key observations behind the directives.

Keep exports short enough that agents will actually follow them.

---

## DESIGN.md

```markdown
---
title: <Product> Rams-Inspired Taste Direction
description: Dieter Rams-inspired product and interface guardrails for <product>.
source: <artifact/url/brief>
updated: YYYY-MM-DD
---

# <Product> Rams-Inspired Taste Direction

## Design stance

<One paragraph: what the product should become and what it refuses to become.>

## Directives

- When <trigger>, <do concrete action>, because <principle + user consequence>.
- When <trigger>, <do concrete action>, because <principle + user consequence>.

## Ten principles as implementation checks

- Innovative: use new capability only when it improves the user's task.
- Useful: place task-critical information and actions together.
- Aesthetic: make proportion, rhythm, and token roles coherent enough for repeated use.
- Understandable: make state, affordance, and next action visible.
- Unobtrusive: remove interface elements that advertise themselves.
- Honest: expose limits, uncertainty, source, price, and trade-offs at decision time.
- Long-lasting: prefer durable patterns and maintainable components over trend effects.
- Thorough: cover loading, empty, error, disabled, focus, and responsive states.
- Environmentally responsible: avoid wasteful assets, motion, tracking, and device load.
- As little design as possible: remove anything that does not clarify, enable, protect, or truthfully express the product.

## Do not

- Do not add decorative motion, gradients, cards, or badges unless they clarify the task.
- Do not hide uncertainty, limitations, or cost behind visual confidence.
- Do not introduce a second visual language for a one-off feature.
```

---

## Claude Code — CLAUDE.md

Append this section rather than overwriting existing guidance.

```markdown
## Rams-Inspired Taste Guardrails

Use a Dieter Rams-inspired lens as a product-design gate before changing UI.

Directives:
- <directive>
- <directive>
- <directive>

Before finalizing UI, check: usefulness, understandability, unobtrusiveness, honesty, thorough edge states, and what can be removed.

Do not add decorative complexity to make the product feel more designed; add only what clarifies, enables, protects, or honestly expresses the product.
```

---

## Cursor — .cursor/rules/rams-design.mdc

```markdown
---
description: "Dieter Rams-inspired product and UI design guardrails"
globs: ["src/**/*.tsx", "src/**/*.css", "src/**/*.vue", "src/**/*.svelte", "app/**/*.tsx", "components/**/*.tsx"]
alwaysApply: false
---

# Rams-Inspired Taste Guardrails

Before changing UI, apply the ten principles as checks: innovative only if useful, useful before decorative, understandable through structure, unobtrusive by default, honest about limits, long-lasting over trendy, thorough in edge states, environmentally responsible in performance/data use, and as little design as possible.

Directives:
- <directive>
- <directive>
- <directive>

Avoid:
- Decorative motion/gradients/cards that do not clarify the task.
- Hidden uncertainty, fake precision, or misleading hierarchy.
- New visual systems for isolated features.
```

---

## Windsurf — .windsurf/rules/rams-design.md

```markdown
---
trigger: model_decision
description: "Dieter Rams design review and implementation guardrails"
---

<coding_guidelines>
Use Rams' ten principles as a design gate. Every UI change should improve usefulness, understandability, honesty, restraint, durability, detail quality, or resource responsibility.

Directives:
- <directive>
- <directive>
- <directive>
</coding_guidelines>

<do_not>
- Do not add decorative elements without a task reason.
- Do not hide limitations or uncertainty.
- Do not ship only the ideal state; cover empty, loading, error, disabled, focus, and responsive states.
</do_not>
```

---

## GitHub Copilot — .github/copilot-instructions.md

```markdown
## Rams-Inspired Taste Guardrails

Use a Dieter Rams-inspired lens to evaluate UI/product changes. Favor usefulness, understandability, restraint, honesty, durable patterns, detailed edge states, and low resource cost.

Project directives:
- <directive>
- <directive>
- <directive>

Do not add decorative UI, trend effects, fake certainty, or extra controls unless they improve the user's core task.
```

---

## Gemini / Antigravity — GEMINI.md

```markdown
## Rams-Inspired Taste Guardrails

When implementing product/UI work, apply a Dieter Rams-inspired lens. Make the product useful and understandable first; keep the interface unobtrusive; represent limits honestly; prefer durable components; handle detail states; reduce resource and attention waste; remove anything that does not clarify or enable the user's task.

Directives:
- <directive>
- <directive>
- <directive>
```
