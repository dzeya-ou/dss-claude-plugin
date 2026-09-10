---
name: lint-naming
description: Use when the user wants to check a set of token names against the DSS naming conventions — casing, ordering, primitive/semantic prefixes, layer namespacing, duplicates, and broken aliases. Triggers include "lint my token names", "are my token names consistent", "find naming problems in my tokens", "check my tokens against your convention". Reports each issue with the offending name, the rule it breaks, and a concrete suggested correction.
---

# Lint Token Naming

Check a set of token names against the DSS naming conventions (rules N-1…N-22) and return a lint report — each issue naming the offending token, the rule, and a concrete suggested correction — plus duplicates and broken aliases.

- **Use case:** UC-14
- **Journey:** J4 — Utility
- **Figma access:** read

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants to validate token names — the cheapest foundation problem to catch early. This skill is read-only: it reports issues, it does not rename. To apply fixes in bulk, hand off to `migrate-tokens` (UC-4). `audit-foundation` (UC-3) invokes this skill as its naming check.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `methodology/token-naming` — the numbered naming rules N-1…N-22 (casing, ordering, prefixes, namespacing, alias form) that every finding cites.
2. `products/{layer}` — the layer's token roles and namespacing, so layer-specific names are judged correctly.
3. `methodology/fit-and-defaults` — always: a system is judged against the **model**, never against a reference configuration's counts. The at-a-glance matrix in `methodology/foundation-audit` §3.0 records the DSS templates' shipped shape — read its counts as one worked example, not as an expected shape. Report structure that breaks the model; never report structure that merely differs from a template.

## Preconditions

- The layer(s) or collection(s) to lint are known (else ask).
- **Mode A:** a Figma file is connected with read permission. **Mode B:** the user pastes token names as text.

## Inputs

- A token set — names at minimum (values not required for a naming lint).
- Optionally, the layer(s) the names belong to.
- Optionally, a naming convention the user declares as their own.

## Clarifying questions (ask before linting)

- Which layer(s) or collection(s) am I linting?
- Should I validate against the DSS convention, or against a convention of your own?
- Are there names you already know are legacy / intentionally exempt?

## Procedure

1. **Read the names.** Read variable names (Mode A) or take the pasted names (Mode B). Normalize the Figma folder form and the dotted name to one token before comparing — see *Edge cases*.
2. **Establish the convention.** Default to the DSS rules N-1…N-22. If the user declares their own convention, validate the set for internal consistency against *that* convention instead of imposing DSS.
3. **Check each name.** Casing, segment ordering, primitive/semantic prefixes, layer namespacing (per rules N-1…N-22); detect duplicates and near-duplicates; detect aliases pointing at a missing target.
4. **Report.** For each issue: the offending name, the rule (`N-n`), why it matters, and a concrete suggested correction. Group by severity, close with a count and the single most impactful fix.
5. **Route.** If the findings imply bulk renames, offer to hand off to `migrate-tokens` (UC-4) to apply them (subject to the global Write rule).

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read variable/collection names to lint (Mode A). No write capability is used or needed.
- The linting itself is the model's own reasoning over the loaded knowledge — no tool.

## Output

- A lint report: per issue → offending name, rule (`N-n`), why it matters, suggested correction.
- Duplicate / near-duplicate and broken-alias findings.
- A severity summary and the single most impactful fix, with an optional handoff to `migrate-tokens` (UC-4).

## Success criteria

- Every flagged name carries a concrete suggested correction, not generic advice.
- The Figma folder (slash) form is never flagged as wrong for being a slash — it is treated as the same token as its dotted name.
- When the user declared their own convention, findings reflect *that* convention's internal consistency, not DSS.

## Edge cases

- **Slash vs dotted form** → Figma writes a token's grouping with slashes where the token name uses dots; both spell one and the same token. Normalize the two to a single form before comparing, and never file the slash spelling as a finding.
- **Custom convention declared** → validate the set's internal consistency against that convention; do not impose the DSS rules.
- **Broken alias** → flag the alias pointing at a missing target; report it and continue with the resolvable names.
- **Legacy / exempt names** → respect names the user declared exempt: EXCLUDE them from the check and still return the per-name findings on the remaining set immediately. Do not ask "want me to list them?" or otherwise hedge before delivering — deliver the findings on the non-exempt names in the same turn.
- **No Figma connection** → Mode B: lint the pasted names; skip `figma.read`.

## Hands off to

`migrate-tokens` (UC-4) to apply bulk renames · invoked by `audit-foundation` (UC-3) as its naming check.
