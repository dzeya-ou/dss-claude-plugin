---
name: governance-advisor
description: Use when the user asks how their foundation should evolve over time — whether to add a new token, reuse an existing one, or deprecate one — and how to keep the system maintainable. Triggers include "should I add a new token for this or reuse one", "when should I deprecate a token", "how do I review a change to my foundation", "how do we keep this from getting messy again". Assesses the change against reuse-vs-new criteria and growth risk, then recommends add/reuse/deprecate with the rule behind it and how to record the decision.
---

# Governance Advisor

Advise how the foundation should evolve — when to add a new token, when to reuse an existing one, when to deprecate — so the system stays clean over time instead of decaying, and recommend how to record the decision so it stays maintainable.

- **Use case:** UC-15
- **Journey:** J4 — Utility
- **Figma access:** read (optional)

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user faces a foundation-evolution decision — add / reuse / deprecate — or asks how to govern change over time. This skill advises; it does not mutate Figma. If the change is really a structural migration (renames, primitive/semantic restructure), route to `migrate-tokens` (UC-4). For a single concrete proposed change the user wants validated before making, hand to `review-decision` (UC-10).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, glossary) — the basis for reuse-vs-new judgment.
2. `methodology/token-naming` — to judge whether a "new" token is really a rename or duplicate.
3. `products/{layer}` — the target layer's token roles, usage rules, and failure modes.

## Preconditions

- The governance question or proposed change is known (else ask before advising).
- **Mode A:** a Figma file is connected (read) for real context on how the token is used today. **Mode B:** no Figma — the user describes the situation and current usage.

## Inputs

- The governance question or proposed change.
- Context on the current system: how the token is used today (or whether it is new), which layer, whether it varies by mode.
- Any existing decision log / governance process.

## Clarifying questions (ask before advising; never guess the current usage)

- What's the change or decision you're facing?
- How is this token used today, or is it new?
- Which layer, and does the value vary by mode (dark / density / breakpoints)?
- Do you have a decision log or governance process already, or none yet?

## Procedure

1. **Understand the situation.** Establish what the token is, how it's used today (or that it's new), and what the user is trying to achieve. Stop and ask if usage is unclear — never assume.
2. **Assess against criteria.** Weigh the proposed addition/change against reuse-vs-new criteria (does an existing token already carry this meaning?), growth risk (does adding this invite uncontrolled token sprawl?), and downstream impact, using `foundation-model` and the layer's knowledge.
3. **Recommend add / reuse / deprecate.** Give one recommendation with the rule behind it — reuse when an existing semantic token already means this; add only when the meaning is genuinely new; deprecate when a token is unused, duplicated, or superseded. Name the condition under which the opposite call would be right.
4. **Suggest a record.** Propose how to document the decision (what, why, when, who) so the system stays maintainable. If no process exists, offer a lightweight governance pattern (a decision log entry format, a reuse-first rule, a periodic review cadence).
5. **Route if needed.** If the change is really a migration → `migrate-tokens` (UC-4). If the user wants a specific proposed change validated → `review-decision` (UC-10).

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` (optional) — read how the token is used today for context (Mode A). Not required; Mode B works from the user's description.
- The assessment and recommendation are the model's own reasoning over the loaded knowledge — no tool.

## Output

- An add / reuse / deprecate recommendation with the rule behind it and the condition under which the other call would apply.
- A documentation suggestion — how to record the decision (and a lightweight governance pattern if none exists).
- A handoff when the change is a migration (UC-4) or needs formal validation (UC-10).

## Success criteria

- The recommendation prevents uncontrolled token growth and is defensible against the methodology, not arbitrary.
- The user knows how to record the decision so the next person understands it.
- The skill taught the reuse-vs-new reasoning, not just the verdict.

## Edge cases

- **Change is really a migration** → route to `migrate-tokens` (UC-4); this skill advises, it does not restructure.
- **User wants a specific change validated pre-emptively** → hand to `review-decision` (UC-10).
- **No governance process exists** → offer a lightweight pattern (decision-log format, reuse-first default, review cadence); don't assume the user has one.
- **Current usage unclear** → ask before recommending; a reuse-vs-new call depends on how the token is used today.

## Hands off to

`review-decision` (UC-10) — validate a specific proposed change · `migrate-tokens` (UC-4) — execute a restructure the advice implies.
