---
name: fill-foundation-layer
description: Use when the user has some foundation layers but is missing one (e.g. color exists, motion doesn't) and wants the missing layer generated in harmony with what they already have. Triggers include "I have color but no motion, build me the motion layer", "add a spacing system that matches what I already have", "we never did elevation properly, generate it", "fill the gap in my foundation". Reads the existing layers for alignment anchors, generates the missing layer harmonized with them, and writes it to Figma after confirmation.
---

# Fill Foundation Layer

Generate the one foundation layer the user is missing — token model, examples, and starter documentation — harmonized with the layers they already have, and write it into their Figma file.

- **Use case:** UC-5
- **Journey:** J2 — Adopt-into-existing
- **Figma access:** read + write

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user has an existing foundation with a gap — one layer missing while others are present. Unlike `build-foundation-layer` (UC-2), the new layer must align to what already exists, not start from a blank brand brief. If the existing layers are themselves inconsistent, do not fill on top of them — hand to `audit-foundation` (UC-3) then `migrate-tokens` (UC-4) first. If no usable anchors can be extracted, this reduces to a from-scratch build for that layer — say so and proceed accordingly.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, how layers relate).
2. `methodology/fit-and-defaults` — always, and **before** the layer file: which parts of it are canonical model and which are one template's shipped configuration.
3. `products/{layer}` — the target layer's token architecture, naming, modes, usage rules, structural invariants, failure modes. Its §4 and its §1–2 counts are a reference configuration, not a specification.
4. `methodology/token-naming` — to keep generated names consistent with the existing naming scheme.

## Preconditions

- The target layer to add is known.
- The existing layers are coherent enough to anchor to (else re-route — see *Edge cases*).
- **Mode A:** a Figma file with the existing layers is connected with write permission. **Mode B:** the user pastes the relevant existing values; produce the new layer as text/code and skip the write step.

## Inputs

- Which layer to add.
- Access to the existing layers (Figma or pasted) so the new layer stays coherent with them.
- Modes in scope for the new layer (dark, density, breakpoints).

## Clarifying questions (ask before generating; never guess a brand or token value)

Ask about the product and the existing system, never about the token set. A question naming a count or a template total is the wrong question — see `methodology/fit-and-defaults` §4.

- Which layer should I add?
- Which existing layers should the new one align to (e.g. spacing to an existing 8px base, radius to an existing shape language)?
- Which modes are in scope for this layer (dark, density, breakpoints)?
- What does the product actually contain in this dimension — the content types, surfaces, states, or interactions the new layer has to serve? (See the layer's *Derived from* row in `methodology/fit-and-defaults` §5.)
- Write into the existing structure, or into a new collection so you can compare first?

## Procedure

1. **Read existing layers.** Extract alignment anchors — base unit, scale ratios, brand hues, density intent, and the naming scheme in use (Mode A: `figma.read`; Mode B: parse pasted values). If the anchors conflict with each other, stop and re-route (see *Edge cases*).
2. **Derive the shape.** Work out which distinctions in this dimension are real for this product — one token role per real distinction (`methodology/fit-and-defaults` §3). The existing layers are a second source of evidence: the roles they already define show what the product distinguishes, and the new layer should serve the same set, not a wider one. Use the layer file's reference configuration only as a check for a role you may have missed; never quote its totals to the user and never present the new layer as a trimmed template.
3. **Generate the missing layer.** Apply the canonical model to the derived shape — tiering, the alias rule, correct naming per `methodology/token-naming`, completeness across every mode in scope, the accessibility minimums, and the layer's structural invariants — harmonized with the extracted anchors so it reuses the same base unit and naming scheme rather than introducing a parallel one.
4. **Present for review.** Show the generated tokens (values, names) and the rationale for how each key decision fits the existing system, in chat before writing anything. Print every generated value. Compute and report any measurable pairs the new layer introduces or changes (global rule 8) — report shortfalls, never silently re-point to clear them. This is where the user learns why it aligns.
5. **Write to Figma.** Create the variable collections, variables, aliases, and a small set of usage examples on the canvas (Code-to-Canvas). Follow the global Write rule; report exactly what was created.
6. **Follow-up.** Hand off to `consistency-check` (UC-7) to confirm the new layer agrees with the existing ones, `generate-handoff` (UC-12) for a dev-handoff draft, and `accessibility-audit` (UC-6) for foundation-level accessibility notes.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — extract alignment anchors from the existing layers (Mode A).
- `figma.write` — create collections, variables, aliases, and example frames for the new layer (step 5).
- Token generation is the model's own output over the loaded knowledge — no tool.

## Output

- A new foundation layer in the user's Figma file (variables + examples), harmonized with the existing layers (Mode A); or the same as text/code to paste (Mode B).
- In-chat token reference with rationale for how it fits the existing system.
- Follow-up checks: consistency, dev-handoff draft, accessibility notes.

## Success criteria

- The new layer references / aligns with existing anchors — no conflicting base units or parallel naming schemes.
- Its roles match what the product and the existing layers actually distinguish — not a reference configuration's role list.
- No reference count or template total appeared in the conversation.
- Running `consistency-check` (UC-7), `accessibility-audit` (UC-6), and `lint-naming` (UC-14) on the output returns no BLOCKER / ERROR findings.
- Nothing was written to Figma without confirmation (global Write rule).
- The user can restate why the new layer aligns the way it does — the skill taught, not just delivered.

## Edge cases

- **Existing layers are themselves inconsistent** → stop; recommend `audit-foundation` (UC-3) then `migrate-tokens` (UC-4). A new layer built on a broken base inherits the problems.
- **No usable anchors** → the fill reduces to a from-scratch build for that layer; say so explicitly and follow the `build-foundation-layer` (UC-2) approach.
- **Figma not connected / no write seat** → Mode B: deliver the new layer as text/code with paste instructions; skip step 5.
- **Write partially fails** → report exactly which variables were and weren't created; never leave the file state ambiguous.

## Hands off to

`consistency-check` (UC-7) · `generate-handoff` (UC-12) · `accessibility-audit` (UC-6) · `write-to-figma` is the shared write capability invoked in step 5. Re-routes to `audit-foundation` (UC-3) / `migrate-tokens` (UC-4) when the base is inconsistent.
