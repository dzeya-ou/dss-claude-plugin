<!--
  Customer-facing README for the PUBLIC marketplace repo.
  `pnpm release` copies this to <public repo>/README.md — GitHub renders the root
  one, so it cannot live inside plugin/. The README at the root of THIS repo is
  the private one and never ships.
-->
# Design Systems Surf

A Claude Code plugin for working on design systems with the DSS methodology: **your own system in the Design Systems Surf cabinet** — reading it, building with it, changing it, exporting it, putting it into Figma — and **tokens anywhere else**, in a Figma file or in code: auditing them, building a foundation layer, cleaning them up, handing them off. Plus the step before any of it: **deciding why the system exists**.

It works from the DSS methodology and the DSS editor's own engine, not from generic design-token advice. Changes to a cabinet system are made by the same engine the editor uses, so they follow its rules and run its checks.

## Requirements

- **Claude Code.** The plugin format is specific to it. On claude.ai or Claude Desktop, add `https://my.designsystems.surf/mcp` as a custom connector instead: the same tools and the same access, without the guided workflows.
- **A Design Systems Surf account.** **DSS Pro** opens your design systems in the cabinet and every methodology document. A single **Foundation** product or **Design System Goals** opens that product's methodology and files.
- **A Figma MCP server** — optional, and worth understanding before you start:

  ```
  /plugin marketplace add anthropics/claude-plugins
  /plugin install figma@claude-plugins
  ```

  Figma runs two servers. The **remote** one (`mcp.figma.com`, what the plugin above installs) can both read and write, so it is the one you want if you expect variables written into your file. The **local Dev Mode** server that Figma Desktop binds is read-only.

  Without either, everything still works: you paste token values and get text and code back to apply yourself.

## Install

```
/plugin marketplace add dzeya-ou/dss-claude-plugin
/plugin install design-systems-surf@dss-claude-plugin
```

On first use Claude will ask to connect the `design-systems-surf` server. It opens a browser, you enter **the email address you bought with**, and confirm the code sent to it. That is the whole setup — no API keys, no configuration files.

If you own individual products rather than the Stack or Pro, you get exactly those. Everything else reports that you are not entitled to it, rather than guessing.

## What it does

Ask in your own words.

**Your design system** (DSS Pro)
- *"Build this settings screen with our design system"* — reads the system's AGENTS.md and builds with its tokens
- *"Make our primary color #0057FF and fix whatever that breaks"* — changes the draft with the editor's engine and reports the checks before and after
- *"Create a design system for our banking app"* — a new system in your cabinet, set up from your brand inputs
- *"Audit our system"* — blockers, warnings, contrast and AI-readiness gaps, with the most important fix named
- *"Is it safe to change our base radius from 8 to 12?"* — what would move and which checks would fire, before you change it
- *"Explain our color system to the engineering team"* — a briefing built from the real tokens
- *"Export our tokens as CSS"* — AGENTS.md, CSS, DTCG or a Markdown spec, from the draft or a published version

**Figma**
- *"Put our design system into Figma"* — writes it as variables (collections, modes, aliases) after you confirm
- *"Is our Figma file in sync with the cabinet?"* — the differences, value by value

**Tokens in Figma or code**
- *"Audit my Figma variables"* — structural report by severity; contrast and naming on request
- *"Build a color foundation, my Figma file is empty"* — generated from your brand inputs, written after you confirm
- *"Clean up and restructure my tokens"* — a reviewed old→new map, applied only after you approve it
- *"Convert these tokens to DTCG"* / *"Generate a developer handoff"* — flags anything the target can't represent

**Questions and goals**
- *"Should this be a primitive or a semantic token?"* — options weighed against the methodology, with a recommendation
- *"Where do I start?"* — which foundations first, and in what order, for your product
- *"Help us set our design-system goals"* — the seven Goals decisions, stress-tested, compiled into a Goals Record

## How it behaves

**It never invents a value — or a direction.** A missing brand color or typeface is asked for. In the goals stage the same rule covers your problems, priorities and metrics.

**It says what it will change before a broad change**, and shows a large change as a plan you approve first. Every change to a cabinet system can be undone, and only the draft changes: you publish in the cabinet.

**It confirms before writing to Figma**, and afterwards reports exactly what was written.

**It measures contrast instead of assuming it**, and leaves the decision on a pair that falls short to you.

**Reference configurations are examples, not rules.** Your system's shape comes from your product, not from a template's counts.

## Troubleshooting

**"No active products found."** The email you authenticated with has no purchase attached. It is usually a different address than the one used at checkout. Write to hey@designsystems.surf and we will look.

**Your design systems say they need DSS Pro.** Design systems in the cabinet come with DSS Pro. Individual Foundations and Design System Goals open their own methodology and files.

**Something says you are not entitled.** Expected if you bought individual products — each Foundation layer is sold separately, and so is Design System Goals.

**Figma writes fail.** The local Dev Mode server cannot write — it exposes read tools only. Writing tokens into a file needs the remote Figma server (`mcp.figma.com`), which is what the official Figma plugin installs. Without any Figma server the plugin falls back to pasted values automatically, so nothing is blocked, it just becomes manual.

**Answers look generic.** They should never be. If the plugin answers a methodology question without loading the documentation first, that is a bug — please report it.

## Approval prompts

Claude Code asks before each tool call, and the plugin needs nothing more than that. If the prompts for reading get repetitive, you can approve these read-only tools in `~/.claude/settings.json` — optional, and the tools that change a design system still ask every time:

```json
{
  "permissions": {
    "allow": [
      "mcp__plugin_design-systems-surf_design-systems-surf__list_design_systems",
      "mcp__plugin_design-systems-surf_design-systems-surf__get_design_system",
      "mcp__plugin_design-systems-surf_design-systems-surf__get_foundation",
      "mcp__plugin_design-systems-surf_design-systems-surf__get_tokens",
      "mcp__plugin_design-systems-surf_design-systems-surf__get_checks",
      "mcp__plugin_design-systems-surf_design-systems-surf__list_knowledge",
      "mcp__plugin_design-systems-surf_design-systems-surf__get_knowledge"
    ]
  }
}
```

## Updating

```
/plugin marketplace update dss-claude-plugin
```

The methodology and the tools are served, not bundled, so they update on their own.

## Support

hey@designsystems.surf · [designsystems.surf](https://designsystems.surf)
