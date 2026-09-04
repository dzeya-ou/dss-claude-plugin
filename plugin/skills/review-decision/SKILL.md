---
name: review-decision
description: Use when the user describes or pastes a foundation change they intend to make and wants it checked before acting. Triggers include "I want to change X — is that safe", "review this token change before I make it", "will this break my system", "is it ok if I edit this value". Validates the change against the layer's customization protocol, names the downstream impact, and suggests a safer alternative when the change is risky.
---

# Review Decision

Validate a change the user intends to make against the layer's customization protocol — classify it safe / needs-review / breaks-the-system, name what it affects downstream, and offer a safer alternative before the user acts.

- **Use case:** UC-10
- **Journey:** J3 — Advisory
- **Figma access:** read (optional)

> The global rules in the `dss-foundations` skill apply (never invent values, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user has a specific proposed change and wants it checked before making it — not when they want it executed. This skill never writes to Figma; it advises. If the user then wants the vetted change applied, hand to `migrate-tokens` (UC-4). If the question is open-ended ("what's the right way to…") rather than a concrete change, route to `methodology-qa` (UC-8) or `decision-support` (UC-9) instead.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `products/{layer}` — the layer's customization protocol (safe / needs-review / breaks-the-system), usage rules, failure modes.
2. `methodology/contrast-accessibility` — to name accessibility impact of the change. Compute the affected pairs from resolved values rather than asserting a ratio, and report the impact as information the user decides on (global rule 8) — a change that drops a pair below threshold is reported with the number, not blocked.
3. `methodology/fit-and-defaults` — judge the change against the model and the layer's structural invariants, never against a reference configuration's counts.
4. `methodology/token-naming` — to catch naming/aliasing consequences.

## Preconditions

- The user has a concrete change in mind (a value, a rename, a structural edit) — not a vague question.
- **Mode A:** a Figma file is connected (read) so current state can be confirmed. **Mode B:** the user pastes current + proposed values.
- The target layer is known or inferable from the change.

## Inputs

- The proposed change: what token/value/structure, from what to what.
- The current state (Figma connection or pasted values).
- The goal — what the user is trying to achieve with the change.

## Clarifying questions (ask before judging; never guess the current or proposed value)

- What exactly is the change — which token, current value/structure, and proposed value/structure?
- What are you trying to achieve with it?
- Which layer does this touch, and might it affect other layers?
- Should I read your Figma file for current state, or are the pasted values complete?

## Procedure

1. **Understand current + proposed state.** Confirm both the current value/structure and the intended change. If either is missing, ask — never assume a value.
2. **Classify against the customization protocol.** Using `products/{layer}`, place the change in one of three bands:
   - **Safe** — within the layer's allowed customization; no downstream breakage.
   - **Needs review** — allowed but with consequences the user must accept (e.g. shifts a semantic role, affects a mode).
   - **Breaks the system** — violates the model (e.g. editing a primitive that many semantics alias, collapsing a required role).
3. **Name the downstream impact.** Spell out what the change touches: accessibility (contrast, focus, reduced-motion — per `methodology/contrast-accessibility`), dev handoff (does it change the code contract), and naming/aliasing (does it orphan or mislabel tokens — per `methodology/token-naming`).
4. **Verdict + safer alternative.** State the band plainly, list the impacts, and — if needs-review or breaks-the-system — propose a safer way to reach the user's goal (e.g. add a semantic override instead of editing the primitive). Offer the relevant handoff.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — optional; confirm current state before judging (Mode A). Skipped in Mode B (pasted values).
- Classification and impact analysis are the model's own reasoning over the loaded knowledge — no tool.

## Output

- A verdict: **safe / needs-review / breaks-the-system**.
- The downstream impact named across accessibility, handoff, and naming.
- A safer alternative when the change is risky, plus a handoff to execute the vetted change.

## Success criteria

- The user knows the consequences before acting; a risky change is caught pre-emptively, not after it breaks the system.
- The verdict cites the layer's actual protocol rule, not generic caution.
- The user understands *why* — the skill taught the rule, not just the ruling.

## Edge cases

- **Change spans layers** → include cross-layer impact and hand to `consistency-check` (UC-7).
- **Accessibility impact is the crux** → hand to `accessibility-audit` (UC-6) for the full contrast/WCAG check rather than estimating.
- **Insufficient context** (value or goal unclear) → ask before judging; never rule on an assumed value.
- **User wants it applied after approval** → this skill does not write; hand to `migrate-tokens` (UC-4) for safe execution.

## Hands off to

`accessibility-audit` (UC-6) for accessibility impact · `migrate-tokens` (UC-4) to execute a safe change · `consistency-check` (UC-7) when the change spans layers.
