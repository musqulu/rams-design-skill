# Example — Tiny App Review

This example shows the expected level of specificity. It is intentionally short.

## Artifact

A dashboard card that shows "AI Confidence: 97%" for an automatically classified sales lead, with a bright gradient border, animated sparkle icon, and no explanation of model source or uncertainty.

## One-line verdict

The card fails the Rams-inspired honesty lens because it uses visual confidence and fake precision without showing evidence, source, or uncertainty.

## Highest-impact changes

1. Replace `97%` with a confidence band and source explanation — Principle: honest; consequence: users stop treating a weak model signal as fact.
2. Remove sparkle animation and gradient border — Principle: unobtrusive; consequence: attention returns to the decision and its evidence.
3. Add `Why this lead?` evidence bullets and a `Last updated` timestamp — Principle: understandable and thorough; consequence: users can verify the signal before acting.

## Design Directives

- When showing AI output, expose evidence and uncertainty at the decision point, because honest design must not imply more certainty than the system has.
- When a component influences action, give visual weight to the user's next decision rather than to the system's self-presentation.
- When using automation, include stale, error, and low-confidence states, because thorough design protects trust when the system is stressed.

## What to remove

- Remove sparkle animation; it advertises the feature instead of clarifying the decision.
- Remove the gradient border; it creates confidence theatre without adding information.
