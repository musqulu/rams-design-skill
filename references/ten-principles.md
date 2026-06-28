# Rams-Inspired Ten-Principle Lens — Agent Scorecard

Use this reference as a practical scorecard inspired by Dieter Rams' design philosophy. Do not quote the principles as decoration; use them to make decisions.

## Scoring scale

- **Strong** — The artifact demonstrates the principle through visible structure, behavior, or product logic.
- **Adequate** — The principle is mostly served, with minor issues or missing edge-state detail.
- **Weak** — The artifact works against the principle or relies on explanation instead of design.
- **Unknown** — There is not enough evidence; state what must be inspected.

## 1. Good design is innovative

**Review question:** Does the design use current materials, technology, or patterns to improve the user's actual task, or is it novelty pasted on top?

**Look for:** useful automation, reduced steps, better feedback, clearer comparison, better accessibility, better defaults.

**Red flags:** decorative AI, unnecessary 3D, trend effects, novelty interactions that slow the task.

**Change pattern:** Keep innovation only where it makes the product more useful, understandable, or durable.

## 2. Good design makes a product useful

**Review question:** Can the intended user complete the core job faster, with fewer errors, and with the right information at the right time?

**Look for:** clear primary action, relevant information hierarchy, error prevention, context-aware defaults, accessible controls.

**Red flags:** unclear CTA, vanity content above task content, hidden constraints, feature clutter.

**Change pattern:** Move task-critical information and actions closer together; remove content that does not support the job.

## 3. Good design is aesthetic

**Review question:** Does the artifact have coherent proportion, rhythm, material/visual consistency, and enough calm to be used repeatedly?

**Look for:** aligned grids, consistent spacing, deliberate type scale, calm color roles, purposeful imagery.

**Red flags:** arbitrary gradients, inconsistent radii, competing accents, cramped hierarchy, visual noise.

**Change pattern:** Reduce competing visual systems; assign each token a job.

## 4. Good design makes a product understandable

**Review question:** Does the design explain what it is, what it can do, what state it is in, and what happens next?

**Look for:** self-explanatory layout, visible affordances, clear labels, progressive disclosure, feedback after actions.

**Red flags:** icon-only controls without labels, ambiguous states, unclear navigation, marketing copy replacing instructions.

**Change pattern:** Make structure carry meaning before adding explanation.

## 5. Good design is unobtrusive

**Review question:** Does the design support the user's task without demanding unnecessary attention?

**Look for:** quiet surfaces, reserved accent use, restrained motion, controls that recede until needed.

**Red flags:** constant banners, noisy animations, self-promotional empty states, excessive chrome.

**Change pattern:** Remove elements that advertise the interface rather than support the user.

## 6. Good design is honest

**Review question:** Does the design represent capability, uncertainty, price, source, sponsorship, and limitations truthfully?

**Look for:** transparent status, visible caveats, clear pricing, real previews, no fake precision.

**Red flags:** exaggerated claims, hidden costs, confidence theatre, fake scarcity, misleading hierarchy.

**Change pattern:** Make limitations and uncertainty visible at the decision point.

## 7. Good design is long-lasting

**Review question:** Will this still feel usable and maintainable after the current trend cycle?

**Look for:** stable layout patterns, durable typography, maintainable components, copy that avoids hype.

**Red flags:** trend-only styling, fragile custom components, novelty copy, overfitted animations.

**Change pattern:** Prefer durable defaults and reserve novelty for moments where it improves comprehension.

## 8. Good design is thorough down to the last detail

**Review question:** Do edge states and small details preserve trust?

**Look for:** loading, empty, error, offline, focus, hover, disabled, responsive, localization, and permission states.

**Red flags:** broken keyboard flow, unlabeled controls, inconsistent copy, layout jumps, missing empty states.

**Change pattern:** Fix the state that users see when the system is stressed, not only the ideal path.

## 9. Good design is environmentally friendly

**Review question:** Does the product reduce waste of materials, energy, data, attention, and device resources?

**For software, look for:** performance, small assets, low network use, battery-conscious motion, data minimization, device longevity.

**For physical products, look for:** repairability, material restraint, packaging, durability, end-of-life plan.

**Red flags:** heavy pages, needless tracking, disposable hardware assumptions, dark patterns that increase consumption.

**Change pattern:** Remove weight and waste that do not improve the user's outcome.

## 10. Good design is as little design as possible

**Review question:** What can be removed without reducing usefulness, clarity, honesty, or delight rooted in function?

**Look for:** essential controls, fewer competing elements, clear hierarchy, restrained expression.

**Red flags:** ornament as proof of quality, duplicate explanations, extra panels, decorative motion, unnecessary options.

**Change pattern:** Remove until the product's purpose becomes easier to perceive; stop before meaning or usefulness is lost.

## Output template

```markdown
## Principle: <name>

Score: Strong | Adequate | Weak | Unknown
Evidence: <observable fact>
Risk: <user/product consequence>
Change: <specific action>
```
