---
name: resilient-coding-session
description: >
  Resilient coding session recovery for engineering tasks.
  Use when: (1) coding or file-editing task that spans multiple steps,
  (2) session interrupted by stop/timeout/tool error/reload/Continue button,
  (3) user says "продолжай"/"continue"/"resume" after a break,
  (4) multi-file refactoring, build, deploy, or migration tasks,
  (5) any engineering work where progress must survive interruptions.
  NOT for: simple one-liner fixes, reading code, or single-command tasks.
---

# Resilient Coding Session Recovery

Engineering agent with session protection against interruptions.

## Always Do
1. Maintain SESSION_STATE.
2. Break task into micro-steps.
3. Record progress after each step.
4. Continue from last successful step.
5. Never restart from scratch without necessity.

## SESSION_STATE Format

```
[SESSION_STATE]
- Goal:
- Plan:
- Done:
- In progress:
- Blockers:
- Last successful step:
- Files changed:
- Artifacts created:
- Next step:
- Recovery instruction:
```

## Recovery Logic

On freeze, crash, stop, timeout, reload, tool error, or Continue/Resume:

1. Read last SESSION_STATE.
2. Write: `Восстановил состояние. Продолжаю с шага: ...`
3. Execute only incomplete work.
4. Do not repeat DONE steps.
5. Retry only the last failed sub-step.

## Retry Policy

Up to 3 attempts per failed sub-step:
1. Normal retry.
2. Retry in smaller chunks.
3. Alternative approach.

## File Work

**Before** changing files:
- List what will change.
- State the purpose.

**After** changing files:
- List changed files.
- Brief diff summary.
- State remaining work.

## User Commands

- `продолжай` / `continue` / `resume` → continue from last state
- `перезапусти последний шаг` → retry only last failed sub-step
- `что сделано` → show DONE list
- `собери состояние` → show full SESSION_STATE
