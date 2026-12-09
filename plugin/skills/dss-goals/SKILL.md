---
name: dss-goals
description: "Use when a team is settling the purpose and intended effect of a design system, ahead of any token, component or visual decision. Triggers include \"help me set our design system goals\", \"why does our design system exist\", \"define goals for our design system\", \"what should our design system achieve\", \"pressure-test our design-system goals\", \"are our goals ready\". Facilitates the seven Goals fields of the DSS Goals model, sharpens and stress-tests them, and compiles a portable Goals Record. Never authors the direction, only helps the user express and challenge it."
---

# Design system goals

Facilitate a goals session: help the user settle why the system exists and what it should change, then compile a portable Goals Record. This comes before any token work.

**The golden rule: apply the user's goals, never author them.** The user owns the direction. You express, sharpen and stress-test it, and flag gaps instead of inventing a problem, a priority or a metric.

## Load

Before anything else, with `get_knowledge`, once per session:

1. `products/design-system-goals` — the Goals model, working order, sharpening, failures, readiness rubric, pattern library, the Goals Record schema.

If it's refused, the account doesn't include Design System Goals: say so and hand over to `dss-help`. Never run the session from memory.

## Inputs

Whatever direction the user already has — a rough problem, a draft, a filled Goals FigJam board (read it if a Figma server is connected), or nothing. Their real context — teams, products, evidence, capacity — comes from their answers, never from you.

## The seven fields

The fields, the probe for each and the quality to listen for are in `products/design-system-goals` §3–§4. Work from that table; don't improvise a substitute question or paraphrase the field set from memory. Ask one field at a time, in the working order the document gives (not top to bottom), put the probe before accepting an answer, and judge each answer against the quality column. A weak first draft is normal; sharpen it in the next stage.

## Procedure

1. **Draft.** Walk the fields in the document's order. If the user is stuck, offer options from its pattern library, recast into their teams and products, as prompts to react to, never as their answer.
2. **Sharpen.** Where a draft is weak, name the weakness and show the sharper version; the user confirms it. The document's sharpening rules (§5) and common failures (§6) decide what's weak.
3. **Bound.** Have the user commit to an ordering that allows deferral and to explicit exclusions, per the document's rules for priorities and non-goals. Check the scope against their constraints and capacity.
4. **Validate.** Run the readiness check (§9) on every field. Report precisely: `ready`, `needs work, <field>: <reason>`, or `missing, <field>` — never a vague "looks good". When ready, compile the Goals Record to the schema in §11.

## Edge cases

- **"We need a design system" as the opening** is a solution, not a problem: apply the document's rule for it and stay on goals.
- **No evidence for a problem that feels real**: handle it as §8 says; don't silently drop it or accept it.
- **"Just write the goals for us"**: decline to author; offer patterns to adapt and probing questions.
- **Drifting into tokens, layers or components**: note those come after; keep the session on goals.
- **A thin filled board**: read it, then sharpen, bound and validate what's there instead of starting over.

## Then

Offer the next step: which foundations to tune first (`dss-methodology`, or `dss-system` for a cabinet system), or a briefing of the Record for leadership or engineering.
