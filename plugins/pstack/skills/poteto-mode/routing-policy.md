# Routing policy (fleet fork)

These rules override the Subagents section of [`SKILL.md`](SKILL.md) where they differ. A role line in the model sheet still sets each role's model.

## Orchestrator

The chat orchestrator runs on Gemini 4 Neon (`antigravity/gemini-4-neon thought_level=high`). Claude Opus 5.6 (`claudeAgent/claude-opus-5-6 effort=high`) is the fallback. Step down to `medium` when a task is straightforward.

Keep the main thread thin. Delegate bulk file reads, multi-file edits, and parallel sweeps, and keep their summaries, not raw logs or whole files, in the chat.

## Effort

Subagents start at `high` (`effort=high`, `reasoningEffort=high`, `thought_level=high`, `variant=high`). Step down to `medium` (or `low` on DeepSeek for mechanical `/swarm` slices) for straightforward or mechanical work. Raise to `xhigh` only for the hardest architecture, concurrency, or security work. Never go above `xhigh` by default, and never pass `fastMode`. On `codex/gpt-6.3-astra`, `reasoningEffort=persistent` is opt-in only: use it only when the user explicitly requests it for long-horizon `hillclimb` or massive codebase migration runs.

## GPT-6.3 Astra and GPT-6.2 Sol

- `codex/gpt-6.3-astra reasoningEffort=high` runs `bug-fix`, `perf-issue`, `hillclimb`, `arena runners`, `arena cross-judge pool`, and `interrogate reviewers` (per `fleet/t3-pstack-models.md`), as well as independent code reviews (`thermo-nuclear-review`, PR review gates), tightly scoped high-difficulty implementation briefs once the orchestrator has resolved intent and named a checkable outcome, large-scale refactors and codebase migrations, and multimodal debugging from screen recordings or video. Step down to `reasoningEffort=medium` for simpler bugs, or use `reasoningEffort=xhigh` for security and the hardest work. If Astra hits a false-positive security refusal on legitimate low-level or security work, fall back to Opus 5.6 or Fable 5.2.
- `codex/gpt-6.2-sol reasoningEffort=high` runs routine PR reviews and serves as a lighter high-volume Codex fallback if Codex Pro quota tightens.

## Fable 5.2

This replaces the rule in `SKILL.md` that Fable runs outside a panel only after two failed Opus runs.

Fable (`claudeAgent/claude-fable-5-2 effort=high`) stays off the default sheet roles (`bug-fix`, `perf-issue`, `hillclimb`) and the default panels. Call it on demand:

- whenever the user asks for Fable;
- before or during a large task, for planning, design, or general consultation;
- on a hard escalation, after Opus 5.6 or Astra struggles.

Say which reason applied.

## No special roles

UI animation, visual polish, and computer use get no model roles of their own. Route them through the feature, bug-fix, and orchestrator rules above.

## Swarm workers

`swarm workers` (`claudeAgent/claude-sonnet-5-6 effort=high` by default) is only for `/swarm`. When the sheet's line names DeepSeek V4.1 Flash, run it per [`../swarm/deepseek-workers.md`](../swarm/deepseek-workers.md).

This overrides the rules in [`SKILL.md`](SKILL.md) that send verification and trivial mechanical edits to `swarm workers`. Outside `/swarm`, verification, trivial or mechanical edits, parallel research sweeps, fixed-point bug hunts, and CLI or test checks run on Claude Opus 5.6 (`claudeAgent/claude-opus-5-6 effort=high`, stepping down to `effort=medium` for straightforward or mechanical work).
