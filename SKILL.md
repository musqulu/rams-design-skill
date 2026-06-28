---
name: rams-design
description: Use Dieter Rams' ten principles of good design as an anti-slop design review, product critique, and implementation guardrail for AI-built interfaces and physical/digital product concepts.
version: 1.0.0
author: Konrad Galan + Hermes Agent
license: MIT
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [design, critique, dieter-rams, product-design, design-review, anti-slop]
    related_skills: [taste, design-md, claude-design, popular-web-designs]
---

# Rams Design — Ten Principles Design Review Skill

## Overview

This skill turns Dieter Rams' ten principles of good design into a practical review and generation workflow for AI agents. Use it when a product, UI, concept, landing page, object, or workflow needs stronger design judgment than generic "make it clean and modern" prompting.

The skill is intentionally structured like a shareable AI skill repo: one `SKILL.md`, small reference files, export templates, examples, and verification steps. It is compatible with Hermes Agent and can also be adapted for Claude Code, Cursor, Windsurf, GitHub Copilot, Gemini/Antigravity, and other agent tools.

## Source Philosophy

Dieter Rams' classic formulation is often summarized as **ten principles of good design**:

1. Good design is innovative.
2. Good design makes a product useful.
3. Good design is aesthetic.
4. Good design makes a product understandable.
5. Good design is unobtrusive.
6. Good design is honest.
7. Good design is long-lasting.
8. Good design is thorough down to the last detail.
9. Good design is environmentally friendly.
10. Good design is as little design as possible.

This skill does not treat the principles as museum quotes. It turns them into testable product questions, evidence requirements, and implementation constraints.

## When to Use

Use this skill when the user asks to:

- review a UI, product, website, prototype, app, or physical/digital concept through Dieter Rams' design philosophy
- create a design critique with clear recommendations
- improve a screen or feature without adding decorative noise
- decide what to remove from an interface
- write design guardrails for a repo, agent, product team, or design system
- generate a `DESIGN.md`, `CLAUDE.md`, Cursor rule, Windsurf rule, Copilot instruction, or Gemini/Antigravity guidance based on Rams' principles
- run an anti-slop design pass before shipping

Do **not** use this skill as a generic aesthetic moodboard. Rams' philosophy is about usefulness, restraint, honesty, durability, and detail—not just visual minimalism.

## Core Rule

Every recommendation must connect:

```text
Principle → Observable evidence → User/product consequence → Concrete change
```

Avoid vague praise or critique. Do not say "clean", "modern", "elegant", "intuitive", "polished", or "minimalist" unless you define the exact visible/product behavior behind the word.

## Workflow

### Phase 0 — Scope the review

Identify the object being reviewed:

- Live URL, screenshot, repo, local app, design description, feature idea, or physical object concept
- Target user and context of use
- Primary job-to-be-done
- Constraints: business goal, implementation stack, timeline, brand requirements, accessibility, environmental constraints

If the artifact is visible, inspect it with available tools. If not, review the provided description and state assumptions explicitly.

### Phase 1 — Capture evidence

For a website or app:

1. Navigate to the URL or run the local app if needed.
2. Capture screenshot/visual evidence.
3. Extract or inspect layout, typography, colors, density, navigation, content hierarchy, interaction states, and copy.
4. Note what the interface asks the user to understand, decide, or do.

For a repo:

1. Inspect design files, README, CSS/theme tokens, component files, and existing `DESIGN.md`/agent guidance.
2. Run the app or tests if changes are requested.
3. Review real screens, not only component names.

For a concept:

1. Identify user need, context, physical/digital constraints, lifecycle, failure modes, and what must remain obvious.
2. Separate product value from presentation.

### Phase 2 — Run the Ten Principles Review

Use `references/ten-principles.md` as the scorecard. For each principle, produce:

- **Score:** `Strong`, `Adequate`, `Weak`, or `Unknown`
- **Evidence:** what you observed
- **Risk:** what breaks for the user/product if this stays as-is
- **Change:** one concrete action

Do not force every principle to have equal weight. Some artifacts will hinge on usefulness and understandability; others on honesty, durability, or environmental impact.

### Phase 3 — Synthesize into design direction

Convert the review into 3–5 directives:

```text
When [trigger/context], do [specific design action], because [principle + user consequence].
```

At least one directive must be a restraint directive: what not to add, decorate, animate, emphasize, or expose.

### Phase 4 — Produce outputs

Default Markdown output:

```markdown
# Rams Design Review: <artifact>

## One-line verdict

## Highest-impact changes

## Ten Principles Scorecard

## Design Directives

## What to remove

## Implementation notes
```

If creating reusable repo guidance, write one or more of:

- `DESIGN.md` — product design principles and implementation guardrails
- `.cursor/rules/rams-design.mdc` — Cursor rule
- `.windsurf/rules/rams-design.md` — Windsurf rule
- `.github/copilot-instructions.md` — Copilot guidance
- `CLAUDE.md` — Claude Code guidance
- `GEMINI.md` — Gemini/Antigravity guidance

Use `references/export-formats.md` for export templates.

### Phase 5 — Anti-slop audit

Before finalizing, search the output for vague design language:

```bash
grep -inE 'clean|modern|sleek|visually appealing|user-friendly|intuitive|seamless|\belegant\b|minimalist|polished|refined' <output>.md || true
```

Rewrite any positive design claim that is not backed by concrete evidence.

### Phase 6 — Final response

Keep the user-facing summary short:

```text
Done.
Wrote:
- <file paths or repo URL>

Strongest Rams issue: <principle>
→ <one concrete recommendation>

Checks:
- anti-slop grep passed / only quoted foil hits remain
- repo pushed / local only
```

## Review Heuristics

### Innovation

Innovation is not novelty for novelty's sake. Ask whether the design uses current technology or interaction patterns to make the product more useful, understandable, durable, or efficient.

### Usefulness

A useful product removes obstacles from the user's real job. Measure usefulness by task clarity, information availability, affordance quality, speed, error prevention, and fit to context.

### Aesthetic quality

Aesthetic quality is not decoration. In Rams' philosophy, the object must be coherent enough to be used repeatedly without irritation. Look for proportion, rhythm, alignment, material honesty, and calm hierarchy.

### Understandability

The product should explain itself through structure. Labels, affordances, hierarchy, and feedback should reduce the need for instruction.

### Unobtrusiveness

The design should not dominate the user's life or task. Remove self-advertising UI, excessive motion, unnecessary chrome, and ornamental claims.

### Honesty

Do not exaggerate capability, hide limitations, disguise ads as content, fake precision, or use visual weight to imply certainty that the product does not have.

### Longevity

Prefer durable patterns, stable tokens, maintainable components, and copy that will age well. Avoid trend-driven effects unless they directly serve comprehension or usefulness.

### Thoroughness

Check edge states, empty states, loading states, error states, keyboard/focus states, responsive behavior, copy consistency, and details that affect trust.

### Environmental responsibility

For software, include performance, device longevity, battery/network cost, data minimization, and whether the product encourages wasteful behavior. For physical products, include material, repairability, packaging, and lifecycle.

### As little design as possible

Remove anything that does not clarify, enable, protect, or honestly express the product. This is not austerity—it is prioritization.

## Common Pitfalls

1. **Confusing Rams with generic minimalism.** Less is only better when it preserves or improves usefulness.
2. **Praising aesthetics without utility.** A visually controlled object that fails the job is not good design.
3. **Adding principles as copy, not constraints.** The output must change decisions.
4. **Ignoring digital environmental impact.** Heavy animation, oversized assets, needless data collection, and slow pages matter.
5. **Forgetting honesty.** Design must not overpromise, fake certainty, or hide trade-offs.
6. **Skipping detail states.** Rams' "thorough" principle is where many AI-generated interfaces fail.

## Verification Checklist

- [ ] Artifact/context identified
- [ ] Evidence gathered or assumptions stated
- [ ] All ten principles considered
- [ ] Highest-impact changes prioritized
- [ ] At least one removal/restraint recommendation included
- [ ] Vague design language removed or grounded in evidence
- [ ] Export files written when requested
- [ ] Repo/app checks run if implementation files changed
