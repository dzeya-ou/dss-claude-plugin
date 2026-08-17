---
name: decision-support
description: Use when the user has a specific foundation architecture decision to make and wants it pressure-tested — "should this be a primitive or a semantic token", "how many steps should my type scale have", "which mode strategy should I use", "should my scale be linear or modular". Frames the options against methodology criteria, evaluates each with trade-offs, and recommends one with the reasoning and the conditions under which the other would be better. For add-vs-reuse-vs-deprecate questions about how the system should grow over time, use governance-advisor instead.
---

# Decision Support

Help the user make a confident, defensible foundation architecture decision — frame the options against the methodology, weigh the trade-offs, and recommend one, with the conditions under which the other choice would be better.

- **Use case:** UC-9
- **Journey:** J3 — Advisory
- **Figma access:** none (optional read for context)

> The global rules in the `dss-foundations` skill apply (never invent values, Mode A/B, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user is weighing a concrete architecture choice — not asking how the methodology works (that is `methodology-qa`, UC-8). This skill advises; it does not write to Figma. Once the user has decided, hand off to a working use case to execute.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `products/{layer}` — the relevant layer's token architecture, naming, modes, usage rules, and failure modes.
2. `methodology/token-naming` — reuse-vs-specificity and primitive/semantic naming criteria.
3. `foundation-model` — the token model, alias rule, and how the decision affects modes and downstream layers.

## Preconditions

- The user can state the decision and the options they are weighing.
- The advice is sharper with the user's current values/context; if none are given, proceed on the stated options and note the assumptions.
- No Figma required. Optional `figma.read` only to ground the advice in the user's actual tokens.

## Inputs

- The decision and its candidate options.
- The surrounding context: which layer, what will consume the token, whether it varies by mode, any constraint the user is under.

## Clarifying questions (ask before advising; never invent the user's context)

- What are the options you are weighing?
- Which layer is this, and what will consume the token — a component, another token, code?
- Will it vary by mode (dark, density, breakpoint) or stay fixed?
- Is there a constraint forcing the decision (existing convention, deadline, team size)?

## Procedure

1. **Frame the decision.** Restate the options and name the methodology criteria that decide it — reuse vs specificity, scalability, mode behavior, code mapping — drawn from the loaded knowledge.
2. **Evaluate each option.** For every option, give the trade-off against those criteria in a short table: what it buys, what it costs, what it risks downstream. Always present this trade-off table — even when the question is a false binary and you reframe it, the reframe does not replace the trade-off: still lay out buys/costs/risks for each option (including any reframed option).
3. **Recommend one.** State the recommendation, the reasoning, and the specific conditions under which the other option would be the better call.
4. **Handle the tie.** When the options are genuinely either-way, say so plainly, give the tie-breaker heuristic, and do not manufacture false certainty.
5. **Route to execution.** Offer the working use case that acts on the decision — `build-foundation-layer` (UC-2) or `migrate-tokens` (UC-4) — or `methodology-qa` (UC-8) for deeper background.

## Tools required

Backing MCP tools — knowledge comes from the `dss-library` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — optional; only to ground the recommendation in the user's actual tokens.
- The evaluation is the model's own reasoning over the loaded knowledge — no tool.

## Output

- A framed decision with the deciding criteria named.
- A trade-off comparison of each option.
- One recommendation, its reasoning, and the conditions that would flip it — or an explicit tie with a tie-breaker.
- An offer to route to execution or deeper Q&A.

## Success criteria

- The user can defend the decision afterward; the recommendation is grounded in methodology, not arbitrary.
- Every option's trade-off references a concrete criterion, not a general preference.
- A genuine tie is called a tie, with a usable tie-breaker.

## Edge cases

- **Genuinely either-way** → say so, give the tie-breaker heuristic, do not force a verdict.
- **Insufficient context** → ask before advising; do not judge on assumed values.
- **Question is really "how does this work"** → hand to `methodology-qa` (UC-8) instead of forcing a decision frame.
- **Decision spans layers** → include the cross-layer impact and note `consistency-check` (UC-7) as a follow-up.

## Hands off to

`methodology-qa` (UC-8) for background · `build-foundation-layer` (UC-2) / `migrate-tokens` (UC-4) to execute the decision.
