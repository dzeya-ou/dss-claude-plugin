---
name: build-foundation-layer
description: Use when the user wants to create a foundation layer (color, typography, spacing, layout, radius, elevation, border, or motion) from scratch in an empty or near-empty Figma file. Triggers include "build a [layer] from scratch", "set up tokens for my new product", "build me a [layer] system in my empty Figma file", "I have a blank canvas, create a foundation". Derives the system's shape from the user's product, generates a methodology-correct token model, and writes it to Figma after confirmation.
---

# Build Foundation Layer

Generate a complete, methodology-correct foundation layer for the user's chosen dimension — token model, examples, and starter documentation — and write it into their Figma file. The **shape** of that layer is derived from the user's product; the **model** it obeys is the DSS methodology.

- **Use case:** UC-2
- **Journey:** J1 — Build-from-scratch
- **Figma access:** read + write

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants a foundation layer built from nothing. If the target layer is unknown, `scope-foundation` (UC-1) runs first and hands off the confirmed layer. If the Figma file already contains tokens for the layer, do not run this skill — hand to `migrate-tokens` (UC-4) or `fill-foundation-layer` (UC-5).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, glossary).
2. `methodology/fit-and-defaults` — always, and **before** the layer file: it tells you which parts of that file are canonical model and which are one template's shipped configuration.
3. `products/{layer}` — the target layer's token architecture, naming, modes, usage rules, structural invariants, failure modes. Read its §4 *Token Reference (defaults)* and the counts in §1–2 as a reference configuration, not a specification.
4. `methodology/token-naming` — to keep generated names correct.

## Preconditions

- The target layer is known (else run `scope-foundation` first).
- **Mode A:** a Figma file is connected with write permission. **Mode B:** no Figma — produce tokens as text/code for the user to apply manually; skip the write step.
- The Figma file is empty of this layer's tokens (else re-route — see *Edge cases*).

## Inputs

- Product context: what the user is building, platform(s).
- Shape inputs: what the product actually contains in this dimension (see `methodology/fit-and-defaults` §5) — these determine which token roles exist.
- The layer's brand inputs (e.g. color: primary hue, themes in scope; typography: typeface(s); spacing: density needs). Collected through the clarifying questions — the user does not prepare them in advance.

## Clarifying questions (ask before generating; never guess a brand or token value)

Ask about the **product**, never about the token set. Questions that name a count, a role list, or a template total are the wrong questions — see `methodology/fit-and-defaults` §4.

- Which layer are we building, and is this the first layer this session or an addition to layers already built?
- Platform target(s), and which modes are genuinely in scope for this layer (themes, density, breakpoints, reduced motion).
- **The shape inputs** — what the product actually contains in this dimension: the content types it renders, the surfaces it stacks, the states it signals, the interactions it runs. Use the layer's row in `methodology/fit-and-defaults` §5 (*Derived from*) for what to ask.
- The layer's required brand inputs (ask the specific ones from `products/{layer}`).
- Is the Figma file empty of this layer, or are there existing values I must not overwrite?

## Procedure

1. **Intake.** Ask the clarifying questions; collect the shape inputs and the brand inputs the layer requires. If a required brand *value* is missing and the user has no preference, offer a documented default explicitly labeled as a changeable recommendation — never a silent guess.
2. **Derive the shape.** From the product the user described, work out which distinctions in this dimension are real — the content types, surfaces, states, or intents that need their own token role, and the modes actually in scope. One role per real distinction; two distinctions that always resolve the same way are one role. Follow `methodology/fit-and-defaults` §3. Then read the layer file's reference configuration as a *check* on your own work, in the direction §3 sets out — a role there that you did not derive is a prompt to re-examine the product, nothing more. Landing on a different count is a normal result: never flag it, never explain it, never quote the reference total to the user.
3. **Generate the token model.** Apply the canonical model to the derived shape — tiering, the alias rule, correct naming per `methodology/token-naming`, completeness across every mode in scope, the accessibility minimums, and the layer's structural invariants from `methodology/fit-and-defaults` §5 — populated with the user's brand inputs. The shape fits the product; the model does not bend.
4. **Present for review.** Show the generated tokens (values, names, and the reasoning for key decisions — why semantic vs primitive) in chat before writing anything. Print every value you generated, including every step of every ramp — a step named without a value can't be reviewed. Where the layer has measurable pairs, enumerate the full pair list first, then compute each one and report the results with the token set (global rule 8). Print every ratio beside the two resolved values it came from, so an alias read off the wrong step is visible rather than hidden behind a token name. Every shortfall gets its computed ratio, its threshold, and what would clear it — then the user decides. Never re-point a token or adjust a brand value to make a check pass. This is where the user learns the model. When the layer has modes (e.g. color light/dark), show a couple of concrete per-mode semantic examples as alias-level mappings — which primitive each mode points to (e.g. `color.text.primary` → `neutral.900` in light, `neutral.50` in dark) — so the user sees both modes represented. Never invent hex to fill these.
5. **Write to Figma.** Create the variable collections, variables, and a small set of usage examples on the canvas (Code-to-Canvas). Follow the global Write rule.
6. **Generate starter documentation.** Hand off to `generate-handoff` (UC-12) for a dev-handoff draft and `accessibility-audit` (UC-6) for foundation-level accessibility notes; produce short setup/usage notes. Offer to build the next layer (loop to step 1) or to finish.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — confirm the file is empty of this layer / avoid clobbering (Mode A).
- `figma.write` — create collections, variables, aliases, and example frames (step 5).
- Token generation is the model's own output over the loaded knowledge — no tool.

## Output

- A complete foundation layer in the user's Figma file (variables + examples), matching DSS methodology (Mode A); or the same as text/code to paste (Mode B).
- In-chat token reference with rationale.
- Starter docs: setup/usage notes, dev-handoff draft, accessibility notes.
- An offer to build the next layer or hand off.

## Success criteria

- Running `accessibility-audit` (UC-6) and `lint-naming` (UC-14) on the output returns no BLOCKER / ERROR findings.
- Every token role in the output traces to something the user **said** — not to a product picture the skill filled in — and the same brief for a different product would produce a different shape.
- Every value the user didn't supply is labeled changeable, family by family; every ramp step is printed with its value.
- Every measurable pair was computed and reported; nothing was re-pointed to make a check pass, and any shortfall the user accepted is recorded.
- No reference count, template total, or "the standard is N" framing appeared anywhere in the conversation.
- Nothing was written to Figma without confirmation (global Write rule).
- The user can restate one key decision — the skill taught the model, not just delivered tokens.

## Edge cases

- **File already contains this layer's tokens** → stop; offer `migrate-tokens` (UC-4) or `fill-foundation-layer` (UC-5) instead of overwriting.
- **Figma not connected / no write seat** → Mode B: deliver tokens as text/code with paste instructions; skip step 5.
- **Missing brand input, user defers** → offer a labeled default recommendation; never assume a value silently. The label binds at family level: every palette, scale, or duration set the user didn't supply is marked changeable where it appears, not just the first one.
- **A pair you generated falls short of its threshold** → report it with the computed ratio and the options, and stop there. Do not silently substitute a different step, and do not re-derive the brand around the check. If the user chooses to ship it, record that choice next to the token so the handoff and any later audit show it as deliberate (global rule 8).
- **Product context too thin to derive a shape** → ask one more targeted question about the product. If the user genuinely has nothing built yet, stay strictly within the facts they gave you and state what you are omitting and why — never close the gap by imagining a plausible product and deriving from that picture, and never by appealing to what products of that kind, or interfaces in general, supposedly must have (`methodology/fit-and-defaults` §3). Expect the result to be very small; a four-word brief supporting three tokens is correct behavior, not a thin deliverable. Surface each assumption inline where it does work, label the whole output a starting point, and name what would change it. Falling back to the layer's reference configuration wholesale is the last resort, and is labeled as a starting point.
- **User asks for "the standard set" / "whatever you normally do"** → still derive from their product; deliver the result without narrating it as a variation on a template.
- **Write partially fails** → report exactly which variables were and weren't created; never leave the file state ambiguous.

## Hands off to

`generate-handoff` (UC-12) · `accessibility-audit` (UC-6) · itself for the next layer · `write-to-figma` is the shared write capability invoked in step 5.
