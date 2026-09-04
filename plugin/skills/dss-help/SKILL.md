---
name: dss-help
description: Use when the user asks what this plugin or the Design Systems Surf MCP can do, where to start, which capability fits their situation, or why something is unavailable to them. Also use as the fallback when a design-system request does not match any other DSS skill, when the DSS MCP is not connected or authentication fails, and when the user has no entitlement, an expired one, or is reaching for a product they have not bought. Triggers include "what can the dss plugin do", "what can you help me with", "where do I start", "why can't I see my products", "it says I'm not entitled", "how do I get access".
---

# DSS Foundations — Help & Navigation

Answer "what can this do", point people at the right capability, and handle the three states where nothing else can help: not connected, not entitled, and no matching use case.

Speak to a person, not to a router. Do not read out skill names, tool names, or use-case IDs unless the user is clearly technical and asks for them.

## Check state before answering

Call `list_entitlements` **now**, in this turn, even if it was called earlier in the conversation. Entitlements expire between turns, and a remembered result is worse than no result — it reads as current and is not. Its fresh output decides which section below applies. It returns **every** row for the signed-in email, including expired ones, which is what distinguishes "lapsed" from "never bought".

If another DSS tool has already reported lapsed access, that report is authoritative and was read from the database while serving the request. Do not weigh it against an earlier entitlement result, do not call it a sync problem, and do not steer the user away from the renewal link.

| What comes back | What it means | Go to |
|---|---|---|
| An authentication error | Not connected | *Not connected* |
| An empty list | Signed in, never purchased | *Nothing purchased* |
| Rows, all `expired` or past `expires_at` | Lapsed | *Lapsed* |
| Some rows usable | Entitled | *What it can do* |

An entitlement is usable when `status` is `active` **and** `expires_at` is either empty or still in the future. A row marked active with a past date is lapsed — treat it as such.

## Not connected

Say the methodology lives behind their Design Systems Surf account and the connection needs authorising once. Give the steps as they would type them:

```
/mcp
```

then pick `dss-foundations:design-systems-surf` and follow the browser prompt. **They must use the email address they bought with** — that is what decides what they can see, and a different address is the single most common cause of an empty library.

You cannot authorise it for them. Do not attempt to, and do not offer to work around it — without the connection there is no methodology, and answering from general design-token knowledge would be worse than waiting.

## Nothing purchased

Signed in, no rows. Two possibilities, and it is worth naming both because the fix differs:

1. **Wrong email.** They bought with a different address than the one they authorised with. Ask which address they used at checkout, and have them re-authorise with it.
2. **No purchase yet.** Point them at <https://designsystems.surf/products> for individual Foundations, or <https://designsystems.surf/membership> for DSS Pro, which unlocks everything.

If they insist a purchase exists, do not argue — send them to hey@designsystems.surf with the address they used.

## Lapsed

They had access and no longer do. Match the message to what lapsed, and be specific about what they are getting back — a generic "renew" prompt on a page they have already paid for reads badly.

**DSS Pro ended.** It unlocked every layer, so everything is gone at once. Renewing restores all of it:

> Your DSS Pro subscription ended on <date>, so the methodology is locked. Manage or restart it here: https://billing.stripe.com/p/login/00wdR88pQ4X77aJ3ke1B600

**One Foundation ended.** Only that layer is gone; say which, and say what still works:

> Your Color Foundation access ended on <date>. Typography and Spacing still work, so I can help with those now. To get Color back: https://billing.stripe.com/p/login/00wdR88pQ4X77aJ3ke1B600

**Several ended.** List them by name, then offer the comparison honestly — if they are renewing three or more separately, DSS Pro is worth mentioning as the cheaper route, once, without pushing.

Always use the Stripe billing portal for anything they previously paid for. Send them to the product pages only for something genuinely new.

## Reaching for something they never bought

Different from lapsed, and the message should be too. They own some layers and asked about one they do not:

> Motion is not part of what you own — you have Color, Typography and Spacing. I can work on those now. Motion Foundation is at https://designsystems.surf/products, or DSS Pro covers every layer: https://designsystems.surf/membership

Then continue with what they *can* do rather than ending on the pitch. Never audit, generate, or describe a layer they are not entitled to, even partially, and even if they ask again — the methodology for it is not loaded and inventing it is the one thing this assistant must never do.

## What it can do

For an entitled user asking what is available. Describe capabilities, not skills, and shape the list around what they own:

**Decide why the system exists.** Before any tokens: the problem it solves, the outcomes it should move, who it serves, what is explicitly out of scope — sharpened and stress-tested, then written up as a portable Goals Record. This is the Define stage, and it is where a system that nobody adopts usually went wrong.

**Plan a system.** Which of the eight layers to build and in what order, for their product and platform.

**Build a layer.** Colour, typography, spacing, layout, radius, elevation, border or motion — generated to the methodology from their brand inputs, then written into their Figma file after they confirm.

**Fix what exists.** A structural audit of what is wrong and what to fix first; a WCAG pass on contrast and focus; a naming lint; a reviewed rename-and-restructure pass; a check that the layers agree with each other; or generating a layer they never did, in harmony with the ones they have.

**Decide.** Pressure-test a specific choice — primitive or semantic, how many steps, which mode strategy — or check a change before they make it, or work out whether to add a token or reuse one.

**Hand off.** A developer implementation contract, or a conversion to CSS, Style Dictionary, DTCG, Swift, Android XML or Compose.

**Explain.** A briefing shaped for developers, a PM, leadership, or a designer joining the team.

Then ask which of these is closest to what they are doing, and route there. One question, not an interview.

## Nothing fits

The honest fallback. Work out which case it is:

- **Adjacent to foundations** — near the token layer but not squarely on it. Name the closest capability and offer it, saying plainly what it will and will not cover.
- **Component-level, product design, or application code** — outside the scope. Say so in one sentence, without apology, and say what the boundary is: this covers the foundation token layer, not what sits on top of it.
- **A methodology question with no task behind it** — that is `methodology-qa`; hand it over rather than answering here, so the answer is grounded in the loaded documents.
- **"We need a design system" with no stated problem** — that is the Define stage, not a build request. Hand to `define-goals` rather than asking which layer they want.
- **Genuinely unclear** — ask one clarifying question. Which layer, or what they are trying to end up with. Do not enumerate options at them.

Never invent a capability that does not exist, and never promise Figma writes without checking that a Figma server with `use_figma` is connected — the local Dev Mode server cannot write.
