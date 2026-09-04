---
name: consistency-check
description: Use when the user has more than one foundation layer and wants to know whether the layers agree with each other. Triggers include "do my foundation layers agree with each other", "check consistency across my tokens", "is my radius consistent with my spacing", "are my layers using the same base unit". Reads the layers in scope, checks the cross-layer invariants, and reports contradictions naming the specific layers and tokens.
---

# Consistency Check

Check whether the user's foundation layers agree with each other and report where they contradict — naming the specific layers and tokens involved, with concrete reconciliation guidance.

- **Use case:** UC-7
- **Journey:** J2 — Adopt-into-existing
- **Figma access:** read

> The global rules in the `dss-foundations` skill apply (never invent values, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants to know whether layers agree across the system — typically after building or filling a layer (`build-foundation-layer` UC-2, `fill-foundation-layer` UC-5) or migrating one (`migrate-tokens` UC-4). This is a cross-layer check, not a single-layer one: if only one layer is present there is nothing to compare — offer single-layer `audit-foundation` (UC-3) instead.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (layer relationships, shared base unit, nesting logic, mode model).
2. `products/{layer}` — one per layer in scope (each layer's architecture, naming, modes).
3. `methodology/token-naming` — to judge naming-scheme uniformity across layers.
4. `methodology/foundation-audit` — the cross-layer checks section (the invariants this skill applies).
5. `methodology/fit-and-defaults` — always: a system is judged against the **model**, never against a reference configuration's counts. The at-a-glance matrix in `methodology/foundation-audit` §3.0 records the DSS templates' shipped shape — read its counts as one worked example, not as an expected shape. Report structure that breaks the model; never report structure that merely differs from a template.

## Preconditions

- More than one layer is in scope (else re-route — see *Edge cases*).
- **Mode A:** a Figma file is connected with read permission, ideally with multiple layers present. **Mode B:** no Figma — the user pastes token values across the layers to compare.

## Inputs

- A connected Figma file, or pasted values, covering two or more layers.
- Optionally, which layers to compare (else compare all detectable).
- Any intentional exceptions the user has already decided on.

## Clarifying questions (ask before checking)

- Which layers should I compare, or should I scan all detectable layers?
- Are there intentional exceptions I should not flag (a deliberate divergence you've already decided on)?
- Mode A or Mode B — is Figma connected, or will you paste the values?

## Procedure

1. **Read all target layers.** Read variables/collections and resolve alias chains (Mode A), or parse the pasted values (Mode B). Never estimate a missing value — ask.
2. **Check the cross-layer invariants** from `methodology/foundation-audit`:

   | Invariant | What it checks | Layers involved |
   |---|---|---|
   | Shared base unit | Spacing and layout resolve to the same base step (e.g. both on 8px) | spacing ↔ layout |
   | Nested surfaces | Radius nesting and elevation/border surfaces stay coherent (inner radius ≤ outer, matched surface levels) | radius ↔ elevation ↔ border |
   | Naming uniformity | Every layer uses one naming scheme (casing, primitive/semantic prefixes, namespacing) | all layers |
   | Mode-coverage parity | Every layer supports the modes the system claims (dark, density, breakpoints) | all layers |

3. **Report contradictions.** For each finding, name the exact offending token(s) on each side of the contradiction — the specific token names, never a glob like `shape.surface.*` — state the invariant it violates and cite the correct audit-rule ID from `methodology/foundation-audit`, explain why it matters, and give a recommended reconciliation. Respect declared intentional exceptions — do not flag them.
4. **Route to reconciliation.** Summarize the biggest contradictions and hand off to `migrate-tokens` (UC-4) to reconcile them; never mutate anything here (this skill is read-only).

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read the layers in scope and resolve alias chains (Mode A).
- Cross-layer comparison is the model's own reasoning over the loaded knowledge — no tool.
- **Mode B:** no Figma — take pasted values across layers as input; skip `figma.read`.

## Output

- A cross-layer consistency report: each contradiction names the layers and tokens on both sides, the invariant broken, and how to reconcile it.
- A prioritized summary and a handoff to `migrate-tokens` (UC-4) for the fixes.

## Success criteria

- Every finding references concrete tokens in two or more layers — never a vague "inconsistency."
- Declared intentional exceptions are respected, not flagged.
- Nothing was written to Figma (this skill is read-only).

## Edge cases

- **Only one layer present** → there is nothing cross-layer to compare; tell the user and offer single-layer `audit-foundation` (UC-3) instead.
- **Intentional exceptions** → respect any divergence the user has declared deliberate; do not report it as a contradiction.
- **Layers themselves internally broken** → note it and recommend `audit-foundation` (UC-3) / `migrate-tokens` (UC-4) first; consistency findings on a broken layer are unreliable.
- **Missing values / unresolvable alias** → ask for the missing value or flag the alias as a note; never estimate to complete the comparison.
- **Figma not connected** → Mode B: compare pasted values; skip the read step.

## Hands off to

`migrate-tokens` (UC-4) to reconcile the contradictions · `audit-foundation` (UC-3) when a single layer needs a deeper look first.
