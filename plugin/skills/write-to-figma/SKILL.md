---
name: write-to-figma
description: Internal capability, not user-triggered. Invoked by build-foundation-layer, migrate-tokens, and fill-foundation-layer once a reviewed change set is ready, to write the variables, collections, aliases, modes, and example frames to the user's connected Figma file via Code-to-Canvas. Enforces the global Write rule — confirm before writing, report exactly what changed — and on partial failure reports precisely which items landed. There is no user phrasing that routes here directly.
---

# Write to Figma

Take a prepared, already-reviewed change set — variables, collections, aliases, modes, and example frames — and write it into the user's connected Figma file, under the global Write rule.

- **Use case:** shared capability supporting UC-2, UC-4, UC-5
- **Journey:** cross-journey (internal)
- **Figma access:** read + write

> The global rules in the `dss-foundations` skill apply. This skill exists to enforce one of them — the **Write rule** — so it references it directly rather than restating the full set.

## When this runs

This skill is never triggered by a user request. A calling skill — `build-foundation-layer` (UC-2), `migrate-tokens` (UC-4), or `fill-foundation-layer` (UC-5) — invokes it once it has a reviewed change set ready to commit to the canvas. The caller has already generated, presented, and had the change set reviewed; this skill performs only the write and the reporting around it.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — token model, alias rule, modes (to write structure correctly).
2. `methodology/token-naming` — to preserve correct names on write.

## Preconditions

- A **reviewed change set** is supplied by the calling skill (variables, collections, aliases, modes, example frames).
- **Mode A only:** a Figma file is connected with write permission. If not connected, this skill does not run — the caller falls back to Mode B and returns text/code instead.
- The change set was already presented to the user by the caller; this skill does not re-generate or re-present it.

## Inputs

- The prepared change set from the calling skill.
- Target file/collection context (which collections and modes the write targets).

## Clarifying questions

None of its own. The only user interaction this skill owns is the **confirmation the Write rule requires** before committing the change set. It asks nothing about brand or token values — those were settled upstream.

## Procedure

1. **Read current state.** Use `figma.read` to check what already exists in the target collections/modes, so the write does not clobber unrelated values or duplicate existing ones.
2. **Confirm (Write rule).** Show the user exactly what will be created/changed and get explicit confirmation. Never write silently.
3. **Write.** Use `figma.write` to commit the change set via Code-to-Canvas — collections, variables, aliases, modes, and example frames.
4. **Report exactly what changed.** List what was written. On partial failure, report precisely which items landed and which did not — never leave the file state ambiguous.
5. **Return control.** Hand back to the calling skill with the write result.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — verify current state / avoid clobbering (step 1).
- `figma.write` — commit the reviewed change set (step 3).

## Output

- The reviewed change set written into the user's Figma file (variables, collections, aliases, modes, example frames).
- A precise report of what was written — and, on partial failure, exactly which items landed and which did not.
- Control returned to the calling skill.

## Success criteria

- Nothing was written without explicit confirmation (global Write rule).
- The post-write report matches the actual file state item for item.
- On partial failure, the user knows exactly which items succeeded and which need a retry.

## Edge cases

- **Figma not connected / no write seat** → this skill does not run; the caller falls back to Mode B.
- **Target already contains some items in the change set** → surface the overlap at confirmation; do not overwrite unrelated existing values.
- **User declines at confirmation** → write nothing; return control so the caller can revise the change set.
- **Write partially fails** → report exactly which items were and weren't written; never leave the file state ambiguous.

## Hands off to

Returns control to the calling skill (`build-foundation-layer` · `migrate-tokens` · `fill-foundation-layer`).
