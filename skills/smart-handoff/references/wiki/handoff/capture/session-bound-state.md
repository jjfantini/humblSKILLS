---
title: "Restate Session-Bound State: Scheduled Jobs and Scratch Paths Do Not Cross"
context: handoff
category: capture
concept: session-bound-state
description: "Jobs, processes and scratch files owned by this session are gone or unreachable for the next one; a handoff that only points at them hands over nothing"
tags: capture, cron, scheduled, background, scratchpad, artifacts
sources: []
last_ingested: 2026-11-28
---

## The Problem

Some state looks durable but belongs to the session that made it. A receiving
agent that is only pointed at it finds nothing, and "the watcher is running"
becomes false the moment the old session closes.

1. **Scheduled jobs and running processes.** Scheduled or cron prompts, monitor
   watchers and background shell tasks (dev servers, file watchers) stop or
   become unreachable when the session ends. In Claude Code, CronCreate jobs are
   always session-only (in memory; the `durable` flag has no effect) and
   recurring ones expire after 30 days.
2. **Session scratch paths.** A per-session scratchpad or temp directory embeds
   the old session id, cleanup or a reboot can clear it, the next session's
   sandbox may only grant write access to its own scratchpad, and another
   harness or machine never sees it.

**Incorrect (points at state the next session cannot reach):**

```markdown
## Environment & Commands
- A cron job checks the deploy every 10 minutes (see CronList)

## Artifacts
- Fixtures are in the session scratchpad: <scratchpad>/fixtures.json
```

**Correct (restate the job, copy the artifact to a durable absolute path):**

```markdown
## Environment & Commands
- **Session-only job, recreate it.** Every 10 min, run: `gh run list --branch feat/x --limit 1`
  and report any failure. Stop when <stop condition, e.g. the run is green or
  the PR is merged>. Check it is live with CronList (or `ps` for a process).

## Artifacts
- Fixtures copied to `/Users/dev/projects/proj-artifacts/fixtures.json`
  [verified: file exists]. Regenerate: `bash scripts/make-fixtures.sh`
```

## Do This

- For each job or process, write: the full prompt or command, the interval or
  trigger, a stop condition placeholder, and how to check it runs.
- Copy scratch artifacts to a durable absolute path before writing the handoff,
  and reference that path. Absolute paths follow
  [../lifecycle/temp-vs-persist.md](../lifecycle/temp-vs-persist.md).
- Never copy secrets (keys, `.pem`, tokens) with the artifacts. Give the
  regenerate command instead; see [../security/secret-handling.md](../security/secret-handling.md).
- Codex and Cursor: if the session started schedulers or background processes,
  list them the same way. If unsure what the harness keeps, write "assume
  nothing is running".

## Sources

- (none) - authored from observed handoffs where session jobs and scratch files did not carry over.
