---
name: onboard-foundation
description: Use when a new designer or developer needs a guided introduction to an existing foundation. Triggers include "onboard me to this design system", "explain how to use our foundation", "I'm new — what tokens do I use and what do I avoid", "get me up to speed on our tokens". Asks the person's role, then gives a role-shaped tour of the actual system — what each layer controls, the tokens they'll use most, what to avoid, and (for developers) how tokens map to code.
---

# Onboard Foundation

Give a new team member a role-shaped tour of the user's foundation so they can contribute quickly — what each relevant layer controls, the tokens they'll use most, common mistakes to avoid, and (for developers) how tokens map to code — then route deeper questions onward.

- **Use case:** UC-16
- **Journey:** J4 — Utility
- **Figma access:** read (optional)

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when someone new to an existing foundation needs to get up to speed. This skill is read-only — it never writes to Figma. It overlaps with `explain-foundation` (UC-11): use `explain-foundation` for a briefing *about* the system aimed at a stakeholder to persuade/inform; use this skill for a hands-on tour that makes a newcomer *productive on* the system. If the person really wants a methodology answer, hand to `methodology-qa` (UC-8); if they need the code contract, hand to `generate-handoff` (UC-12).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (what each layer controls, alias rule, modes, glossary).
2. `products/{layer}` — for each layer the newcomer will work with (token architecture, the most-used tokens, usage rules, failure modes to warn about).
3. `methodology/dev-handoff` — only for developer onboarding (how tokens map to code).

## Preconditions

- **Mode A:** a Figma file is connected (read) so the tour is about the actual system. **Mode B:** no Figma — take pasted values, or give a general orientation to the methodology.
- The person's role is known, or asked first (a designer, developer, and PM each need a different tour).

## Inputs

- The role of the person onboarding (designer / developer / PM).
- Access to the system — a connected Figma file or pasted token values (Mode B may be a general orientation with no values).
- Optionally, which layers they need to work with first.

## Clarifying questions (ask before touring; a developer and a PM need different tours)

- What's your role — designer, developer, or PM?
- Which layers do you need to work with first, or should I cover the whole foundation?
- Should this be grounded in your actual tokens, or a general orientation?

## Procedure

1. **Establish role and scope.** Ask the clarifying questions. Role selects the register; the named layers select which `products/{layer}` files to load. If role is unstated, ask — do not default.
2. **Read the system.** Mode A: read the relevant collections, variables, and modes, resolving alias chains. Keep any token values used to illustrate the tour clearly marked as examples read from the file — never presented as invented or fixed values. Mode B: use pasted values, or proceed with a general orientation if none.
3. **Give the role-shaped tour** — grounded in the actual tokens where available:
   - **Designer** — what each relevant layer controls, the tokens they'll reach for most, and the common mistakes to avoid (e.g. reaching for a primitive where a semantic exists).
   - **Developer** — the above plus how tokens map to code (mode selectors, alias resolution), drawing on `methodology/dev-handoff`.
   - **PM** — what the foundation guarantees and the vocabulary to use with the team; less token detail, more what-it-buys.
4. **Answer follow-ups and route.** Take questions; send methodology questions to `methodology-qa` (UC-8) and code-contract requests to `generate-handoff` (UC-12).

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read the system so the tour reflects the user's actual tokens (Mode A; optional). No write tool — this skill never mutates the file.
- The tour itself is the model's own output over the loaded knowledge — no tool.

## Output

- A role-tailored walkthrough of the user's foundation: what each relevant layer controls, the most-used tokens, what to avoid, and (developers) how tokens map to code.
- Follow-up answers, with routing to `methodology-qa` (UC-8) or `generate-handoff` (UC-12) for deeper questions.

## Success criteria

- The newcomer knows which tokens to use, what to avoid, and where to go next — without a human walkthrough.
- The tour is grounded in the user's actual system (Mode A), not a generic template.
- The register fits the role — a developer and a PM did not get the same tour.

## Edge cases

- **Role unspecified** → ask; a developer and a PM need different tours. Do not guess.
- **System is inconsistent** → note it plainly and recommend `audit-foundation` (UC-3), so newcomers aren't taught the wrong patterns.
- **No Figma / no values** → Mode B: give a general orientation to the methodology and offer to ground it once values are available.
- **Layer not yet in the system** → say so and point to `build-foundation-layer` (UC-2) or `fill-foundation-layer` (UC-5) rather than touring an empty layer.

## Hands off to

`methodology-qa` (UC-8) · `generate-handoff` (UC-12) · overlaps with `explain-foundation` (UC-11) · recommends `audit-foundation` (UC-3) when the system is inconsistent.
