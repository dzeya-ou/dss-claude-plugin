---
name: build-foundation-layer
description: Use when the user wants to create a foundation layer (color, typography, spacing, layout, radius, elevation, border, or motion) from scratch in an empty or near-empty Figma file. Triggers include "build a [layer] from scratch", "set up tokens for my new product", "build me a [layer] system in my empty Figma file", "I have a blank canvas, create a foundation". Asks for brand inputs, generates a methodology-correct token model, and writes it to Figma after confirmation.
---

# Build Foundation Layer

Generate a complete, methodology-correct foundation layer for the user's chosen dimension — token model, examples, and starter documentation — and write it into their Figma file.

- **Use case:** UC-2
- **Journey:** J1 — Build-from-scratch
- **Figma access:** read + write

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants a foundation layer built from nothing. If the target layer is unknown, `scope-foundation` (UC-1) runs first and hands off the confirmed layer. If the Figma file already contains tokens for the layer, do not run this skill — hand to `migrate-tokens` (UC-4) or `fill-foundation-layer` (UC-5).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, glossary).
2. `products/{layer}` — the target layer's token architecture, naming, modes, usage rules, failure modes.
3. `methodology/token-naming` — to keep generated names correct.

## Preconditions

- The target layer is known (else run `scope-foundation` first).
- **Mode A:** a Figma file is connected with write permission. **Mode B:** no Figma — produce tokens as text/code for the user to apply manually; skip the write step.
- The Figma file is empty of this layer's tokens (else re-route — see *Edge cases*).

## Inputs

- Product context: what the user is building, platform(s).
- The layer's brand inputs (e.g. color: primary hue, light/dark needs; typography: typeface(s); spacing: density preference). Collected through the clarifying questions — the user does not prepare them in advance.

## Clarifying questions (ask before generating; never guess a brand or token value)

- Which layer are we building, and is this the first layer this session or an addition to layers already built?
- Platform target(s), and whether dark mode / density / breakpoints are in scope for this layer.
- The layer's required brand inputs (ask the specific ones from `products/{layer}`).
- Is the Figma file empty of this layer, or are there existing values I must not overwrite?

## Procedure

1. **Intake.** Ask the clarifying questions; collect the brand inputs the layer requires. If a required input is missing and the user has no preference, offer a documented default explicitly labeled as a changeable recommendation — never a silent guess.
2. **Generate the token model.** Using `products/{layer}`, produce the full architecture for the layer — scale/primitives → semantics → usage, correct naming per `methodology/token-naming`, and all in-scope modes — populated with the user's brand inputs. The output conforms exactly to the methodology.
3. **Present for review.** Show the generated tokens (values, names, and the reasoning for key decisions — why semantic vs primitive) in chat before writing anything. This is where the user learns the model. When the layer has modes (e.g. color light/dark), show a couple of concrete per-mode semantic examples as alias-level mappings — which primitive each mode points to (e.g. `color.text.primary` → `neutral.900` in light, `neutral.50` in dark) — so the user sees both modes represented. Never invent hex to fill these.
4. **Write to Figma.** Create the variable collections, variables, and a small set of usage examples on the canvas (Code-to-Canvas). Follow the global Write rule.
5. **Generate starter documentation.** Hand off to `generate-handoff` (UC-12) for a dev-handoff draft and `accessibility-audit` (UC-6) for foundation-level accessibility notes; produce short setup/usage notes. Offer to build the next layer (loop to step 1) or to finish.

## Tools required

Backing MCP tools — knowledge comes from the `dss-library` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — confirm the file is empty of this layer / avoid clobbering (Mode A).
- `figma.write` — create collections, variables, aliases, and example frames (step 4).
- Token generation is the model's own output over the loaded knowledge — no tool.

## Output

- A complete foundation layer in the user's Figma file (variables + examples), matching DSS methodology (Mode A); or the same as text/code to paste (Mode B).
- In-chat token reference with rationale.
- Starter docs: setup/usage notes, dev-handoff draft, accessibility notes.
- An offer to build the next layer or hand off.

## Success criteria

- Running `accessibility-audit` (UC-6) and `lint-naming` (UC-14) on the output returns no BLOCKER / ERROR findings.
- Nothing was written to Figma without confirmation (global Write rule).
- The user can restate one key decision — the skill taught, not just delivered.

## Edge cases

- **File already contains this layer's tokens** → stop; offer `migrate-tokens` (UC-4) or `fill-foundation-layer` (UC-5) instead of overwriting.
- **Figma not connected / no write seat** → Mode B: deliver tokens as text/code with paste instructions; skip step 4.
- **Missing brand input, user defers** → offer a labeled default recommendation; never assume a value silently.
- **Write partially fails** → report exactly which variables were and weren't created; never leave the file state ambiguous.

## Hands off to

`generate-handoff` (UC-12) · `accessibility-audit` (UC-6) · itself for the next layer · `write-to-figma` is the shared write capability invoked in step 4.
