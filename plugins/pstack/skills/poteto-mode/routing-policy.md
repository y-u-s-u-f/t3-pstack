# Routing policy (fleet fork)

These rules override the Subagents section of [`SKILL.md`](SKILL.md) where they differ. A role line in the model sheet still sets each role's model.

## Orchestrator

The chat orchestrator runs on Gemini 4 Neon (`antigravity/gemini-4-neon thought_level=high`). Claude Opus 5.5 (`claudeAgent/claude-opus-5-5 effort=high`) is the fallback. Step down to `medium` when a task is straightforward.

Keep the main thread thin. Delegate bulk file reads, multi-file edits, and parallel sweeps, and keep their summaries, not raw logs or whole files, in the chat.

## Effort

Subagents start at `high` (`effort=high`, `reasoningEffort=high`, `thought_level=high`, `variant=high`). Step down to `medium` (or `low` on DeepSeek for mechanical `/swarm` slices) for straightforward or mechanical work. Raise to `xhigh` only for the hardest architecture, concurrency, or security work. Never go above `xhigh`, and never pass `fastMode`.

## GPT-6.3 Astra and GPT-6.2 Sol

- `codex/gpt-6.3-astra reasoningEffort=high` runs independent code reviews (`thermo-nuclear-review`, PR review gates). It also runs a tightly scoped, high-difficulty implementation brief once the orchestrator has resolved the intent and named a checkable outcome. Use `reasoningEffort=xhigh` for security and the hardest work.
- `codex/gpt-6.2-sol reasoningEffort=high` runs routine PR reviews, and in `fleet/t3-pstack-models.md` runs `bug-fix`, `perf-issue`, and `hillclimb`.

## Fable 5.2

This replaces the rule in `SKILL.md` that Fable runs outside a panel only after two failed Opus runs.

Fable (`claudeAgent/claude-fable-5-2 effort=high`) stays off the default sheet roles (`bug-fix`, `perf-issue`, `hillclimb`) and the default panels. Call it on demand:

- whenever the user asks for Fable;
- before or during a large task, for planning, design, or general consultation;
- on a hard escalation, after Opus 5.5 or Astra struggles.

Say which reason applied.

## No special roles

UI animation, visual polish, and computer use get no model roles of their own. Route them through the feature, bug-fix, and orchestrator rules above.

## DeepSeek swarms

`swarm workers` (`opencode/opencode-go/deepseek-v4.1-flash`), run per [`../swarm/deepseek-workers.md`](../swarm/deepseek-workers.md), is only for `/swarm`.

This overrides the rules in [`SKILL.md`](SKILL.md) that send verification and trivial mechanical edits to `swarm workers`. Outside `/swarm`, verification, trivial or mechanical edits, parallel research sweeps, fixed-point bug hunts, and CLI or test checks run on Claude Opus 5.5 (`claudeAgent/claude-opus-5-5 effort=high`, stepping down to `effort=medium` for straightforward or mechanical work).
