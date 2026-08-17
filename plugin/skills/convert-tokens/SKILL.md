---
name: convert-tokens
description: Use when the user wants to convert or export a set of tokens between formats — Figma variables, CSS custom properties, Style Dictionary JSON, DTCG, iOS Swift, Android XML, or Kotlin Compose — without changing their meaning. Triggers include "convert these tokens to DTCG", "turn my CSS variables into Style Dictionary", "export my Figma variables as JSON", "give me these tokens as iOS Swift / Android XML". Parses the source into a neutral model, emits the target faithfully, and flags anything the target cannot represent. This is a bare format conversion — when the request is developer-facing ("give my devs the tokens as Swift", "handoff", "implementation contract"), use generate-handoff instead, which calls this skill internally.
---

# Convert Tokens

Convert a token set from one format to another without altering its meaning — always source → neutral model → target — and warn explicitly on any lossy conversion.

- **Use case:** UC-13
- **Journey:** J4 — Utility
- **Figma access:** read (only if the source is Figma)

> The global rules in the `dss-foundations` skill apply (never invent values, Write rule, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user wants tokens moved between toolchains. It is also invoked by `generate-handoff` (UC-12) to emit a non-CSS target format. This skill only serializes — it never edits token meaning; if the tokens are structurally wrong, route to `migrate-tokens` (UC-4). Because output is text/code, this skill never calls `figma.write`.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `methodology/token-formats` — the neutral model, each format's shape, and what each can and cannot represent.
2. `methodology/token-naming` — to preserve or normalize names correctly during conversion.

## Preconditions

- A source token set exists.
- **Mode A:** the source is a connected Figma file (read). **Mode B:** the user pastes the source tokens in a known format.
- Source and target formats are known (else ask — see *Clarifying questions*).

## Inputs

- The source token set (Figma file or pasted values).
- The source format (Figma variables / CSS / Style Dictionary JSON / DTCG / iOS Swift / Android XML / Kotlin Compose).
- The target format.

## Clarifying questions (ask before converting; never guess a value or format)

- What are the source and target formats?
- Is the source a connected Figma file, or will you paste it?
- Preserve naming exactly, or normalize to the DSS convention during conversion?
- Are modes (light/dark, density, breakpoints, reduced-motion) or aliases present that must survive the conversion?

## Procedure

1. **Parse the source.** Read the Figma variables (Mode A) or the pasted values (Mode B) into the neutral token model — structure, names, modes, and alias chains intact. Never estimate a missing value.
2. **Map naming.** Preserve names exactly, or normalize per `methodology/token-naming` if the user asked — never silently rename.
3. **Emit the target.** Produce the target format faithfully from the neutral model, keeping structure, naming, modes, and aliases per `methodology/token-formats`.
4. **Report lossy conversions.** List anything the target format cannot express (e.g. a mode, an alias, a unit) explicitly. Never drop a token or a mode silently.
5. **Deliver + offer.** Return the converted set as copy-ready text/code and offer another target format or a handoff.

## Tools required

Backing MCP tools — knowledge comes from the `dss-library` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — read the source token set when the source is Figma (Mode A only).
- Parsing, model-mapping, and emitting the target format are the model's own output over the loaded knowledge — no tool.

## Output

- The token set in the target format, as copy-ready text/code.
- Explicit lossy-conversion notes listing anything the target cannot represent.
- An offer of an additional target format or a handoff.

## Success criteria

- Round-trip meaning is preserved — no value silently changed, no token or mode silently dropped.
- Every lossy conversion is named, with what was lost and why.
- Names are preserved exactly, or normalized only as the user requested.

## Edge cases

- **Lossy target** (format cannot express a mode, alias, or unit) → warn explicitly and name each dropped/flattened item; never omit silently.
- **Malformed source** → report exactly what could not be parsed; convert the rest and say what was skipped.
- **Unresolvable alias** → flag as a note and continue with resolvable tokens.
- **Source really needs restructuring** → this skill never edits meaning; route to `migrate-tokens` (UC-4).
- **Figma not connected (source is Figma)** → Mode B: ask the user to paste the source values.

## Hands off to

`generate-handoff` (UC-12) — which invokes this skill to emit non-CSS target formats. Alternative when the tokens themselves need fixing: `migrate-tokens` (UC-4).
