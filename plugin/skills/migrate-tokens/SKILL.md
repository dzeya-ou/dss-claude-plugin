---
name: migrate-tokens
description: Use when the user wants to restructure existing tokens to match DSS methodology — rename, separate primitive vs semantic, merge duplicates, repair aliases, add missing roles. Triggers include "clean up my tokens", "rename my tokens to your convention", "fix my primitive/semantic structure", "migrate my system to your methodology". Builds a reviewed old→new migration map, then writes the corrected structure to Figma. Best run after audit-foundation.
---

# Migrate Tokens

Restructure the user's existing tokens to match DSS methodology — build a reviewed migration map (old → new), then write the corrected structure into their Figma file.

- **Use case:** UC-4
- **Journey:** J2 — Adopt-into-existing
- **Figma access:** read + write

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants a scattered or non-conforming token set standardized without rebuilding from zero. Best run after `audit-foundation` (UC-3) so the user has seen the findings; it can also start cold. If the target layer has no detectable structure (raw styles only), this is closer to greenfield — hand to `build-foundation-layer` (UC-2) or `fill-foundation-layer` (UC-5).

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, primitive/semantic separation, modes, glossary).
2. `products/{layer}` — the target layer's token architecture, naming, modes, usage rules, failure modes.
3. `methodology/fit-and-defaults` — always: a system is judged against the **model**, never against a reference configuration's counts. The at-a-glance matrix in `methodology/foundation-audit` §3.0 records the DSS templates' shipped shape — read its counts as one worked example, not as an expected shape. Report structure that breaks the model; never report structure that merely differs from a template.
4. `methodology/token-naming` — to name migrated tokens correctly.
5. `methodology/foundation-audit` — the rules that define a correct structure to migrate toward.

## Preconditions

- The layer(s) to migrate are known (else ask, or run `audit-foundation` first).
- **Mode A:** a Figma file is connected with write permission. **Mode B:** no Figma — output the corrected token set as text/code for manual application; skip the write step.
- The user's existing tokens are available (Figma read or pasted).

## Inputs

- Connected Figma file or pasted tokens.
- Optionally, an audit report from `audit-foundation` (UC-3).
- Any naming conventions or constraints the user must keep.

## Clarifying questions (ask before migrating; never guess a mapping)

- Which layer(s) am I migrating?
- Do you have naming conventions I must preserve, or should I apply the DSS convention fully?
- Should I migrate in place, or into a new collection so you can compare before replacing?
- Are there legacy tokens to deprecate vs keep?

## Procedure

1. **Establish the target structure.** From the audit / current state, define the corrected token model per methodology — primitive vs semantic separation, correct naming, missing roles identified, modes accounted for.
2. **Build the migration map.** For each existing token, map old → new (name, layer, value): merge duplicates, repair broken aliases, add missing roles, rename to convention. Where one old token could map to several new ones, flag it as ambiguous — do not resolve it silently.
3. **Present the change set.** Show the full migration map in chat for review, calling out merges, deprecations, and every ambiguous mapping as an explicit question. Offer in-place vs new-collection. This is where the user learns the corrected model.
4. **Write to Figma.** After confirmation, apply the migration — create/rename collections, variables, and aliases. Default to a **new collection** when the file is in production. Follow the global Write rule.
5. **Follow-up.** Hand off to `generate-handoff` (UC-12) to refresh the dev handoff and `audit-foundation` (UC-3) to verify no BLOCKERs remain.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read existing collections, variables, and alias chains to build the map (Mode A).
- `figma.write` — apply the migration: rename, restructure, merge, repair aliases (step 4, via `write-to-figma`).
- The migration map itself is the model's own output over the loaded knowledge — no tool.

## Output

- A reviewed migration map (old → new: name, layer, value; merges and deprecations marked).
- The corrected token structure in Figma, in place or a new collection (Mode A); or the same as text/code to apply manually (Mode B).
- A verification audit and a refreshed dev handoff.

## Success criteria

- Post-migration `audit-foundation` (UC-3) returns no BLOCKER findings.
- Nothing was written to Figma without confirmation (global Write rule); every change is reported.
- The user's mandatory conventions were preserved; no ambiguous mapping was guessed.

## Edge cases

- **No detectable structure (raw styles only)** → this is closer to greenfield; route to `build-foundation-layer` (UC-2) or `fill-foundation-layer` (UC-5).
- **Ambiguous mapping** (one old token could map to several) → ask; never guess.
- **In-place risk** → default to a new collection when the file is used in production; warn about breaking references before overwriting.
- **Value conflict on merge** → surface both values and ask which is canonical.
- **Figma not connected / no write seat** → Mode B: deliver the corrected token set as text/code with apply instructions; skip step 4.
- **Write partially fails** → report exactly which tokens were and weren't migrated; offer to resume, never leave the file state ambiguous.

## Hands off to

`write-to-figma` (the shared write capability invoked in step 4) · `audit-foundation` (UC-3, verify no blockers) · `generate-handoff` (UC-12) · `consistency-check` (UC-7).
