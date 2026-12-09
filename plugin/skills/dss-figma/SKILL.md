---
name: dss-figma
description: "Use only to copy the user's design system from the Design Systems Surf cabinet (the DSS editor) into Figma as variables, to update Figma after that system changed, or to compare a Figma file with that cabinet system. Not for working on Figma variables in their own right: auditing, building, fixing or converting tokens in a Figma file is dss-tokens. Triggers include \"put my DSS design system into Figma\", \"sync our cabinet system to Figma\", \"create Figma variables from my DSS system\", \"update the Figma library after my changes in DSS\", \"is our Figma file in sync with the cabinet\"."
---

# Cabinet system ↔ Figma

The cabinet system is the source; Figma gets a copy as variables. The export builds that copy, so names, modes and aliases match what the editor holds.

## Before anything

- **Which Figma tools are connected?**
  - `use_figma` present (Figma's remote server): you can write.
  - Only read tools (`get_variable_defs`, the local Dev Mode server): you can compare, not write. Say so, and that writing needs Figma's remote server:
    ```
    /plugin marketplace add anthropics/claude-plugins
    /plugin install figma@claude-plugins
    ```
    You cannot run those commands yourself — the user runs them, then restarts the session.
  - No Figma tools: give the user the export files to import or apply themselves.
  Never say variables were written when only read tools were available.
- **Which system and which state?** `list_design_systems` if unclear. A team library should usually get a published version; a working file the draft. Ask when it matters, and say which one you used.

## Write the system into Figma

Call `export_design_system` with `format: "figma"` first, without reading the files yet. Its reply lists the files (one per collection and mode, plus one with every variable) with their sizes, and a `note` with the current import steps.

**A whole system: Figma's own import is the exact way.** The files are in Figma's variables format, and a full system runs to hundreds of thousands of characters, too much to pass through a conversation without risk. Relay the `note`: the user downloads the export from the editor (Export → Figma variables), then in Figma creates each collection named as its file and imports its modes, in the order of the README; or gives the all-variables file and its README to Figma's AI. Offer to check the result afterwards (*Compare*, below).

**With `use_figma`, write it yourself when the change is small** — an update after the system changed, one collection, a handful of variables — or when the user asks you to do the whole thing anyway (say it will take many steps):

1. Read the target file's current variables, so you neither duplicate nor overwrite what you weren't asked to.
2. Read the export files you need, following `next_offset`; for an update, only what differs (`get_tokens` narrows it).
3. Show the plan: collections and modes to create, variables to add or update (counts per collection), aliases kept as aliases, existing variables that differ. Variables in the file that aren't in the export stay unless the user says to remove them.
4. After a yes, write in batches, primitives before the semantic variables that alias them.
5. Read back and report what landed: counts per collection and mode, and any item that failed, by name. Never leave the file's state unclear.

Text styles and shadows aren't variables, so the export leaves them out and the `note` counts them. If the user wants them in Figma, create them as text and effect styles with `use_figma` from `get_tokens` (typography, elevation).

## Compare Figma with the cabinet

1. Read the file's variables, resolving aliases.
2. Read the system with `get_tokens` (all themes), or the figma export for its exact names.
3. Report per collection: missing in Figma, missing in the cabinet, same name with a different value (per mode), aliases that point elsewhere. Values side by side.
4. Ask which side is right. Changes to the cabinet go through `dss-system`; changes to Figma, through the write above.

This server has no import from Figma. To bring a whole Figma file into the cabinet, the user attaches the .fig or its variables JSON in the cabinet's own assistant (Surfy), which reads it there. A few values are a change in `dss-system`, value by value, with the user confirming each.

## Methodology

Load when a mapping question comes up (how a mode or a composite token should look in Figma):

1. `methodology/token-formats` — §2.1 Figma variables and §2.8 composite tokens.
