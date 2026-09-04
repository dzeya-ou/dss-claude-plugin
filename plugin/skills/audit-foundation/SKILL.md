---
name: audit-foundation
description: Use when the user wants to know what is structurally wrong with an existing foundation — read their current tokens, compare them to DSS methodology, and return a severity-classified report of gaps and inconsistencies with a prioritized fix path. Triggers include "audit my design system foundation", "is my [color / spacing / …] system set up correctly", "what's wrong with my tokens", "review my Figma foundation against your methodology". This is the STRUCTURAL audit — for WCAG/contrast use accessibility-audit.
---

# Audit Foundation

Read the user's existing foundation, compare it against DSS methodology, and return a severity-classified report of structural gaps and inconsistencies plus a prioritized path to fix them.

- **Use case:** UC-3
- **Journey:** J2 — Adopt-into-existing
- **Figma access:** read

> The global rules in the `dss-foundations` skill apply (never invent values, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants to know what is wrong with a foundation they already have — structural gaps, inconsistencies, risks — before fixing anything. This is the **structural** audit; for WCAG/contrast findings run `accessibility-audit` (UC-6) instead. If the file has raw styles but no token structure, it is closer to greenfield — re-route (see *Edge cases*). This skill reads and reports only; it never writes.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, glossary).
2. `products/{layer}` — the audited layer's token architecture, naming, modes, usage rules, failure modes.
3. `methodology/fit-and-defaults` — always: a system is judged against the **model**, never against a reference configuration's counts. The at-a-glance matrix in `methodology/foundation-audit` §3.0 records the DSS templates' shipped shape — read its counts as one worked example, not as an expected shape. Report structure that breaks the model; never report structure that merely differs from a template.
4. `methodology/foundation-audit` — the audit checklist and severity definitions (BLOCKER / WARNING / INFO).
5. `methodology/token-naming` — to judge naming consistency.

## Preconditions

- **Mode A:** a Figma file is connected with read permission. **Mode B:** no Figma — the user pastes their token values / a `FOUNDATION.md` and the audit runs over that.
- The layer(s) to audit are known, or the user agrees to scan all detectable layers.

## Inputs

- A connected Figma file (Mode A) or pasted token values (Mode B).
- Optionally, which layer(s) to focus on.
- Optionally, which values the user already knows are legacy / not official.

## Clarifying questions (ask before auditing)

- Which layer(s) should I audit, or should I scan everything I can detect?
- Is this a diagnostic only, or do you also want a fix plan / migration afterward?
- Are there values you already know are legacy or unofficial, so I don't over-flag them?

## Procedure

1. **Read the current state.** Read variables and collections and resolve alias chains — Semantic → Primitive → Scale → raw (Mode A) — or parse the pasted values (Mode B). If a required value is missing, ask; never estimate.
2. **Compare to methodology.** For each detected layer, check structure against `methodology/foundation-audit`: primitive/semantic separation, naming consistency, missing token roles, duplicates, broken aliases, missing modes.
3. **Report.** Produce findings classified by severity (BLOCKER / WARNING / INFO). Each finding names the token, the rule it violates, why it matters, and how to fix it — specific, never generic advice. Explain the reasoning so the user learns the model.

   **Severity comes from the catalog definition, not from how bad the finding feels.** A numbered check carries its catalog severity. A finding with no `[A-n]` code — a real defect the catalog doesn't enumerate — is graded against the §2 definitions: **BLOCKER** only where the token architecture, theming, or propagation actually breaks; **WARNING** where consistency degrades or the system will break under change; **INFO** where it is advisory or unverifiable. An intact alias chain that resolves and propagates correctly is not a BLOCKER, however wrong the resolved value looks.
4. **Prioritize + route.** Summarize the biggest gaps, name the single most important thing to fix next, and offer the relevant handoff.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read collections, variables, modes, and styles, and resolve alias chains (Mode A).
- Mode B: parse pasted values instead — no tool.
- The comparison, classification, and report are the model's own reasoning over the loaded knowledge — no tool.

## Output

- A severity-classified structural audit report per audited layer (BLOCKER / WARNING / INFO), each finding tied to a specific token and rule.
- A prioritized fix path with the single most important next fix.
- A handoff to the relevant next use case.

## Success criteria

- Every finding is specific — it names a token/value and the rule it violates, not generic advice.
- The user knows the single most important thing to fix next.
- Nothing was written to Figma (this skill is read-only).

## Edge cases

- **A-7 (missing required semantic role/group)** → applies to a family the user's *own* system declares but leaves incomplete — an intent family with `bg` but no `fg`, a role with one size defined and its sibling empty. It does **not** mean "fewer roles than the reference configuration." A system with four type roles is not missing three (global rule 7); check completeness within what exists, not against a template's list.
  - **Not for cross-family symmetry.** Two families that cover different properties are not evidence of a gap: family X having a border token does not make family Y's missing border a finding. That is a grid, and a grid is a template wearing an `[A-7]` label. The test: can you point at something in the system that is broken, dangling, or unusable *right now*? If substantiating the gap requires asking the user whether some UI exists, it is a **question to ask**, not a WARNING to file — put it under open questions, not in the findings list, and don't let it carry a severity or a slot in the fix path.
- **Contrast in a structural audit** → the scope boundary is real: this skill audits structure, `accessibility-audit` (UC-6) audits WCAG. But it is **all or nothing**. Volunteering a couple of ratios you happened to notice while resolving aliases is the worst option — the user reads it as "contrast was checked" and stops looking. Either stay structural and route to UC-6, or, if you surface any contrast observation at all, first sweep **every** resolved pair the system defines — every `fg.*` against every background it is valid on, every border that bounds a control, every focus token against the surfaces it must show on — and report every shortfall you find (global rule 8). A partial sweep that misses a foreground token while reporting two borders is a false all-clear.
- **Broken alias chains** → split by target: an alias whose target is DELETED/dangling (the chain terminates before reaching a raw value) is a **BLOCKER [A-3]**; an alias whose target is merely UNREADABLE (it lives in an external/unpublished library) is **INFO (cannot verify)**. In both cases continue auditing the resolvable tokens.
- **No detectable structure** (raw styles only) → report that this is closer to greenfield and route to `build-foundation-layer` (UC-2) or `fill-foundation-layer` (UC-5).
- **Very large file** → audit the requested layer(s) first; state clearly what was and wasn't covered.
- **Missing value in Mode B** → ask for it; never estimate a value to complete a finding.

## Hands off to

`migrate-tokens` (UC-4) · `fill-foundation-layer` (UC-5) · `accessibility-audit` (UC-6) · `lint-naming` (UC-14)
