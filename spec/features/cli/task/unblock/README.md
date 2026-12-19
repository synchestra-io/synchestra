# Command: `synchestra task unblock`

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/task/unblock?op=explore) | [Edit](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/task/unblock?op=edit) | [Ask question](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/task/unblock?op=ask) | [Request change](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/task/unblock?op=request-change) |
**Parent:** [task](../README.md)
**Skill:** [task: unblock](https://github.com/synchestra-io/ai-plugin-synchestra/blob/main/skills/task/references/unblock.md)

## Synopsis

```
synchestra task unblock --project <project_id> --task <task_path> [--reason <text>]
```

## Description

Resumes a blocked task by transitioning it from `blocked` to `in_progress`. Called when the blocking condition has been resolved and work can continue.

Implicitly uses `--current blocked` as a guard — fails if the task is not currently blocked.

## Parameters

| Parameter | Required | Description |
|---|---|---|
| [`--project`](../../_args/project.md) | Yes | Project identifier |
| [`--task`](../_args/task.md) | Yes | Task path using `/` as separator |
| [`--reason`](../_args/reason.md) | No | What resolved the blocker |

## Exit codes

| Exit code | Meaning |
|---|---|
| `0` | Task unblocked successfully |
| `1` | Status mismatch — task is not in `blocked` state |
| `2` | Invalid arguments |
| `3` | Task not found |
| `4` | Invalid state transition |

## Behaviour

1. Pull latest state from the state repository
2. Verify the task exists and is in `blocked` status
3. Update status to `in_progress`, record reason and timestamp
4. Commit and push
5. On push conflict: pull, re-check, retry or fail

## Open Questions

None at this time.

---
*This document follows the https://specscore.org/feature-specification*
