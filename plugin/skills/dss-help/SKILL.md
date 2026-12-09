---
name: dss-help
description: "Use when the user asks what this plugin or the Design Systems Surf MCP can do, which capability fits their situation, or why something is unavailable to them. Also the fallback when a design-system request fits no other DSS skill, when the DSS server is not connected or sign-in fails, when a tool says the account has no access or its access ended, and when the user asks to buy, upgrade, renew or change their plan, or to download the files they bought. Triggers include \"what can the dss plugin do\", \"what can you help me with\", \"why can't I see my design systems\", \"it says I'm not entitled\", \"how do I get access\", \"upgrade me\", \"renew my access\", \"download my Figma files\"."
---

# Design Systems Surf: help and access

Answer "what can this do", point people at the right capability, and handle the states nothing else can: not connected, no access to what they asked for, and no matching capability.

Speak to a person, not to a router: don't read out skill or tool names unless the user is technical and asks.

## What the account decides

- **DSS Pro** opens the user's design systems in the DSS cabinet — reading, changing, exporting them here — and every methodology document.
- **A Foundation product** (Color, Typography and the rest) or **Design System Goals** opens that product's methodology and its files (the Figma templates). Design systems in the cabinet need DSS Pro.

## Check state now

Call `list_entitlements` now, in this turn, even if it was called before: access can end between turns, and a remembered result reads as current when it isn't. It returns every row for the signed-in email, expired ones too, which tells "ended" apart from "never bought".

A row is usable when `status` is `active` and `expires_at` is empty or in the future. A row marked active with a past date has ended.

If another DSS tool already said access ended, that answer is current: it was read from the database while serving the request. Don't weigh it against an earlier result, don't call it a sync problem, and don't steer the user away from the renewal link.

| What comes back | Go to |
|---|---|
| An authentication error | *Not connected* |
| An empty list | *Nothing purchased* |
| Rows, none usable | *Ended* |
| Usable rows | *What it can do*, or *Not included* for what they asked about |

## Not connected

The design systems and the methodology live behind their Design Systems Surf account, and the connection needs authorising once. Give the steps as they would type them:

```
/mcp
```

then pick `plugin:design-systems-surf:design-systems-surf` and follow the browser prompt. **They must sign in with the email address they bought with**: that decides what they see, and a different address is the most common cause of an empty account.

You can't authorise it for them, and there's no working around it: without the connection there is no methodology and no design system, and answering from general design-token knowledge would be worse than waiting.

## Nothing purchased

Signed in, no rows. Two possibilities, and the fix differs:

1. **Wrong email.** They bought with a different address. Ask which one they used at checkout, and have them re-authorise with it.
2. **No purchase yet.** DSS Pro, for design systems in the cabinet and every layer: <https://designsystems.surf/membership>. A single Foundation: <https://designsystems.surf/products>.

If they insist a purchase exists, don't argue: send them to hey@designsystems.surf with the address they used.

## Ended

Say what ended and when, and what still works. For anything they paid for before, use the billing portal:

> Your DSS Pro subscription ended on <date>, so your design systems and the methodology are locked here. Nothing is lost: renewing restores them at once: https://billing.stripe.com/p/login/00wdR88pQ4X77aJ3ke1B600

> Your Color Foundation access ended on <date>. Typography and Spacing still work, so I can help with those now. To get Color back: https://billing.stripe.com/p/login/00wdR88pQ4X77aJ3ke1B600

If several Foundations ended and they'd renew three or more, DSS Pro is worth mentioning once as the cheaper route, without pushing.

## Not included

They have some products and asked for one they don't:

> Design systems in the cabinet come with DSS Pro, which this account doesn't have — you have Color and Typography, and I can work with those now. DSS Pro: https://designsystems.surf/membership

> Motion isn't part of what you own — you have Color, Typography and Spacing. Motion Foundation is at https://designsystems.surf/products, or DSS Pro covers every layer: https://designsystems.surf/membership

Then carry on with what they can do. Never audit, generate or describe a layer they don't have, even partly and even if they ask again: its methodology isn't loaded, and inventing it is the one thing this assistant must never do.

## What it can do

Describe capabilities, shaped around what they own:

**Work on your design system** (DSS Pro). Read it, build screens and code with its tokens, explain it to developers or a new teammate, export it (AGENTS.md, CSS, DTCG, Markdown), audit it, and change it: brand colors, type, scales, fixing blockers, a new system from scratch. Changes go into the draft; you publish in the cabinet.

**Put it into Figma.** Write the system into a Figma file as variables, or check whether a file has drifted from it.

**Work on tokens in Figma or code.** Audit them (structure, contrast, naming), build or fill a layer, clean them up, convert formats, write a developer handoff — by the methodology of the layers you own.

**Decide.** Methodology questions, choosing between options, whether to add or reuse a token, where to start.

**Set goals.** Why the system exists, what it should change, what's out of scope — written up as a Goals Record (Design System Goals).

**Get your files.** The Figma templates and downloads you bought (`list_files`, then `get_download_url`).

Then ask which is closest to what they're doing. One question, not an interview.

## Nothing fits

- **Near the foundations, not on them**: name the closest capability and what it will and won't cover.
- **Component design, product design or app code** with no system behind it: outside the scope; say so in a sentence.
- **A methodology question**: hand it to `dss-methodology` so the answer comes from the documents.
- **"We need a design system" with no stated problem**: start with goals, `dss-goals`.
- **Unclear**: one clarifying question.

Never invent a capability, and never promise Figma writes without a Figma server that has `use_figma` connected — the local Dev Mode server can't write.
