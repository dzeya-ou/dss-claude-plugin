---
name: define-goals
description: Use when a team is settling the purpose and intended effect of a design system, ahead of any token, component, or visual decision. Triggers include "help me set our design system goals", "why does our design system exist", "define goals for our design system", "what should our design system achieve", "pressure-test our design-system goals", "are our goals ready". Facilitates the seven Goals fields defined in the DSS Goals model, sharpens and stress-tests them, and compiles a portable Goals Record. Never authors the direction — only helps the user express and challenge it.
---

# Define Goals

Facilitate a design-system-goals session: help the user settle the system's purpose and its intended effect, then compile a portable Goals Record. This is a **Define-stage** capability — it runs *before* the Foundation (token) work.

- **Use case:** UC-D1
- **Journey:** J0 — Define
- **Figma access:** read (optional)

> The global rules in the `dss-foundations` skill apply (Mode A/B, teach-while-doing, one clarification round, scope boundary). **Goals-specific golden rule:** *apply the user's goals, never author them* — the user owns the direction; the assistant expresses, sharpens, and stress-tests it, and flags gaps rather than inventing a problem, priority, or metric.

## When this runs

The orchestrator routes here when the user wants to set, sharpen, or validate the *direction* of a design system — not build or audit tokens. If the user is really asking which layers to build or in what order (they already know their goals), that is `scope-foundation` (UC-1). An opening that names the system itself, or its tokens, as the thing they need is a solution talking; handle it per the doc and keep the session on Goals.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `products/design-system-goals` — the Goals model, working order, sharpening, failures, readiness rubric, pattern library, the Goals Record schema.

## Preconditions

- **Mode A:** the user has a filled (or partly filled) Goals FigJam board connected — read it to see their current answers. **Mode B:** no board — facilitate in chat; the user types answers, or pastes a draft.
- Nothing else — this is a candidate entry point; a user can start with zero prior work.

## Inputs

- Whatever direction the user already has (a rough problem, a draft, a filled board), or nothing.
- Their real context — teams, products, evidence, capacity — surfaced through the clarifying questions. The assistant never supplies these.

## Clarifying questions (ask in working order; accept an answer only after the probe)

The seven fields, the probe to ask for each, and the quality to listen for are in
`products/design-system-goals` §3–§4. Work from that table — do not improvise a
substitute question and do not paraphrase the field set from memory.

Ask **one field at a time, in the working order the doc gives** (which is not
top-to-bottom), put the field's probe to the user before accepting any answer,
and judge each answer against the quality column. A first weak draft is normal —
sharpen it in the next stage rather than accepting it here.

## Procedure

Four stages over the seven fields. Each stage teaches the reasoning, not just collects answers.

1. **Draft.** Walk the fields in the doc's working order, putting each probe to the user. If they are stuck, offer options from the doc's pattern library to adapt — as prompts to react to, never as their answer, and always re-cast into their own teams and products first.
2. **Sharpen.** Where a draft is weak, name the specific weakness and show the sharper version, then let the user confirm it. Apply the doc's sharpening rules (§5) and its catalogue of common failures (§6) — those decide what counts as weak and what the sharper form looks like.
3. **Bound.** Make the user commit to an ordering that permits deferral and to explicit exclusions, per the doc's rules for priorities and non-goals. Patterns may be offered as options; the user must choose. Check the resulting scope against their stated constraints and capacity.
4. **Validate.** Run the readiness check in §9 against every field. Report the verdict precisely — `ready` / `needs work, <field>: <reason>` / `missing, <field>` — never a vague "looks good." When ready, compile the Goals Record to the schema in §11 and hand it forward.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — optional, Mode A only: read the user's filled Goals FigJam board to see their current field answers. This skill **never writes to Figma** — it facilitates in chat and outputs a text record.
- Facilitation and the Goals Record are the model's own output over the loaded knowledge — no other tool.

## Output

- A stress-tested set of seven goals fields, sharpened with the user.
- A precise readiness verdict per the rubric.
- When ready, the compiled **Goals Record** (YAML per the knowledge schema) — the portable output the user shares with the team and carries into later steps.
- An offer to route onward (see Hands off to).

## Success criteria

- Every field clears the quality bar its row sets in the doc, and the user can defend it in their own words.
- The assistant never authored direction — no invented problem, priority, or metric; gaps were flagged, not filled.
- The user could make a consistent scope/priority decision from the result.

## Edge cases

- **"We need a design system / tokens" as the opening** → that is a solution, not a problem. Apply the doc's rule for openings of this shape and stay in Goals rather than jumping to building.
- **No evidence for a real-feeling problem** → handle it the way §8 prescribes; neither silently drop the problem nor silently accept it as established.
- **User wants the assistant to just write the goals** → decline to author; offer patterns to adapt and probing questions instead (golden rule).
- **User pushes into token/layer/component decisions** → note those are separate (Create-stage) decisions; keep the session on Goals; hand the ready Record to `scope-foundation` afterward.
- **Filled FigJam board present but thin** → read it, then run Sharpen/Bound/Validate on what's there rather than restarting from blank.

## Hands off to

`scope-foundation` (UC-1) — the ready Goals Record is the input to deciding which foundation layers to build and in what order. `explain-foundation` (UC-11) can turn the Record into a role-based briefing (leadership / engineering) if the user asks. Later Define-family steps (Principles, Scope, Architecture, Ownership) consume the same Record when they exist.
