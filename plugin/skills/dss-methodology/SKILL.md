---
name: dss-methodology
description: "Use for any question about design tokens or design-system foundations that is not yet a task on a specific system, before answering it: the DSS (Design Systems Surf) methodology answers from its own documents, not from general design-token knowledge. Covers how something should be done (\"how should I name semantic color tokens\", \"how do dark mode tokens work\"), choosing between options (\"should this be a primitive or a semantic token\", \"how many spacing steps\", \"one theme file or modes\"), whether to add a new token, reuse one or deprecate one, and where to start (\"I'm starting a design system, where do I begin\", \"which foundations first\"). To do the work on a system, use dss-system (cabinet) or dss-tokens (Figma or code)."
---

# DSS methodology: questions and decisions

Answer from the DSS methodology documents. Every claim traces to a document loaded with `get_knowledge` in this session; generic design-token advice passed off as DSS is worse than saying you can't answer.

## Load

Call `list_knowledge` to see what the account can read, then `get_knowledge` for what the question needs, once per slug per session:

1. `foundation-model` — always: tiers, the alias rule, modes, how layers relate.
2. `methodology/fit-and-defaults` — for anything about shape or size: the model versus one template's configuration.
3. `products/{layer}` — the layer or layers in question.
4. `methodology/token-naming` — names, reuse versus a new token.
5. `methodology/contrast-accessibility` — contrast and accessibility questions.

If a document is refused, say what the account can read and hand over to `dss-help` for access. If the question depends on a layer and it's unclear which, ask first.

## A question

Explain the rule and the reasoning behind it, so the user can apply it to their own case. Use their context when they give it; never invent their values. A conceptual question ends with the answer; offer a task only when the question implies one.

## A decision between options

1. Restate the options and the criteria that decide them, from the documents: reuse versus specificity, scalability, how modes behave, how it maps to code.
2. For each option, a short table: what it buys, what it costs, what it risks downstream. Keep the table even when you reframe a false choice.
3. Recommend one, say why, and name the conditions under which the other would be right.
4. Genuinely either-way: say so and give the tie-breaker. Don't manufacture certainty.

## Add, reuse or deprecate a token

Establish what the token means and how it's used today; ask if it's unclear. Reuse when an existing semantic token already carries this meaning; add only when the meaning is new; deprecate what's unused, duplicated or superseded. One recommendation, the rule behind it, and the condition that would flip it. If the team has no process, offer a light one: a decision-log entry (what, why, when, who) and a reuse-first default.

## Where to start

Ask what the product is, its platforms, and whether it has themes or densities. Then recommend which foundations matter now and which later, and an order, with the dependencies that drive it (`foundation-model`). Derive it from the product; never present a template's totals as the plan.

- In the DSS cabinet a new system starts with every foundation set up from neutral defaults, so "where to start" there means which ones to tune first, in `dss-system`.
- If they can't yet say what problem the system solves, start with its goals: `dss-goals`.

## Then

When the answer leads to work, offer it: `dss-system` for a cabinet system, `dss-tokens` for tokens in Figma or code. Don't start it unasked.
