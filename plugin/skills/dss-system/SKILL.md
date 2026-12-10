---
name: dss-system
description: "Use for the user's own design system in the Design Systems Surf cabinet (the DSS editor). Covers building UI or code with its tokens, explaining it to a developer, PM, lead or new teammate, exporting it (CSS, DTCG, Markdown spec, a guide for coding agents) or handing it off to developers, auditing it (blockers, warnings, contrast, AI-readiness), creating a new system, and changing one — setting brand colors or type, building out or fixing a foundation, renaming, restructuring, checking a change before making it, undoing one. Triggers include \"my design system\", \"our DSS system\", \"build this screen with our tokens\", \"which token do I use for…\", \"explain our color system\", \"export my tokens\", \"audit my system\", \"fix the blockers\", \"make our primary color…\", \"is it safe to change…\", \"create a design system for…\". For tokens that live only in Figma or in code, use dss-tokens; to put a cabinet system into Figma, dss-figma."
---

# Your design system in the DSS cabinet

The user's design systems live in the Design Systems Surf cabinet. The server reads them and changes them with the DSS editor's own engine: the engine holds the token model, refuses what would break it, and runs the checks on every change. Its instructions give the order of work and the tools. This skill adds how to work with the person around them.

## Start

1. Find the system. Call `list_design_systems` when it isn't clear which one is meant; with several and none named, ask which.
2. If a tool refuses (no access to design systems, access ended, signed out), say what it said and hand over to `dss-help`. Never work around a refusal.
3. No systems yet: offer to create one (see *Create a system*).
4. The tools read the **draft** unless asked for a published version. When it matters — a handoff, a release, "what's live" — ask which one the user means.
5. Values change whenever the user edits in the cabinet. After they say they changed or published something, read again; never reuse values from earlier in the conversation.

If it's unclear whether the tokens the user means are in the cabinet at all, check `list_design_systems` and ask. Tokens that live only in a Figma file or in code are `dss-tokens`.

## Build with it (UI and code)

- Read `get_design_system` first: its guide for agents says what each token is for and not for, the contrast pairs, focus and the rules. Build with those tokens.
- Use semantic tokens in product code, never raw palette steps or literal values. Exact values per theme: `get_tokens`; one token in depth (alias chain, contrast it's held to, where it's used): `get_tokens` with `name`.
- When the system has no token for what the screen needs, say so and offer to add one (see *Change it*). Never invent a token name or a value.

## Explain it or onboard someone

- Read `get_design_system`, and `get_foundation` for each foundation in question. Name real tokens and real values from them.
- Shape it for the audience: a developer gets names, CSS variables, modes and the rules; a PM or lead gets what the system decides and what it protects; a designer joining the team gets the tokens they'll use most and the mistakes to avoid.
- When they ask *why* the model works this way, load the methodology (below) and answer from it.

## Export and hand off

- `export_design_system`: `agents` (the guide for coding agents), `css` (tokens.css), `dtcg` (W3C JSON), `md` (a spec per foundation), `figma` (variables JSON — for writing them into Figma, use `dss-figma`). Long files come in chunks: follow `next_offset`.
- A whole file runs to tens of thousands of characters. Read it through the tool when you'll write it into the user's project yourself; if they only want the file, the editor's Export gives it whole (the reply's `editor_url`) — say so instead of pasting it into the chat.
- Say which state you exported (draft or version) and its date.
- For a developer handoff, give the CSS or DTCG export plus the `agents` guide, and the mode selectors from the export. Load `methodology/dev-handoff` when the user wants the full contract.
- A format the export doesn't have (Swift, Android XML, Compose, Style Dictionary): convert from the DTCG export by `methodology/token-formats`, and list anything the target can't represent.

## Audit it

- `get_checks` (the whole system or one foundation): blockers, warnings and AI-readiness gaps, as the cabinet's Checks window lists them. `get_foundation` adds accessibility in brief; the foundation's report tool measures in depth.
- Report blockers first, then warnings, then readiness gaps; each with what, where and why, and the tokens involved. Name the single most important fix.
- Contrast: quote the server's measured ratios with the two values they come from. Never estimate one. Whether a pair below its threshold ships is the user's call; say what would clear it and let them decide.
- A system is judged against the model, never against a template's counts: a different number of roles or steps is not a finding.
- Offer to fix what the user picks; don't start fixing unasked.

## Change it

Follow the server's order of work (its instructions): read the foundation's rules (`get_edit_tools`, or `get_foundation_rules` where the server lists it), read the model, then the smallest change at the lowest layer that does the job. On top of that:

- **Values are the user's.** A brand color, a typeface, a base size: ask for it. Never pick one. The system's *shape* — which roles, how many steps — comes from their product (`methodology/fit-and-defaults`), not from a template.
- **Say what will change before a broad change.** For "make it fit our brand" or "build out spacing", say in a few lines what you'll set and why, and wait for a yes. A specific ask ("primary to #0057FF") needs no preamble.
- **Plans.** A large change comes back as a plan: show the user what it changes and call `apply_plan` only after they agree.
- **Checks.** Read the checks in each result. If blockers went up, fix them or say why you didn't before you report.
- **Conflicts.** When a write answers `conflict`, nothing was saved: tell the user what changed and let them choose. Never choose for them.
- **Report.** What changed, in product terms, and the checks before and after. `undo_edit` takes any change back.
- **Nothing is published.** Changes stay in the draft; the user publishes in the cabinet.

### Check a change before making it

For "is it safe to change X": read the token with `get_tokens` and `name` (where it's used, the contrast it's held to), and `get_foundation` for the rules around it. Say what would move, which pairs would change and by how much, and which checks would fire. Then offer to make it.

### Create a system

Someone starting out ("where do I begin") gets one question first: what the product is and what the system should fix. If they can't say what it should fix, start with its goals (`dss-goals`).

`create_design_system` with the name the user gives. It starts from the editor's neutral defaults: every foundation set up, a graphite brand palette, Light and Dark. Then ask for what only they know — brand colors, typefaces, platforms, themes, density — and set it up foundation by foundation, color and typography first.

## Methodology

The engine's rules and checks are the authority for a cabinet system. Load the methodology when the user asks why, or for a decision the engine leaves open. Call `get_knowledge` once per slug per session:

1. `foundation-model` — tiers, the alias rule, modes, how foundations relate.
2. `methodology/fit-and-defaults` — the model versus one template's configuration.
3. `products/{layer}` — the foundation in question (the eight layers; iconography has no document).
4. `methodology/token-naming` — names for new tokens.
5. `methodology/contrast-accessibility` — what each check measures and why.
6. `methodology/dev-handoff` — the developer contract.
7. `methodology/token-formats` — conversions to formats the export doesn't have.

A document the account can't read is refused by the server; say so and continue with what the engine gives.

## Scope

Foundations and their tokens, and using them in UI and code. Component APIs, product decisions and app architecture are the user's; help with them as you normally would, and keep the system's tokens and rules intact while you do.
