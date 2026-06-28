# Rams Taste Skill

A Hermes-native design-analysis skill inspired by Dieter Rams' design philosophy.

Repo: https://github.com/musqulu/rams-design-skill

## What it is

`rams-taste` works almost exactly like the Hermes `taste` skill: it analyzes a website, app, screenshot, or product surface, extracts concrete design DNA, and turns it into guidance an AI agent can reuse.

The only difference is the extra final lens: after the Taste-style extraction, it adds Rams-inspired checks for usefulness, understandability, unobtrusiveness, honesty, longevity, detail quality, resource responsibility, and reduction.

So the flow is:

```text
Taste-style evidence capture
→ exact design tokens
→ system patterns
→ Taste DNA principles
→ Rams-inspired restraint/usefulness/honesty pass
→ exportable guidance for Hermes and coding agents
```

This is **inspired by Dieter Rams**, not an official Dieter Rams project and not a claim to reproduce his work exactly.

## How it works

When you ask Hermes to run this skill on a URL or product surface, the agent should:

1. Open the page or inspect the artifact.
2. Capture visual evidence with browser/screenshot tools.
3. Extract DOM/CSS evidence: colors, typography, spacing, radii, shadows, layout, density, components, copy, and states.
4. Build a **Design Map** with exact values.
5. Derive **Taste DNA**: concrete design principles with trigger, decision, reason, evidence, and trade-off.
6. Run a **Rams-inspired lens** over the same evidence:
   - Is it useful?
   - Is it understandable?
   - Is it unobtrusive?
   - Is it honest?
   - Will it last beyond trend effects?
   - Are detail states handled?
   - Is it wasteful in attention, data, network, battery, or materials?
   - What can be removed without reducing usefulness?
7. Export Markdown/JSON or repo guidance files like `DESIGN.md`, Cursor rules, Windsurf rules, Copilot instructions, `CLAUDE.md`, or `GEMINI.md`.
8. Run an anti-slop check so the output does not rely on vague words like "clean", "modern", or "polished" without evidence.

## What it produces

Default files:

- `{domain}-rams-taste.md`
- `{domain}-rams-taste.json`

Markdown sections:

- `Design Map`
- `Taste DNA`
- `Rams-Inspired Lens`
- `What to Remove`
- `Anti-patterns`
- `Implementation Notes for Hermes`

JSON fields:

- `source`
- `analyzedAt`
- `pagesAnalyzed`
- `tokens`
- `patterns`
- `tastePrinciples`
- `ramsInspiredLens`
- `antiPatterns`
- `implementationNotes`

## Install in Hermes Agent

Clone or copy this repo into your Hermes skills folder:

```bash
mkdir -p ~/.hermes/skills/creative
git clone https://github.com/musqulu/rams-design-skill ~/.hermes/skills/creative/rams-taste
```

Then load it in Hermes:

```text
/skill rams-taste
```

Example prompts:

```text
Run rams-taste on https://linear.app and write a DESIGN.md for my repo.
```

```text
Analyze this landing page like the Taste skill, but add a Rams-inspired pass on usefulness, honesty, and what to remove.
```

```text
Extract this app's design DNA and tell me what the Rams-inspired restraint pass would remove.
```

## Repo structure

```text
rams-design-skill/
├── SKILL.md
├── references/
│   ├── ten-principles.md
│   └── export-formats.md
├── templates/
│   └── review-template.md
└── examples/
    └── tiny-app-review.md
```

## Relationship to the Taste skill

Konrad's Hermes `taste` skill is a Hermes-native adaptation of the open-source Taste Skill pattern for evidence-based design DNA extraction. This repo follows the same shareable structure—`SKILL.md` plus compact references/templates/examples—and keeps the same core workflow.

The distinction is scope:

- `taste` extracts and ports the visual/design language of a reference.
- `rams-taste` extracts that same design language, then adds a Rams-inspired product-quality pass: usefulness, clarity, honesty, restraint, durability, detail, and reduction.

## Why this exists

AI coding agents often produce averaged-out interface work: decorative gradients, overconfident cards, unclear hierarchy, vague copy, and missing edge states.

This skill keeps the useful part of Taste—evidence-based design extraction—while adding a product-design gate that asks:

- What helps the user's real task?
- What explains itself without extra instruction?
- What overclaims or hides uncertainty?
- What is decorative noise?
- What will age badly?
- What detail states are missing?
- What can be removed?

## License

MIT. See `LICENSE`.

## Attribution

Dieter Rams' ten principles are a widely cited design philosophy associated with Rams' work at Braun and Vitsoe. This repository is an independent educational/agent-workflow interpretation inspired by that philosophy.
