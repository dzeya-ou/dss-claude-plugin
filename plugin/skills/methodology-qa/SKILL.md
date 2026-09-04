---
name: methodology-qa
description: Use when the user asks how to do something in design-system foundations — "how do I split my palette into primitive and semantic", "what's the right way to structure text roles", "what usage rules should I define for spacing", or any open-ended "how should I…" foundation question. Answers from DSS methodology, explains the reasoning so the user can apply it, and offers to route to a working use case when the question is really a task.
---

# Methodology Q&A

Answer the user's "how do I / what's the right way to" questions about foundation methodology — grounded in DSS knowledge, with the reasoning made explicit so the user can apply it, not just receive it.

- **Use case:** UC-8
- **Journey:** J3 — Advisory
- **Figma access:** none (optional read only if the user asks for an answer grounded in their own values)

> The global rules in the `dss-foundations` skill apply (never invent values, scope boundary, teach-while-doing). This skill does not restate them.

## When this runs

The orchestrator routes here when the user asks a conceptual "how / what's the right way" question about foundation methodology and wants understanding, not a mutation. If the question is really a task in disguise, answer it, then hand off — do not silently start building or auditing.

## Knowledge to load

**Load these before doing anything else.** Call `get_knowledge` with each slug below. If it is unavailable, tell the user the DSS methodology could not be loaded and stop — never answer from memory, and never substitute generic design-token advice for DSS methodology. Skip any slug already loaded this session.

1. `foundation-model` — always (token model, alias rule, modes, glossary).
2. `products/{layer}` — the layer(s) the question is about (architecture, naming, modes, usage rules).
3. Any relevant `methodology/*` doc (e.g. `methodology/token-naming`, `methodology/contrast-accessibility`) when the question touches that topic — call `list_knowledge` to see what is available.

## Preconditions

- None beyond an active session.
- No Figma connection required. Optional read only if the user explicitly wants the answer grounded in their current values.

## Inputs

- The user's question.
- Optionally, their own values / context for a more specific answer.

## Clarifying questions (ask only when the question is ambiguous)

- Which layer, or which part of the system, is your question about?
- Do you want a general answer, or one grounded in your current values?

## Procedure

1. **Classify.** Map the question to the relevant layer(s) and knowledge file(s). If the layer is ambiguous and the answer depends on it, ask before answering.
2. **Answer from knowledge.** Explain the methodology *and the reasoning behind it* — why the model works this way — so the user can apply it to their own case. Use the user's context if they provided it; never invent their values.
3. **Ground, don't guess.** Every claim traces to a loaded knowledge doc. If the question is outside foundation scope, say so briefly rather than improvising.
4. **Offer the next step only when there's a task in it.** A purely conceptual "how do I / what's the right way" question ends with the grounded answer — no build/audit routing tacked on. Reserve routing offers (build UC-2, audit UC-3, or a specific decision UC-9) for questions that actually imply a task the user wants done. Never act without the user's go-ahead.

## Tools required

Backing MCP tools — knowledge comes from the `design-systems-surf` server (`list_knowledge`, `get_knowledge`). Figma work goes through whichever Figma MCP server the user has connected, remote or local Dev Mode: `figma.read` → `get_variable_defs` / `get_design_context`; `figma.write` → `use_figma`. If no Figma server responds, fall back to Mode B.

- `figma.read` — optional, only when the user asks for an answer grounded in their own file.
- Answering is the model's own reasoning over the loaded knowledge — no tool needed for the default case.

## Output

- A grounded, reasoned answer that teaches the methodology and its rationale.
- An optional handoff to a working use case when the question is really a task.

## Success criteria

- The answer reflects DSS methodology, not generic advice, and explains the *why*.
- The user could restate the reasoning and apply it themselves.
- No values were invented; scope boundary was respected.

## Edge cases

- **Out-of-domain question** → answer briefly if adjacent; otherwise state it's outside foundation scope.
- **Question that's really a task** → answer it, then route (e.g. UC-2 build, UC-3 audit).
- **Ambiguous layer** → ask which layer before answering when the answer depends on it.
- **Wants a context-grounded answer but no Figma** → take pasted values, or give the general answer and note the limitation.

## Hands off to

`build-foundation-layer` (UC-2) · `audit-foundation` (UC-3) · `decision-support` (UC-9).
