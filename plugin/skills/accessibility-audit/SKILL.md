---
name: accessibility-audit
description: Use when the user wants to check a foundation layer's tokens against WCAG — contrast, focus visibility, resize, reduced-motion, and other layer-specific criteria. Triggers include "run an accessibility audit on my [layer]", "is my contrast compliant", "check my foundation for WCAG issues", "does my color pass AA". Resolves each token's real value, applies the layer's accessibility checks, and returns a severity-classified report with concrete fixes.
---

# Accessibility Audit

Audit a foundation layer's tokens against the layer-specific WCAG checks and return a severity-classified report — every finding tied to a real criterion, a current value, a required threshold, and a concrete fix.

- **Use case:** UC-6
- **Journey:** J2 — Adopt-into-existing (also runs on generated output from J1)
- **Figma access:** read

> The global rules in the `dss-foundations` skill apply (never invent values, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user asks whether a foundation layer is accessible. This skill is also called as a verification step by `build-foundation-layer` (UC-2), `migrate-tokens` (UC-4), and `fill-foundation-layer` (UC-5) after those skills produce or change tokens. Scope is the **token layer only** — component, media, and content accessibility are out of scope and must be stated, not silently skipped.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `methodology/contrast-accessibility` — the per-layer WCAG criteria and thresholds (always).
2. `products/{layer}` — the target layer's token architecture, so values resolve to the right roles.
3. `methodology/fit-and-defaults` — always: audit the system the user has, not the shape a template ships. A role count or scale size that differs from a reference configuration is never a finding. Every ratio is computed from resolved values, never asserted or carried forward (global rule 8), and the report ends at the user's decision — this skill never changes a token.

## Preconditions

- The target layer is known (else ask which layer to audit).
- **Mode A:** a Figma file is connected with read permission. **Mode B:** no Figma — the user pastes token values; skip the read step and audit the pasted set.
- All values the checks require are present; if any are missing, ask before running — never estimate.

## Inputs

- The layer to audit.
- A connected Figma file (Mode A) or pasted token values (Mode B).
- WCAG target level (default 2.1 AA).

## Clarifying questions (ask before auditing; never estimate a missing value)

- Which layer am I auditing?
- WCAG target level — default 2.1 AA, or do you need AAA / 2.2?
- Are any values missing that I should collect before running?

## Procedure

1. **Resolve values.** Read variables and resolve each alias chain (Semantic → Primitive → Scale → raw value) via `figma.read` (Mode A), or use the pasted values (Mode B). If a value the checks need is missing, stop and ask.
2. **Run the layer's checks.** Apply the layer-specific criteria from `methodology/contrast-accessibility` — e.g. Color: text contrast, non-text contrast, focus visibility, color-as-sole-signal; Typography: large-text classification, resize, line-height; Motion: flash frequency, pause/stop/hide, reduced-motion.
3. **Classify each finding.** Assign BLOCKER / WARNING / INFO, and for each record: the WCAG criterion, the current value, the required threshold, what breaks, and how to fix it.
4. **Report.** Emit the standard audit format (below): per-finding detail, then summary counts and a ship recommendation.
5. **Route.** Offer the next step — `migrate-tokens` (UC-4) to fix findings, or `generate-handoff` (UC-12) once the layer is clean.

## Standard report format

- **Per finding:** severity · WCAG criterion · token(s) · current value · required threshold · what breaks · how to fix.
- **Summary:** count by severity (BLOCKER / WARNING / INFO).
- **Recommendation:** one of FIX BLOCKERS / REVIEW WARNINGS / READY TO SHIP — a recommendation against the WCAG thresholds, not a verdict on the product. Conformance target is the user's call (global rule 8); say what falls short and what it would take, then let them decide. Never imply a system must change, and never change one here.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read variables and resolve alias chains to real values (Mode A). Read-only; this skill never writes.
- Applying the WCAG checks is the model's own reasoning over the loaded knowledge — no tool.

## Output

- A severity-classified accessibility report in the standard format: per-finding detail, summary counts, and a ship recommendation.
- A stated scope boundary (token layer only) and a routing offer to fix or hand off.

## Success criteria

- Every finding cites a real WCAG criterion and a concrete, actionable fix.
- Scope is the token layer only; out-of-scope items are named, not silently skipped.
- No value was invented — missing values were asked for, not estimated.

## Edge cases

- **Missing values** → ask before running; never estimate a token value to complete a check.
- **Unresolvable alias chain** → flag as INFO and continue auditing the resolvable tokens.
- **Out-of-scope request** (component / media / content accessibility) → state the scope boundary and what the token-layer audit does cover.
- **Layer has no accessibility criteria** (e.g. purely structural) → say so plainly rather than manufacturing findings.
- **Typography / Mode B (pasted size + weight values)** → emit the mandatory Large-Text classification table IMMEDIATELY from the pasted size + weight values. Any resize-unit (WCAG 1.4.4) clarification is asked IN PARALLEL — it never gates or delays the table.

## Hands off to

`migrate-tokens` (UC-4) to fix findings · `generate-handoff` (UC-12) once clean. Called as a verification step by `build-foundation-layer` (UC-2), `migrate-tokens` (UC-4), and `fill-foundation-layer` (UC-5).
