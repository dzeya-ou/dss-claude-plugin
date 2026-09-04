<!--
  Customer-facing README for the PUBLIC marketplace repo.
  `pnpm release` copies this to <public repo>/README.md — GitHub renders the root
  one, so it cannot live inside plugin/. The README at the root of THIS repo is
  the private one and never ships.
-->
# Design Systems Surf — Foundations

A Claude Code plugin for the two stages that come before any component work: **deciding why the system exists** — its goals, outcomes and non-goals — and **building its foundation**, the tokens underneath everything else: **color, typography, spacing, layout, radius, elevation, border, motion**.

It works from the DSS methodology, not from generic design-token advice. The methodology is served from Design Systems Surf and unlocked by your purchase, so the plugin answers from the actual product you own rather than from what a language model happens to remember about design tokens.

## Requirements

- **Claude Code.** The plugin format is specific to it. On claude.ai or Claude Desktop, add `https://my.designsystems.surf/mcp` as a custom connector instead — same methodology and the same entitlement check, without the guided workflows.
- **An active Design Systems Surf purchase.** Design System Goals, any Foundation product, the Foundation Stack, or DSS Pro. What you own decides what the plugin can work on — Goals is sold separately from the eight layers.
- **A Figma MCP server** — optional, and worth understanding before you start:

  ```
  /plugin marketplace add anthropics/claude-plugins
  /plugin install figma@claude-plugins
  ```

  Figma runs two servers. The **remote** one (`mcp.figma.com`, what the plugin above installs) can both read and write, so it is the one you want if you expect tokens written into your file. The **local Dev Mode** server that Figma Desktop binds is read-only — it can audit and export a foundation, but not build one.

  Without either, everything still works: you paste your token values and get text and code back to apply yourself.

## Install

```
/plugin marketplace add designsystems-surf/dss-claude-plugin
/plugin install design-systems-surf@dss-claude-plugin
```

On first use Claude will ask to connect the `design-systems-surf` server. It opens a browser, you enter **the email address you bought with**, and confirm the code sent to it. That is the whole setup — no API keys, no configuration files.

If you own individual products rather than the Stack or Pro, you get exactly those. Everything else reports that you are not entitled to it, rather than guessing.

## What it does

Ask in your own words. The plugin picks the right capability and tells you what it is doing.

**Deciding why**
- *"Help us set our design-system goals"* — facilitates the seven Goals decisions (problem, evidence, outcomes, audience, priorities, constraints, non-goals) and compiles a portable Goals Record
- *"Pressure-test the goals we already wrote"* — checks them for evidence, measurable outcomes and honest non-goals, and names what is still missing

**Starting out**
- *"I'm starting a new design system, where do I begin?"* — recommends which layers to build and in what order
- *"Build a color foundation, my Figma file is empty"* — generates a methodology-correct token model from your brand inputs and writes it to Figma after you confirm

**Fixing what exists**
- *"Audit my foundation"* — structural report classified by severity, with the single most important fix named
- *"Check my color tokens for WCAG contrast"* — accessibility audit against the criteria for that layer
- *"Are my token names consistent?"* — naming lint with a concrete correction per finding
- *"Clean up and restructure my tokens"* — a reviewed old→new migration map, applied only after you approve it
- *"I have color and spacing but no motion"* — generates the missing layer in harmony with what you already have
- *"Do my layers agree with each other?"* — cross-layer consistency check

**Deciding and explaining**
- *"Should this be a primitive or a semantic token?"* — options weighed against methodology criteria, with a recommendation and the conditions that would flip it
- *"I want to change my base radius from 8 to 12 — is that safe?"* — downstream impact before you act
- *"Should I add a new token or reuse one?"* — governance guidance on how the system should grow
- *"Explain our color system to the engineering team"* — a briefing shaped for that audience
- *"Onboard me to this design system"* — a role-shaped tour of the actual tokens

**Handing off**
- *"Generate the developer handoff for my spacing tokens"* — the implementation contract your developers need
- *"Convert these tokens to DTCG"* — format conversion that flags anything the target cannot represent

## How it behaves

Five rules hold across every capability:

**It never invents a value — or a direction.** If a brand input or token value is missing, it asks. In the goals stage the same rule covers your problems, priorities and metrics: it helps you state and challenge them, never authors them for you. A plausible-looking answer you did not choose is worse than a question.

**It confirms before writing to Figma.** You see exactly what will be created or changed, and afterwards exactly what was written. On partial failure it says which changes landed and which did not.

**It works without Figma.** Paste your values; get text and code back. No capability is blocked by a missing connection.

**Reference configurations are examples, not rules.** The Foundation products ship one worked configuration — a token count, a set of roles, a scale. The plugin derives your system's shape from your product instead of handing you someone else's numbers to approve or trim.

**It stops at the boundary.** Goals and foundation tokens are the scope. Component design and application code are not, and it says so instead of improvising.

## Troubleshooting

**"No active products found."** The email you authenticated with has no active purchase attached. It is usually a different address than the one used at checkout. Write to hey@designsystems.surf and we will look.

**Something says you are not entitled.** Expected if you bought individual products — each Foundation layer is sold separately, and so is Design System Goals. The Foundation Stack and DSS Pro unlock every layer; Goals is its own product.

**Figma writes fail.** The local Dev Mode server cannot write — it exposes read tools only. Writing tokens into a file needs the remote Figma server (`mcp.figma.com`), which is what the official Figma plugin installs. Without any Figma server the plugin falls back to pasted values automatically, so nothing is blocked, it just becomes manual.

**Answers look generic.** They should never be. If the plugin answers a methodology question without loading the documentation first, that is a bug — please report it.

## Skipping the approval prompt

Claude Code asks before each tool call. To let the plugin's tools run without prompting, add this to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["mcp__plugin_design-systems-surf_design-systems-surf__*"]
  }
}
```

Or run `/permissions` and add the same rule there. All five tools are read-only against your own account — they list what you own, load methodology, and mint short-lived download links. Nothing writes to Figma without a separate confirmation.

## Updating

```
/plugin marketplace update dss-claude-plugin
```

Methodology updates arrive on their own — it is served, not bundled, so you always get the current version.

## Support

hey@designsystems.surf · [designsystems.surf](https://designsystems.surf)
