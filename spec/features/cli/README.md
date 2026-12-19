# Feature: CLI

> [SpecsCore.**Studio**](https://specscore.studio): | [Explore](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli?op=explore) | [Edit](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli?op=edit) | [Ask question](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli?op=ask) | [Request change](https://specscore.studio/app/github.com/synchestra-io/synchestra/spec/features/cli?op=request-change) |
**Status:** In Progress
**Source Ideas:** —

## Summary

The Synchestra CLI (`synchestra`) is the primary interface for agents and humans to interact with Synchestra-managed projects. It validates inputs, enforces state transitions, and handles the git commit-and-push mechanics so callers don't have to.

## Contents

| Child | Description |
|---|---|
| [auth](auth/README.md) | TODO: Add description. |
| [code](code/README.md) | TODO: Add description. |
| [config](config/README.md) | TODO: Add description. |
| [feature](feature/README.md) | TODO: Add description. |
| [init](init/README.md) | TODO: Add description. |
| [install](install/README.md) | List and install fleet CLIs relevant to synchestra (`ingitdb`, `specscore`, `datatug`, `ovdb`, `chatwright`); also covers `upgrade`, the fleet-wide counterpart to `self-update`. |
| [mcp](mcp/README.md) | TODO: Add description. |
| [project](project/README.md) | TODO: Add description. |
| [runner](runner/README.md) | TODO: Add description. |
| [self-update](self-update/README.md) | TODO: Add description. |
| [serve](serve/README.md) | TODO: Add description. |
| [server](server/README.md) | TODO: Add description. |
| [session](session/README.md) | TODO: Add description. |
| [spec](spec/README.md) | TODO: Add description. |
| [state](state/README.md) | TODO: Add description. |
| [task](task/README.md) | TODO: Add description. |
| [test](test/README.md) | TODO: Add description. |
| [upgrade](install/README.md#upgrading) | Upgrade installed fleet CLIs, including synchestra itself (`synchestra self-update` is `synchestra upgrade synchestra`); specified in the [install](install/README.md) Feature's own "Upgrading" section, not a separate child directory. |

## Design Principles

### Command hierarchy

Commands follow a `synchestra <resource> <action>` pattern using **singular nouns** and **verb subcommands**:

```
synchestra config show
synchestra config set
synchestra config clear
synchestra project info
synchestra project set
synchestra project code add
synchestra task claim
synchestra task status
synchestra task release
synchestra task list
synchestra skill list
synchestra skill show
synchestra code deps
synchestra server project list
synchestra server project add
```

Bootstrap and self-update are the documented exceptions to this pattern: the top-level [`synchestra init`](init/README.md) is a bare verb (matching `git init`, `npm init`, `cargo init`), and the top-level [`synchestra self-update`](self-update/README.md) (alias `update`) is a bare verb-phrase (matching `gh` and other CLIs that ship their own updater as a top-level command rather than a `<resource> <verb>` pair).

**Singular nouns** — resource names are always singular (`task`, `skill`, `project`), never plural. This matches the convention used by `gh` (`gh repo list`, `gh issue new`), `kubectl` (`kubectl pod list`), and most modern CLIs. The resource name identifies the *type*, not a collection.

**Verb subcommands** — every action is an explicit subcommand. A bare resource name (e.g., `synchestra task`) shows help, never performs an implicit action like listing. Common verbs: `list`, `new`, `show`, `delete`, `update`.

**Prefer `new` over `create`** — use `new` as the subcommand for creating resources (e.g., `task new`, `skill new`, `feature new`). The word `create` is intentionally avoided to stay consistent across all Synchestra commands and to align with tools like `gh` (`gh issue new`, `gh pr new`).

**Nesting** — sub-resources nest under their parent: `synchestra server project add`. Limit nesting to three levels (`<group> <resource> <action>`) to keep commands ergonomic.

### Exit code contract

All commands share a consistent exit code contract:

| Exit code | Meaning |
|---|---|
| `0` | Success |
| `1` | Conflict (e.g., another agent claimed first, status changed since last read) |
| `2` | Invalid arguments |
| `3` | Resource not found |
| `4` | Invalid state transition |
| `5–9` | Reserved for future standard codes |
| `10` | Unexpected / catch-all runtime error |
| `11–19` | Reserved for future standard codes |

#### Command-group reserved ranges

Each command group reserves a range for non-generic exit codes that are specific to that domain. These ranges are currently unused but available for future specialization:

| Range | Command group |
|---|---|
| `20–29` | `project` |
| `30–39` | `feature` |
| `40–49` | `task` |
| `50–59` | `spec` |
| `60–69` | `state` |
| `70–79` | `code` |
| `80–89` | `runner` |
| `90–99` | `session` |
| `100–109` | `auth` |

Standard exit codes (`0–10`) should be preferred whenever possible. Use a group-specific code only when the error semantics cannot be expressed by a standard code.

On non-zero exit, a human-readable explanation is written to stderr.

### Git mechanics

Commands that mutate state (claim, status change, release) commit on the agent's branch and merge to local main. Whether the merge is pushed to the remote depends on the project's [sync policy](../state-store/backends/git/README.md#sync-policy) — by default (`on_commit`), every mutation pushes immediately. If the push fails due to a remote conflict, the command pulls, checks whether the intended operation is still valid, and either retries or fails with an appropriate exit code.

Commands that only read state (list, status query) pull first to ensure freshness when the sync policy calls for it.

All task subcommands — including contended operations like `task claim` — respect the project's sync policy. Under deferred-push policies (`manual`, `on_session_end`, `on_interval`), claim atomicity is scoped to the local host. To force immediate remote sync for any command, use the [`--sync`](_args/sync.md) flag (e.g., `--sync remote`).

Manual sync is also available via [`synchestra state pull/push/sync`](state/README.md).

## Task Statuses

### Status values

| Status | Description |
|---|---|
| `planning` | Task is being defined, requirements are being gathered |
| `queued` | Task is fully defined and ready for an agent to claim |
| `claimed` | An agent has claimed the task but not yet started work |
| `in_progress` | Agent is actively working on the task |
| `completed` | Task finished successfully |
| `failed` | Task failed (reason recorded) |
| `blocked` | Task is blocked on a dependency or decision |
| `aborted` | Task was aborted (terminal) |

### Status transitions

```
planning → queued → claimed → in_progress → completed
                                           → failed
                                           → blocked → in_progress (when unblocked)
                                           → aborted
                             → aborted (claimed but aborted before starting)
                   → blocked (queued but blocked on a dependency)
```

### The `abort_requested` flag

`abort_requested` is a flag, not a status. It can be set on a task that is `claimed` or `in_progress` — the task retains its current status while the flag signals that the agent should stop work and transition to `aborted`.

Why a flag and not a status:
- The agent needs to know the task's actual state (`in_progress`) to clean up properly
- A status change would lose the previous state
- The agent is the one that transitions to `aborted` after seeing the flag — it's a request, not a command

The `synchestra task status` command includes the `abort_requested` flag in its output when set.

## The `_args` Directory Convention

CLI arguments are documented in `_args/` directories at the level where the argument applies:

- **Global arguments** — `spec/features/cli/_args/` — available to all commands (e.g., `--project`)
- **Command-group arguments** — `spec/features/cli/task/_args/` — shared across subcommands (e.g., `--task`, `--reason`, `--format`)
- **Command-specific arguments** — `spec/features/cli/task/new/_args/` — unique to one command (e.g., `--title`, `--enqueue`)

### File format

Each argument has its own `.md` file named after the flag (without `--`). For example, `--project` is documented in `project.md`. Every `_args/` directory also has a `README.md` with an argument index table and a brief summary per argument.

Each argument document contains:

1. **Heading** — `# --<flag-name>`
2. **Summary line** — one-sentence description
3. **Details table** — Type, Required, Default
4. **Supported by** — which commands use this argument
5. **Description** — full explanation
6. **Examples** — usage examples
7. **Outstanding Questions** — required section (use "None at this time." if empty)

### Placement rules

Place an argument at the **highest level where it is consistently meaningful**:

- If used by all CLI commands → `spec/features/cli/_args/`
- If used by multiple subcommands in a group → `spec/features/cli/task/_args/`
- If unique to one command → `spec/features/cli/task/<command>/_args/`

Arguments used by several (but not all) subcommands still go at the group level with a "Supported by" table listing the applicable commands.

### Linking

All CLI command READMEs and skill READMEs link to the canonical `_args` document when mentioning an argument. This ensures a single source of truth per argument.

## Top-Level Commands (Bootstrap, Self-Update, Install and Upgrade Exceptions)

The CLI carries four deliberate exceptions to the noun-verb rule. The bootstrap entry-point lives at the top level, matching the muscle-memory established by `git init`, `npm init`, and `cargo init`. The updater is likewise a top-level bare verb-phrase, not a `<resource> <verb>` pair — there is no "resource" self-update acts on other than the CLI itself, matching how `gh` and most self-updating CLIs surface this command. `install` and `upgrade` are the same shape for the same reason: both are fleet-scoped (they name OTHER CLIs, or the whole fleet including synchestra), not `<resource> <verb>` pairs naming a resource this CLI itself owns.

| Entry | Description |
|---|---|
| [init](init/README.md) | Bootstrap a Synchestra-managed project — creates `synchestra.yaml` at the repo root and sets up state per the chosen mode (embedded by default). Top-level placement is intentional. |
| [self-update](self-update/README.md) | Update the installed `synchestra` binary in place (alias `update`). Binds the shared `github.com/strongo/cli-helpers/selfupdate` module, configured from synchestra's own compiled-in `cliinstall` catalog entry; this repo's Feature covers only synchestra's own release identity, command surface, and exit-code mapping. |
| [install](install/README.md) | List and install fleet CLIs relevant to synchestra. Binds the shared `github.com/strongo/cli-helpers/cliinstall` module; fleet-scoped, not a resource this CLI owns. |
| [upgrade](install/README.md#upgrading) | Upgrade installed fleet CLIs, including synchestra itself — the fleet-wide counterpart to `self-update`, specified in [install](install/README.md)'s own "Upgrading" section. |

## Command Groups

For an overview of which commands run in which environments (host, agent container, CI), see [Command Environments](command-environments.md).

| Entry | Description |
|---|---|
| [_args](_args/README.md) | Global CLI arguments |
| [config](config/README.md) | Global user configuration management |
| [project](project/README.md) | Project creation and management |
| [task](task/README.md) | Task management — claiming, status, progress |
| [state](state/README.md) | State repository synchronization — pull, push, sync |
| [feature](feature/README.md) | Feature queries — listing, hierarchy, dependencies, references |
| [code](code/README.md) | Code queries — source file dependencies on Synchestra resources |
| [serve](serve/README.md) | Foreground dev server — HTTP, HTTPS, MCP |
| [server](server/README.md) | Background daemon management |
| [mcp](mcp/README.md) | stdio MCP server for AI agents |
| [test](test/README.md) | Run and list markdown-native test scenarios |
| [auth](auth/README.md) | User-to-Hub authentication for CLI |
| [runner](runner/README.md) | Remote runner management and work dispatch |
| [session](session/README.md) | Inspect and control runtime sessions created by dispatch |

### `_args`

Global arguments available to all `synchestra` commands. Contains `--project`, `--path`, and `--format`.

### `config`

Manages the global user configuration at `~/.synchestra.yaml` — show effective config with defaults, set values, and clear values back to defaults. See [config/README.md](config/README.md).

### `project`

Project creation and management — creating projects, viewing configuration, updating settings, and managing code repositories. See [project/README.md](project/README.md).

### `task`

See each command group for its subcommands and linked skills.

### `state`

Manual state repository synchronization — pull from origin, push to origin, or full bidirectional sync. These commands are policy-unaware escape hatches that execute immediately regardless of the project's sync policy. Operates on the state repo as a whole (tasks, chats, project config). See [state/README.md](state/README.md).

### `feature`

Read-only commands for querying features — flat listing, hierarchical tree, dependency lookup (`deps`), and reverse-reference lookup (`refs`). Features are identified by their directory path under the features directory using `/` as separator. See [feature/README.md](feature/README.md).

### `code`

Read-only commands for querying source code relationships to Synchestra resources. Where `feature` operates on the spec → spec graph, `code` operates on the code → spec graph — scanning source files for [source references](https://github.com/specscore/specscore/blob/main/spec/features/source-references/README.md) (`synchestra:` annotations and expanded URLs). See [code/README.md](code/README.md).

### `spec`

Commands for validating and searching Synchestra specification repositories. Includes structural convention checking (`lint`) and keyword search with spec-aware scoping (`search`). See [spec/README.md](spec/README.md).

### `serve`

Starts a foreground Synchestra server exposing API over HTTP, HTTPS, and/or MCP. Designed for interactive development — logs stream to stdout, Ctrl+C to stop. See [serve/README.md](serve/README.md).

### `server`

Background daemon management — start, stop, restart, status, and project configuration. All settings come from `synchestra-server.yaml`. See [server/README.md](server/README.md).

### `mcp`

Starts a stdio-based MCP server for AI agent tools (Claude Code, Cursor, etc.). Designed to be launched as a subprocess. See [mcp/README.md](mcp/README.md).

### `test`

Runs and lists markdown-native test scenarios powered by [Rehearse](https://github.com/synchestra-io/rehearse). Delegates to the test runner for scenario parsing, AC resolution, and execution. See [test/README.md](test/README.md).

### `auth`

User-to-Hub authentication. Owns `login`, `logout`, and `whoami`. Distinct from [host-auth](../host-auth/README.md), which governs machine-to-Hub credentials. See [auth/README.md](auth/README.md).

### `runner`

Commands for managing remote runners and dispatching plans or tasks to them. The CLI surface over the product-level [Runner](../runner/README.md) feature. See [runner/README.md](runner/README.md).

### `session`

Commands for inspecting and controlling the runtime sessions created by `runner dispatch`. Sessions are orthogonal to tasks — they report runtime state (alive/idle/crashed), not SpecScore lifecycle state. See [session/README.md](session/README.md).

## Open Questions

- Should the CLI support `--dry-run` for mutation commands?

---
*This document follows the https://specscore.org/feature-specification*
