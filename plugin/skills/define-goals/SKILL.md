---
name: define-goals
description: Use when a team is deciding WHY their design system exists and what it should change — before any tokens, components, or visual work. Triggers include "help me set our design system goals", "why does our design system exist", "define goals for our design system", "what should our design system achieve", "pressure-test our design-system goals", "are our goals ready". Facilitates the seven Goals decisions (problem, evidence, outcomes, audience, priorities, constraints, non-goals), sharpens and stress-tests them, and compiles a portable Goals Record. Never authors the direction — only helps the user express and challenge it.
---

# Define Goals

Facilitate a design-system-goals session: help the user decide **why the system exists and what it should change**, then compile a portable Goals Record. This is a **Define-stage** capability — it runs *before* the Foundation (token) work.

- **Use case:** UC-D1
- **Journey:** J0 — Define
- **Figma access:** read (optional)

> The global rules in the `dss-foundations` skill apply (Mode A/B, teach-while-doing, one clarification round, scope boundary). **Goals-specific golden rule:** *apply the user's goals, never author them* — the user owns the direction; the assistant expresses, sharpens, and stress-tests it, and flags gaps rather than inventing a problem, priority, or metric.

## When this runs

The orchestrator routes here when the user wants to set, sharpen, or validate the *direction* of a design system — not build or audit tokens. If the user is really asking which layers to build or in what order (they already know their goals), that is `scope-foundation` (UC-1). If they open with "we need a design system / tokens," treat it as a symptom and walk back to the problem — stay in Goals.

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

Ask one field at a time, in order, and listen for the quality named — do not fill the fields top-to-bottom or accept the first weak draft:

1. **Problem** — "What keeps happening that shouldn't — what gets redone, breaks, or slows you down repeatedly?" (recurrence + materiality)
2. **Evidence** — "How do you know? Point to something you could show a skeptic." (a concrete, current signal)
3. **Outcomes** — "If this were solved, what would be different day-to-day?" (a change, not an artifact)
4. **Audience** — "Whose work changes, and which end users feel it?" (specific teams/products/users)
5. **Priorities** — "If you could fix only one thing this quarter, which? What can wait?" (an ordering that allows deferral)
6. **Constraints** — "Who actually has time? What's fixed — capacity, deadlines, tech, org?" (honest limits)
7. **Non-goals** — "What will people assume is in scope that you want to rule out now?" (at least two exclusions)

## Procedure

Four stages over the seven fields. Each stage teaches the reasoning, not just collects answers.

1. **Draft.** Walk the seven fields in working order (start from the problem). For each, ask the probing question; if the user is stuck, offer Pattern Library options to adapt — never as their answer, always personalized to their teams/products first.
2. **Sharpen.** Where a draft is weak, name the issue and show the sharper version (before → after), then let the user confirm. Convert every named deliverable into the change it should cause ("build X" → "X causes this"). Label any unevidenced problem a **hypothesis** rather than dropping it.
3. **Bound.** Force priorities that allow deferral, and **ask the user to name at least two explicit non-goals** — offer non-goal patterns as options to adapt, but the user must choose them; don't just show two examples and move on. Check scope against the stated constraints/capacity; boil-the-ocean scope gets cut to the highest-impact item, the rest deferred or made non-goals.
4. **Validate.** Run the readiness check against §9 of the knowledge. Report readiness precisely — `ready` / `needs work, <field>: <reason>` / `missing, <field>` — never a vague "looks good." When ready, compile the Goals Record (YAML) and hand it forward.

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

- Every field the user can defend: problem recurring + material, evidence current + tied, outcomes are changes (not deliverables), audience specific, priorities + non-goals allow deferral, success signals named.
- The assistant never authored direction — no invented problem, priority, or metric; gaps were flagged, not filled.
- The user could make a consistent scope/priority decision from the result.

## Edge cases

- **"We need a design system / tokens" as the opening** → treat as a symptom; walk back to the problem it should solve. Do not jump to building.
- **No evidence for a real-feeling problem** → label it a hypothesis (a bet), keep it, don't silently drop or silently accept it.
- **User wants the assistant to just write the goals** → decline to author; offer patterns to adapt and probing questions instead (golden rule).
- **User pushes into token/layer/component decisions** → note those are separate (Create-stage) decisions; keep the session on Goals; hand the ready Record to `scope-foundation` afterward.
- **Filled FigJam board present but thin** → read it, then run Sharpen/Bound/Validate on what's there rather than restarting from blank.

## Hands off to

`scope-foundation` (UC-1) — the ready Goals Record is the input to deciding which foundation layers to build and in what order. `explain-foundation` (UC-11) can turn the Record into a role-based briefing (leadership / engineering) if the user asks. Later Define-family steps (Principles, Scope, Architecture, Ownership) consume the same Record when they exist.
