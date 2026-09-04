---
name: scope-foundation
description: Use when a user is starting a new design system and does not yet know which foundation layers to build or in what order. Triggers include "I'm starting a new design system, where do I start", "which foundation should I build first", "help me plan my design system foundations", "what tokens do I need for a new product". Collects product context, recommends which of the 8 layers to build and in what sequence, then hands the confirmed first layer to build-foundation-layer.
---

# Scope Foundation

Turn a user's new-product description into a recommended set of foundation layers and a build order, then confirm the first layer and hand off to the build flow — a plan and an obvious next step, not a blank canvas.

- **Use case:** UC-1
- **Journey:** J1 — Build-from-scratch
- **Figma access:** none

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user is beginning a new design system and the target layer is unknown. This skill is advisory only — it reads no Figma and writes nothing. If the user already has token values somewhere, do not produce a greenfield plan — re-route to J2 (`audit-foundation` UC-3, `migrate-tokens` UC-4, or `fill-foundation-layer` UC-5). Once a starting layer is confirmed, hand off to `build-foundation-layer` (UC-2).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — the family model: what each of the 8 layers controls and how the layers relate (dependencies, anchoring order).
2. `methodology/fit-and-defaults` — so the plan is framed as a system derived from this product, not a template to be installed. Keep reference counts and template totals out of the plan entirely.

## Preconditions

- An active session. Nothing else — no Figma connection is required.
- The user is greenfield (no existing values). If values exist → re-route to J2 (see *Edge cases*).

## Inputs

- Product context: what the user is building, platform(s) (web / iOS / Android), team size, timeline pressure.
- What already exists, if anything (usually nothing in this journey).

## Clarifying questions (ask before recommending; never guess the product's needs)

- What are you building, and for which platforms (web / iOS / Android)?
- Is this fully greenfield, or do some values already exist somewhere?
- What's forcing the timeline — do you need one layer now, or a full foundation?
- Which layers feel most urgent or most painful today?

## Procedure

1. **Intake.** Ask the clarifying questions; collect product context and constraints.
2. **Recommend layers.** From the 8 layers, recommend which are needed now vs later for this product and platform (e.g. a content-heavy web product prioritizes typography, spacing, layout, color; a marketing site may defer motion). Base the split on `foundation-model`, not a generic default.
3. **Recommend order.** Propose a build sequence and explain the dependencies — color and typography anchor most decisions; spacing and layout depend on density intent; radius, border, elevation, motion refine later. Present it as a recommendation the user can reorder.
4. **Confirm the starting layer** and hand off to `build-foundation-layer` (UC-2) for that layer.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

## Output

- A recommended set of layers (now vs later) and a build order, each with rationale tied to the user's product and platform.
- A confirmed starting layer and a direct handoff to `build-foundation-layer`.

## Success criteria

- The user leaves with a clear, ordered plan and an obvious next step.
- Recommendations reflect the stated product and platform, not a generic default.
- The plan describes layers and sequence, never token counts or a template's shipped size.
- The user can restate why the first layer comes first — the skill taught the sequencing, not just delivered it.

## Edge cases

- **User already has values** → this is not greenfield; re-route to J2 (`audit-foundation` UC-3, `migrate-tokens` UC-4, or `fill-foundation-layer` UC-5) instead of a from-scratch plan.
- **User wants everything at once** → confirm scope, warn about the effort of building all 8 in one session, and propose a phased order anyway.
- **Product context too thin to recommend** → ask one more targeted question rather than guessing the layer set.

## Hands off to

`build-foundation-layer` (UC-2) for the confirmed first layer · re-routes to `audit-foundation` (UC-3), `migrate-tokens` (UC-4), or `fill-foundation-layer` (UC-5) when values already exist (J2).
