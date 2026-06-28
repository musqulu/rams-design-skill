---
name: ramz
description: Hermes-native website/product design DNA extractor: captures visual and DOM evidence, maps exact design tokens, derives reusable design principles, and applies a Ramz lens inspired by Dieter Rams for usefulness, honesty, restraint, and reduction.
version: 1.1.0
author: Konrad Galan + Hermes Agent
license: MIT
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [design, ramz, visual-analysis, design-tokens, dieter-rams-inspired, browser, website-analysis]
    related_skills: [design-md, claude-design, popular-web-designs]
---

# Ramz — Hermes-Native Design DNA Extractor

## Overview

`ramz` reverse-engineers a website, app, screenshot, repo, or product concept into practical design guidance using evidence from screenshots, DOM/CSS, layout, copy, interaction states, and product context.

The skill first captures what is actually present: exact colors, typography, spacing, layout, density, copy, components, states, and implementation signals. It then turns those observations into a **Design Map**, reusable **Design DNA**, and a **Ramz lens**: usefulness, understandability, unobtrusiveness, honesty, longevity, detail quality, environmental/resource responsibility, and reduction.

Use it when the user wants concrete design guidance that says what to keep, what to clarify, what to make more honest, and what to remove.

This is **inspired by Dieter Rams' design philosophy**, not an official Dieter Rams project and not a claim to reproduce his work exactly. The principles are used as practical critique prompts for Hermes Agent and other AI coding agents.

## How Ramz Works

1. Capture visual and DOM evidence from the real artifact.
2. Measure concrete tokens instead of guessing from vibes.
3. Identify repeated system patterns.
4. Write design principles with trigger, decision, reason, evidence, and trade-off.
5. Apply the Ramz lens to find usefulness, honesty, restraint, detail, and reduction opportunities.
6. Export reusable guidance for humans and AI coding agents.
7. Run anti-slop checks so the final output avoids vague design adjectives without evidence.

## When to Use

Use this skill when the user asks Hermes to:

- analyze a website's design with a Ramz design lens
- extract design tokens and design DNA from a URL, then critique usefulness/honesty/clarity
- review a landing page, app, dashboard, or product concept through a Ramz philosophy
- decide what to remove from a UI
- create design guidance for an AI coding agent
- produce or update `DESIGN.md`, README design notes, `CLAUDE.md`, `GEMINI.md`, Cursor/Windsurf rules, or Copilot instructions
- build something in the style of a reference site, but less noisy and more product-focused

Do **not** use this skill for generic design commentary, business scraping, or content summarization.

## Core Rule

Every claim must connect:

```text
Observed evidence → Design decision → User/product consequence → Concrete guidance
```

For Ramz critique, every recommendation must connect:

```text
Principle lens → Observable evidence → Risk → Change
```

Avoid vague design adjectives like "clean", "modern", "sleek", "intuitive", "polished", "elegant", and "minimalist" unless they are quoted as generic language to avoid or immediately grounded in exact evidence.

## Hermes Tool Mapping

Use this Hermes-native tool approach:

| Task | Hermes tool |
|---|---|
| Open a URL | `browser_navigate(url)` |
| Inspect page structure | `browser_snapshot(full=true)` |
| Capture visual evidence | `browser_vision(question=...)` |
| Extract computed styles / DOM signals | `browser_console(expression=<JS>)` |
| Inspect imagery | `browser_get_images()` |
| Write reports / exports | `write_file`, `patch`, `read_file` |
| Validate output | `terminal` for grep/json/lint/build commands |

If the page is blocked by login/CAPTCHA/bot protection, say so and ask for screenshots or another accessible page.

## Workflow

### Phase 0 — Parse task, URL, and output target

1. Extract URL or artifact. Accept a live URL, screenshot, repo path, local app, or concept brief.
2. If a URL is provided, normalize it with `https://` if needed and derive `{domain}`.
3. Determine output folder. If in a repo, default to the current repo. If unclear, choose a safe generated output and state it.
4. Determine export target. Default to:
   - `{domain}-ramz.md`
   - `{domain}-ramz.json`
   - optionally `DESIGN.md` or `DESIGN-{domain}.md` if repo guidance is requested
5. Default crawl scope is one page. Inspect 2–3 same-domain pages only if the user asks for broader brand/product analysis.

### Phase 1 — Capture evidence with Hermes browser tools

For live URLs:

1. Navigate:

   ```text
   browser_navigate(url=<resolved URL>)
   ```

2. Snapshot accessibility tree:

   ```text
   browser_snapshot(full=true)
   ```

   Use it to detect wrong page, login wall, loading skeleton, CAPTCHA, or unhydrated content.

3. Capture visual evidence:

   ```text
   browser_vision(question="Describe the visible design system: colors, typography, spacing, layout, density, borders, radii, shadows, imagery, hierarchy, interaction affordances, and any signs of product restraint or noise. Be concrete.")
   ```

4. Extract computed DOM data using `browser_console(expression=...)`. Gather:
   - colors: backgrounds, text, borders, accents
   - type: families, sizes, weights, line heights, letter spacing
   - spacing: container widths, section gaps, card padding, density
   - shape/elevation: radii, border widths/colors, shadows
   - components: nav, buttons, inputs, cards, tables, modals
   - states: hover/focus/disabled/error/loading if observable
   - copy/product signals: claims, caveats, pricing, uncertainty, source labels

5. Use `browser_get_images()` if imagery or product photography affects the design language.

For repos or local apps, inspect files and run the app if needed. Review real screens, not only component names.

### Phase 2 — Design Map

Produce exact observed values:

1. Page background and surface colors
2. Primary, secondary, muted, and inverse text colors
3. Accent colors and where they appear
4. Link and CTA treatments
5. Font families and fallback stacks
6. Type scale and line-height rhythm
7. Font weights and letter spacing
8. Container widths and grid structure
9. Section spacing and vertical rhythm
10. Component padding and density
11. Border style, color, and width
12. Border radius scale
13. Shadow/elevation vocabulary
14. Navigation structure
15. Imagery style and placement
16. Motion/transition hints
17. Responsive/layout assumptions
18. Copy tone and product claims
19. Edge states if visible
20. Anything unusual that creates recognizable design character

Each point should include a value (`#hex`, `px`, `rem`, ratio, exact font name) or an explicit caveat.

### Phase 3 — Pattern extraction

Turn measurements into 5–8 system patterns:

- Pattern name
- Evidence from Design Map
- Product/design goal served
- What a generic implementation would have done instead

### Phase 4 — Design DNA

Create 3–4 principles. Each principle must include:

- **Principle** — short name
- **Trigger** — when an AI/designer should apply it
- **Decision** — imperative, concrete action
- **Reason** — why it works for this design
- **Evidence** — measured values / screenshot observations / DOM data
- **Trade-off / restraint** — what the design refuses to do

At least one principle must be explicitly a restraint principle.

### Phase 5 — Ramz Lens

Run the extracted design through `references/ten-principles.md`, but treat it as a compact lens rather than a separate essay.

For each relevant lens, write:

```text
Lens: usefulness | understandability | unobtrusiveness | honesty | longevity | thoroughness | environmental/resource responsibility | reduction
Evidence: <observed fact>
Risk: <what breaks or becomes noisy>
Change: <specific action>
```

You do not need to write a full page for all ten principles unless the user asks. Prioritize the 3–5 lenses that most improve the artifact.

Always include:

- one **usefulness** or **understandability** directive
- one **honesty** directive if the product makes claims, shows AI output, prices, ratings, confidence, or recommendations
- one **removal/reduction** directive

### Phase 6 — Final package

Create both:

1. A valid JSON object with:
   - `source`
   - `analyzedAt`
   - `pagesAnalyzed`
   - `tokens`
   - `patterns`
   - `designPrinciples`
   - `ramzLens`
   - `antiPatterns`
   - `implementationNotes`
2. A Markdown report with:
   - `## Design Map`
   - `## Design DNA`
   - `## Ramz Lens`
   - `## What to Remove`
   - `## Anti-patterns`
   - `## Implementation Notes for Hermes`

Default filenames:

- `{domain}-ramz.md`
- `{domain}-ramz.json`

If writing repo guidance, prefer:

- `docs/design/{source-domain}-ramz.md`
- `docs/design/{source-domain}-ramz.json`
- `DESIGN.md` or `DESIGN-{source-domain}.md`

Do not overwrite an existing `DESIGN.md` unless the user asks. Prefer a named variant and offer to merge.

### Phase 7 — Export targets

Use `references/export-formats.md` for templates. Hermes-preferred targets:

- **DESIGN.md** — concise source-of-truth design guidance
- **README design notes** — project-facing summary
- **Claude Code** — append `## Ramz Design Guidance` to `CLAUDE.md`
- **Cursor** — `.cursor/rules/ramz.mdc`
- **Windsurf** — `.windsurf/rules/ramz.md`
- **GitHub Copilot** — `.github/copilot-instructions.md`
- **Gemini/Antigravity** — append to `GEMINI.md`

### Phase 8 — Anti-slop audit

Run a real grep, not mental review:

```bash
grep -inE 'clean|modern|sleek|visually appealing|user-friendly|intuitive|seamless|\belegant\b|minimalist|polished|refined' <output>.md || true
```

If hits are positive descriptors, rewrite them with concrete evidence. If they appear as quoted generic language to avoid, they are allowed.

Validate JSON:

```bash
python3 -m json.tool <output>.json > /dev/null
```

If writing `DESIGN.md`, lint it when possible:

```bash
npx -y @google/design.md lint DESIGN.md
```

### Phase 9 — Final response

Keep final response short and grounded:

```text
Done.
Wrote:
- <domain>-ramz.md
- <domain>-ramz.json

Strongest Ramz finding: <lens>
→ <one concrete sentence>

Checks:
- JSON valid
- anti-slop grep passed / only allowed foil hits remain
- optional DESIGN.md lint result
```

## Common Pitfalls

1. **Making this only a Ramz checklist.** It should first capture evidence, measure tokens, identify patterns, write principles, then export guidance.
2. **Confusing Ramz restraint with empty minimalism.** Reduction is only good when it improves usefulness, clarity, honesty, or durability.
3. **Producing vibes instead of evidence.** If the sentence could be written without seeing the artifact, rewrite it.
4. **Copying a reference instead of translating it.** Port the decision logic, not brand identity.
5. **Ignoring honesty.** Claims, AI output, recommendations, pricing, and confidence need caveats and source visibility.
6. **Skipping edge states.** Thoroughness is where AI-generated interfaces often fail.
7. **Forgetting environmental/resource cost.** For software, page weight, battery, network, performance, and data collection are design issues.

## Verification Checklist

- [ ] Artifact/context identified
- [ ] Page/screenshot/repo evidence captured or limitations stated
- [ ] Design Map includes exact values
- [ ] Design DNA includes Trigger → Decision → Reason → Evidence → Trade-off
- [ ] Ramz lens adds usefulness/honesty/reduction guidance
- [ ] JSON written and validated when requested
- [ ] Markdown anti-slop grep passed or only allowed foil hits remain
- [ ] Export target written if requested
- [ ] If repo UI changed, build/test/browser-check completed
