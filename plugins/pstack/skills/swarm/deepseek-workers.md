# DeepSeek workers (fleet fork)

DeepSeek is not a default. This file applies only when the model sheet or the user names it.

How any orchestrator, Neon or Opus, runs `/swarm` when `swarm workers` is DeepSeek V4.1 Flash. Use DeepSeek V4.1 Flash only for `/swarm`; outside `/swarm`, verification, trivial or mechanical edits, research sweeps, and bug hunts run on Opus 5.6 per [`../poteto-mode/routing-policy.md`](../poteto-mode/routing-policy.md). Inside `/swarm`, the orchestrator plans, decides, and reviews, and the workers do the reads, edits, searches, and test runs.

## Target

```json
{
  "providerInstanceId": "opencode",
  "model": "opencode-go/deepseek-v4.1-flash",
  "options": { "variant": "high" }
}
```

- `variant=high` is the default for `/swarm` workers (research sweeps, bug hunts, multi-file tracing, verification inside a swarm).
- `variant=low` for mechanical `/swarm` slices and simple checks.
- Never `max` by default. It over-engineers and falls into chain-of-thought repetition loops that stall or end with an empty final reply.

## Waves

- Spawn 8 to 16 workers per wave. T3 caps a batch at `maxBatchThreads: 20`, and runs of 24 or more large-context agents fail far more often.
- Open every brief in a wave with the same prefix, so the provider reuses its KV cache.
- For a repo or paper sweep or a bug hunt, loop hunt, then fix and verify, then hunt again, until a wave proves zero new defects.
- OpenCode Go meters DeepSeek against a $100 monthly allowance ($20 per rolling 5 hours, $50 per week). Mon to Fri, 01:00 to 04:00 UTC and 06:00 to 10:00 UTC meter at 2x, so keep large non-urgent sweeps out of those windows.

## Brief

The worker sees only its brief. One brief, one checkable outcome. Start every `delegate_task` kickoff with poteto-mode's mandatory first-line `worker.md` pointer, then the brief below:

```text
Read <path>/worker.md before anything else. If that file is missing here, read skills/poteto-mode/worker.md in this host's t3-pstack plugin under ${CLAUDE_CONFIG_DIR:-~/.claude}/plugins/, ${CODEX_HOME:-~/.codex}/plugins/, ${T3CODE_HOME:-~/.t3}/userdata/providers/antigravity/*/config/plugins/, or ${KIRO_HOME:-~/.kiro}/t3-pstack/.

Goal: <one concrete outcome>

Decisions already made, don't revisit: <choices and why>

Read these before changing anything: <exact paths and lines>
Base every claim on files you read or commands you ran.

You may change only: <exact files>        (when writing)
Leave alone: <files or areas at risk>     (when writing)

Make the smallest change that meets the goal. Add no abstractions, options, dependencies, refactors, or cleanups. Don't start subagents. If the goal needs a change outside this scope, stop and say so.
- In a shared checkout: do not commit.
- In an isolated worktree (`isolation: "worktree"`): commit your changes on the worktree branch and end with `pwd`, `git branch --show-current`, and `git rev-parse HEAD`.

Done when: <the check that must pass>. Stop once it passes.

End with proof, not a summary:
- the literal output of `git status --short` and `git diff --stat`
- each command you ran, with its literal output and exit code
- what you could not check
```

## Failure modes

| Tendency | Countermeasure |
|---|---|
| Assumes instead of reading files | Name the files to read and require evidence for each claim |
| Overengineers and adds extras | List the files it may change and forbid extras |
| Weak on open-ended choices | Make the decision yourself and put it in the brief |
| Repetition loops, empty final replies | One outcome, an explicit stop condition, no `max` |

## Recovery

- An empty or missing final message is a failure, even when the run completed.
- If a worker is still running at 30 minutes with no progress, read its activity once, stop it with `task_cancel`, and respawn a fresh worker with a narrower scope and the real failure output.
- Never resend a brief unchanged.
- After two failed attempts at the same task, escalate per [`../poteto-mode/routing-policy.md`](../poteto-mode/routing-policy.md).
