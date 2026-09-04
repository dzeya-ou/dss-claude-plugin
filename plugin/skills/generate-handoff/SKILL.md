---
name: generate-handoff
description: Use when the user wants to turn a foundation layer's tokens into a developer implementation contract — the CSS custom properties, reference tables, and implementation notes their developers need to ship the foundation in code. Triggers include "generate developer handoff", "export my tokens as CSS", "give my developers the implementation contract", "hand this off to engineering". Resolves values from Figma (or pasted FOUNDATION values), serializes them — never invents values, never suggests design changes.
---

# Generate Handoff

Turn a foundation layer's tokens into a complete developer implementation contract — CSS by default, with reference tables and implementation notes — so the foundation works in code, not only in Figma.

- **Use case:** UC-12
- **Journey:** J4 — Utility
- **Figma access:** read

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants an implementation contract for tokens that already exist. Called as a verification/finishing step by `build-foundation-layer` (UC-2), `migrate-tokens` (UC-4), and `fill-foundation-layer` (UC-5). This skill **serializes** tokens — it never edits them. If the tokens themselves are wrong, stop and route to `migrate-tokens` (UC-4); do not fix values here.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `methodology/dev-handoff` — always (the four-block contract structure, mode-selector rules, common mistakes).
2. `products/{layer}` — the target layer's token architecture, modes, and layer-specific caveats.
3. `methodology/token-formats` — CSS output shape and the alternate formats.

## Preconditions

- The target layer(s) are known (ask if unspecified).
- **Mode A:** a Figma file is connected with read access. **Mode B:** no Figma — the user pastes token values or a `FOUNDATION.md`.
- All values are resolvable; if any are missing, stop and ask (never estimate).

## Inputs

- The layer(s) to hand off.
- The target format (default CSS; alternates listed below).
- Source tokens: a connected Figma file (Mode A) or pasted values (Mode B).

## Clarifying questions (ask before generating; never invent a value)

- Which layer(s) am I handing off?
- Which output format — CSS (default), or Style Dictionary JSON / DTCG / iOS Swift / Android XML / Kotlin Compose?
- Are any values missing that I should collect first?

## Procedure

1. **Resolve values.** Read the Figma variables and resolve the full alias chain (Semantic → Primitive → Scale → raw value), or parse the pasted values. Stop and ask on any missing value.
2. **Generate the contract** in four blocks:
   - **CSS custom properties** with correct mode selectors for the layer (light/dark, density, breakpoints, reduced-motion).
   - **Semantic token reference table** — meaning / use-for / do-not-use-for per token.
   - **Implementation notes** — token hierarchy, how to activate each mode, layer-specific caveats.
   - **Common mistakes** — the layer's known implementation pitfalls.
3. **Alternate formats.** For any non-CSS target, hand off to `convert-tokens` (UC-13) to emit the format faithfully; return it alongside the reference table and notes.
4. **Deliver.** Output a Markdown document ready to save as `tokens.css` (or feed to Style Dictionary). Flag any unresolvable alias as a note and continue with resolvable tokens.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read variables and resolve the full alias chain to raw values (Mode A). No write.
- Serialization and the four-block contract are the model's own output over the loaded knowledge — no tool.

## Output

- A complete, format-specific developer handoff contract: the four blocks (CSS default) or the requested alternate format plus reference table and notes.
- A Markdown document directly usable in code.
- Notes on any unresolvable alias.

## Success criteria

- Every value matches the source exactly — nothing invented.
- Mode selectors are correct for the layer.
- The contract is directly usable in code without further edits.
- No token was changed; this skill only serializes.

## Edge cases

- **Token with an UNSET / missing value** → ASK the user for it before generating that token; never estimate, and do not NOTE-and-continue past a token whose own value is unset.
- **Unresolvable alias (broken chain)** → NOTE it and continue with the resolvable tokens (this is distinct from an unset value — the token exists, only its target can't be resolved).
- **Tokens are wrong** → do not fix them here; route to `migrate-tokens` (UC-4).
- **User requests a design change** (e.g. "bump the contrast", "make this darker") → REFUSE and route: contrast/accessibility asks go to `accessibility-audit` (UC-6), value changes go to `migrate-tokens` (UC-4). Do NOT perform an audit yourself and do NOT add unsolicited design or accessibility advice — this skill only serializes existing values.
- **Non-CSS format requested** → delegate the emit step to `convert-tokens` (UC-13).
- **Figma not connected** → Mode B: take pasted values / `FOUNDATION.md` and serialize those.

## Hands off to

`convert-tokens` (UC-13) for non-CSS formats. Called by `build-foundation-layer` (UC-2), `migrate-tokens` (UC-4), `fill-foundation-layer` (UC-5).
