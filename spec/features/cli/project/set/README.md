# Command: `synchestra project set`

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/project/set?op=explore) | [Edit](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/project/set?op=edit) | [Ask question](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/project/set?op=ask) | [Request change](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli/project/set?op=request-change) |
**Parent:** [project](../README.md)

## Synopsis

```
synchestra project set [--project <id>] [--spec-repo <ref>] [--state-repo <ref>] [--key=value...]
```

## Description

Updates project configuration. At least one valid argument is required; the command exits with code `2` if called with no arguments.

For `--state-repo`: if the new state repo has no `synchestra-state-repo.yaml`, one is created pointing to the current spec repo. If it has a `synchestra-state-repo.yaml` pointing to a different spec repo, the command fails with exit code `1`.

For `--spec-repo`: updates the `spec_repos` reference in `synchestra-state-repo.yaml` and all `synchestra-code-repo.yaml` files to point to the new spec repo.

Additional key-value settings (e.g., `--allow-proposals=true`) are written to `synchestra-spec-repo.yaml` as configuration fields.

## Parameters

| Parameter | Required | Description |
|---|---|---|
| [`--project`](../../_args/project.md) | No (autodetected) | Project identifier |
| [`--spec-repo`](../_args/spec-repo.md) | No | New spec repository reference |
| [`--state-repo`](../_args/state-repo.md) | No | New state repository reference |
| `--key=value` | No | Additional config settings |

## Exit codes

| Exit code | Meaning |
|---|---|
| `0` | Project updated successfully |
| `1` | Conflict — state repo's `synchestra-state-repo.yaml` points to a different spec repo |
| `2` | Invalid arguments (no arguments provided, or invalid format) |
| `3` | Project or repo not found |
| `10+` | Unexpected error |

## Behaviour

1. Resolve project via `--project` or autodetection from CWD
2. Pull latest state from the spec repo
3. Validate at least one setting is being changed; exit `2` if not
4. If `--state-repo` provided:
   a. Resolve the new state repo reference; clone if not on disk
   b. If `synchestra-state-repo.yaml` exists and `spec_repos` points elsewhere, exit `1`
   c. If `synchestra-state-repo.yaml` does not exist, create it with `spec_repos` pointing to the current spec repo
   d. Update `state_repo` in `synchestra-spec-repo.yaml`
5. If `--spec-repo` provided:
   a. Resolve the new spec repo reference; clone if not on disk
   b. Move `synchestra-spec-repo.yaml` to the new spec repo (or update in place)
   c. Update `spec_repos` in `synchestra-state-repo.yaml` and all `synchestra-code-repo.yaml` files
6. Apply any additional `--key=value` settings to `synchestra-spec-repo.yaml`
7. Commit and push changes to all affected repos
8. On push conflict: pull, re-check, retry or fail

## Open Questions

- Should `set` support unsetting / removing config keys?
- Should changing `--spec-repo` remove `synchestra-spec-repo.yaml` from the old spec repo?

---
*This document follows the https://specscore.org/feature-specification*
