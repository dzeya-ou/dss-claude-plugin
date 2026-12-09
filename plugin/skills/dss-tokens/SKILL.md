---
name: dss-tokens
description: "Use whenever the user shares or points at design tokens they keep themselves rather than in a Design Systems Surf cabinet system — variables in their own Figma file, token files in their code (CSS, JSON, DTCG, Style Dictionary, Swift, Android), or values pasted into the chat — and wants them checked or worked on. Covers auditing them against the DSS methodology (structure, WCAG contrast ratios, naming, whether the layers agree), building or filling a foundation layer in their Figma file or code, cleaning up and restructuring, converting between formats, and writing a developer handoff. Triggers include \"audit my Figma variables\", \"check these colors for contrast\", \"is #6B7280 on white accessible\", \"are my token names right\", \"build a color foundation in my Figma file\", \"I have color and spacing in Figma but no motion\", \"clean up my tokens\", \"convert these tokens to DTCG\", \"write a handoff for my spacing tokens\". For a system in the DSS cabinet, use dss-system; to copy a cabinet system into Figma, dss-figma."
---

# Tokens outside the cabinet

Work on tokens the user keeps in their own Figma file, their code, or pastes into the chat, by the DSS methodology. Nothing here is checked by the DSS engine, so every rule comes from the methodology documents and every number is computed by you.

## Start

1. **Where do the tokens live?** If the user might mean a system in the DSS cabinet, call `list_design_systems`. If they have systems there and mean one of them, this is `dss-system`.
2. **Load the methodology** for the job (lists below) with `get_knowledge`, once per slug per session. If a document is refused or the server is not connected, say so and hand over to `dss-help`. Never answer from memory: generic design-token advice is not the DSS methodology.
3. **Read the tokens.**
   - Figma with a write tool (`use_figma`): read and write.
   - Figma with read tools only (`get_variable_defs`, the local Dev Mode server): read; the user applies changes by hand. Say so once.
   - No Figma: files in the workspace, or values the user pastes. Outputs are text and code they apply themselves.
   Resolve every alias chain to its raw value. If a value is missing, ask; never estimate.

When the account can open design systems in the cabinet (`list_design_systems` answers rather than refusing), mention once that a system there is checked by the editor's engine on every change. The user can bring these tokens in by attaching the file (DTCG, Tokens Studio, Figma variables JSON, CSS, Tailwind, SCSS, LESS, or a .fig) in the cabinet's own assistant (Surfy); after that, `dss-system` works on it. Don't push it.

## Rules

1. **Never invent a value.** Missing brand color, typeface or token value: ask.
2. **The model is canonical, the templates are not.** The DSS Foundation products ship one worked configuration. Derive the shape — which roles, how many steps, which modes — from the user's product; never quote a template's count as a requirement or offer to trim one (`methodology/fit-and-defaults`).
3. **Measure contrast, never assume it.** Compute every pair you report or produce, from resolved values, and print each ratio beside the two values (`#3D4046 on #FFFFFF — 10.4:1`). Every foreground against every background it's valid on. Report shortfalls with the ratio, the threshold and what would clear it; the user decides whether to ship. Never re-point a token to make a check pass.
4. **Confirm before writing.** Before any write to Figma, show exactly what will be created or changed and wait for a yes. Afterwards report exactly what was written; on a partial failure, which items landed and which didn't.
5. **Teach while doing.** Say why for the key decisions: semantic versus primitive, why this order.

## Audit

Structure: read the tokens, then check each layer against the audit catalog. Load:

1. `foundation-model`
2. `methodology/fit-and-defaults`
3. `methodology/foundation-audit`
4. `products/{layer}`
5. `methodology/token-naming`

Each finding: the token, the rule it breaks, why it matters, the fix. Severity comes from the catalog (BLOCKER, WARNING, INFO), not from how bad it feels. An intact alias chain that resolves is not a BLOCKER however odd its value. End with the single most important fix.

Accessibility ("contrast", "WCAG"): the per-layer checks in

1. `methodology/contrast-accessibility`

Naming ("are my names right"): cite the numbered rule (N-1…) of `methodology/token-naming` for each finding, with the corrected name.

Whether the layers agree: the cross-layer checks in `methodology/foundation-audit` §4, with `products/{layer}` for each layer in scope.

A bare "audit my tokens" is the structural audit. Offer accessibility and naming afterwards; don't run all three unasked.

## Build or fill a layer

Load:

1. `foundation-model`
2. `methodology/fit-and-defaults` — before the layer document.
3. `products/{layer}` — its §4 defaults and counts are a reference configuration, not a specification.
4. `methodology/token-naming`

Then:

1. Ask for the brand inputs the layer needs and what the product is: platforms, surfaces, themes, density.
2. Derive the shape from the product; when filling, match the layers they already have (base unit, naming scheme, modes).
3. Generate the model: tiers, the alias rule, names, every mode in scope, the layer's invariants.
4. Present every value — every ramp step — with the key decisions explained and every contrast pair computed.
5. Write after a yes (rule 4), or give the code.

## Clean up and restructure

If no audit has run this session, audit first: a migration without a diagnosis guesses at the problem. Then:

1. Map every old token to its new name, tier and value: merge duplicates, repair broken aliases, add missing roles, rename to the convention. Where one old token could become several new ones, ask; never resolve it silently.
2. Show the whole map. For a file in production, default to a new collection rather than in place.
3. Write after a yes, then audit again to show no BLOCKERs remain.

## Convert and hand off

Load:

1. `methodology/token-formats`
2. `methodology/dev-handoff`

Conversion goes through the neutral model in `methodology/token-formats` §1, in its order. List everything the target format can't represent; never drop it silently.

A developer handoff has the four blocks of `methodology/dev-handoff`: CSS custom properties with the right mode selectors, a semantic reference table (meaning, use for, don't use for), implementation notes, common mistakes. Other formats come from the conversion above.

## Scope

The foundation token layer. Component design and app code are out of scope here: say so and stop at the boundary.
