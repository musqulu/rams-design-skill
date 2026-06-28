# Rams Design Skill

A shareable AI-agent skill that turns Dieter Rams' ten principles of good design into a practical product/UI review workflow.

Use it to make AI-built products more useful, understandable, honest, restrained, durable, detailed, and resource-conscious.

## What it does

This repo packages a `SKILL.md` for Hermes Agent-style skills, plus references and templates that can be adapted for other agent tools.

The skill helps an agent:

- review a website, app, prototype, feature, or product idea using Rams' ten principles
- turn each principle into evidence-based critique rather than vague aesthetic opinion
- prioritize concrete changes
- write reusable design guidance for a repo (`DESIGN.md`, `CLAUDE.md`, Cursor rules, Windsurf rules, Copilot instructions, `GEMINI.md`)
- run an anti-slop audit against generic design language

## The ten principles used

Dieter Rams' principles are commonly summarized as:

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

The skill operationalizes these as a scorecard: `Principle → Observable evidence → User/product consequence → Concrete change`.

## Install in Hermes Agent

Copy or clone this repo into your Hermes skills folder:

```bash
mkdir -p ~/.hermes/skills/creative
cp -R rams-design-skill ~/.hermes/skills/creative/rams-design
```

Then load it in Hermes:

```text
/skill rams-design
```

Or ask naturally:

```text
Review this landing page through Rams' ten principles: https://example.com
```

## Install in Claude Code or other skill-based agents

The repo is intentionally simple:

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

For Claude Code-style skills, copy the folder into your skills directory and ensure the agent can read `SKILL.md`.

For Cursor/Windsurf/Copilot/Gemini, use `references/export-formats.md` to generate a project-specific rule file.

## Example prompts

```text
Use the Rams design skill to review this dashboard screenshot. Give me the top 5 changes.
```

```text
Create a DESIGN.md for this repo based on Dieter Rams' ten principles.
```

```text
Review this product idea through Rams' honesty, usefulness, and as-little-design-as-possible principles.
```

```text
Run a Rams anti-slop pass on this landing page and tell me what to remove.
```

## Relationship to the Taste skill

Konrad originally used a Hermes-native `taste` skill inspired by the open-source design-skill pattern from the Taste Skill ecosystem, including repositories such as:

- `senlindesign/taste-skill` — Claude Code skill for reverse-engineering website design taste
- `Leonxlnx/taste-skill` — MIT-licensed Taste Skill fork/implementation

This repo follows a similar shareable structure—`SKILL.md` plus compact references/templates—but it does **not** copy those projects' contents. It adapts the format to a different design philosophy: Rams' principles as a reusable critique and implementation gate.

## Why this exists

AI coding agents often default to averaged-out interface patterns: decorative gradients, overconfident cards, vague copy, and missing edge states. Rams' principles provide a durable counterweight:

- usefulness before ornament
- understanding before novelty
- honesty before persuasion
- restraint before visual self-advertising
- detail quality before demo-only screens

## License

MIT. See `LICENSE`.

## Attribution

Dieter Rams' ten principles are a widely cited design philosophy associated with Rams' work at Braun and Vitsoe. This repository is an independent educational/agent-workflow interpretation of those principles.
