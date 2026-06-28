# Ramz design skill

A Hermes-native design-analysis skill that turns a website, app, screenshot, or product surface into evidence-based design guidance with a product-quality lens inspired by Dieter Rams' design philosophy.

Repo: https://github.com/musqulu/ramz-design-skill

## What it is

`ramz` helps an AI agent understand why an interface works, what design decisions create that effect, and what should be kept, changed, or removed.

It does not produce generic design commentary. It inspects the actual artifact, extracts concrete evidence, and converts that evidence into reusable guidance for humans and coding agents.

The skill focuses on:

- exact design tokens: colors, typography, spacing, radii, shadows, layout, density, copy, and UI states
- system patterns: repeated choices that define the product's visual and interaction language
- design principles: when to use a pattern, why it works, and what trade-off it accepts
- a Ramz lens: usefulness, understandability, unobtrusiveness, honesty, longevity, detail quality, resource responsibility, and reduction
- exportable guidance: Markdown, JSON, `DESIGN.md`, Cursor rules, Windsurf rules, Copilot instructions, `CLAUDE.md`, or `GEMINI.md`

This is **inspired by Dieter Rams**, not an official Dieter Rams project and not a claim to reproduce his work exactly.

## How it works

When you ask Hermes to run `ramz` on a URL, screenshot, local app, repo, or product concept, the agent should:

1. Identify the artifact and the intended output.
2. Open the page, screenshot, app, or relevant files.
3. Capture visual evidence with browser/screenshot tools.
4. Extract DOM/CSS or implementation evidence: colors, typography, spacing, radii, shadows, layout, density, components, copy, and visible states.
5. Build a **Design Map** with exact values and caveats where values are not observable.
6. Derive **Design DNA**: practical principles with trigger, decision, reason, evidence, and trade-off.
7. Run the **Ramz lens** over the evidence:
   - Is it useful?
   - Is it understandable?
   - Is it unobtrusive?
   - Is it honest about limits, uncertainty, pricing, AI output, or claims?
   - Will it last beyond trend effects?
   - Are detail states handled?
   - Is it wasteful in attention, data, network, battery, or materials?
   - What can be removed without reducing usefulness?
8. Export Markdown/JSON or repo guidance files.
9. Run an anti-slop check so the output does not rely on vague words like "clean", "modern", or "polished" without evidence.

## What it produces

Default files:

- `{domain}-ramz.md`
- `{domain}-ramz.json`

Markdown sections:

- `Design Map`
- `Design DNA`
- `Ramz Lens`
- `What to Remove`
- `Anti-patterns`
- `Implementation Notes`

JSON fields:

- `source`
- `analyzedAt`
- `pagesAnalyzed`
- `tokens`
- `patterns`
- `designPrinciples`
- `ramzLens`
- `antiPatterns`
- `implementationNotes`

## Install in Hermes Agent

Clone or copy this repo into your Hermes skills folder:

```bash
mkdir -p ~/.hermes/skills/creative
git clone https://github.com/musqulu/ramz-design-skill ~/.hermes/skills/creative/ramz
```

Then load it in Hermes:

```text
/skill ramz
```

Example prompts:

```text
Run ramz on https://linear.app and write a DESIGN.md for my repo.
```

```text
Analyze this landing page with the Ramz lens: extract the design system, then tell me what to clarify, make more honest, or remove.
```

```text
Extract this app's design DNA and turn it into Cursor rules for future UI work.
```

## Repo structure

```text
ramz-design-skill/
├── SKILL.md
├── references/
│   ├── ten-principles.md
│   └── export-formats.md
├── templates/
│   └── review-template.md
└── examples/
    └── tiny-app-review.md
```

## Why this exists

AI coding agents often produce averaged-out interface work: decorative gradients, overconfident cards, unclear hierarchy, vague copy, and missing edge states.

`ramz` gives the agent a stricter product-design workflow:

- observe first
- measure concrete design choices
- explain the consequence for the user
- preserve useful patterns
- remove decorative or misleading noise
- make claims, AI output, recommendations, and limits more honest
- turn the result into reusable guidance that future agent runs can follow

## License

MIT. See `LICENSE`.

## Attribution

Dieter Rams' ten principles are a widely cited design philosophy associated with Rams' work at Braun and Vitsoe. This repository is an independent educational/agent-workflow interpretation inspired by that philosophy.
