# DSH tool mapping

Tool mapping and platform notes for running the Superpowers skills in DSH (DeepSeek Harness).

## Loading skills in DSH

Skills are loaded via the `skill` tool: the model calls it with the exact skill name
(e.g. `superpower-brainstorming`). Users can load a skill with the `/name` gesture,
e.g. `/superpower-brainstorming`.

## Tool Map

| Claude Code | DSH |
| --- | --- |
| Bash | `bash` (supports `workdir`, `timeoutMs`, `run_in_background`) |
| Read | `read` |
| Write | `write` |
| Edit | `edit` (str_replace; old_string unique, or replace_all) |
| Multi-file patch | `apply_patch` (unified-diff style; available in `dsh-base` and the Web standard preset from DSH 0.2.2) |
| Glob | `glob` |
| Grep | `grep` |
| TodoWrite | `todo_write` (send the ENTIRE list every call) |
| Task (spawn subagent) | `subagent` (background by default; `run_in_background:false` waits); optional `name`, `agent_preset`, model route |
| Task (context-inheriting subagent) | `subagent_fork` |
| External subagent providers | `subagent_claude_code` / `subagent_codex` when those bundles are installed in the profile |
| Task control (list / message / interrupt / wait) | `list_agents` / `send_message` / `interrupt_agent` / `wait_agent` |
| Independent session control | `session_send_message` (only when the user explicitly asks to message another session) |
| Worktree | `enter_worktree` / `exit_worktree` (experimental worktree bundle; else `git worktree`) |
| ExitPlanMode | `exit_plan_mode` |
| AskUserQuestion | `ask_user_question` |
| WebFetch | `web_fetch` |
| WebSearch | `web_search` |
| Present a file/deliverable to the user | `present` |
| Read an image file | `read_image` |
| Search session history | `session_search` / `session_trace` / `session_event_search` / `session_event_read` / `session_event_trace` |
| Timeline (task tree) | `timeline_tree` / `timeline_tasks` / `timeline_read` / `timeline_pull` / `timeline_reply` |
| Persistent terminal | `terminal_open` / `terminal_send` / `terminal_read` / `terminal_list` / `terminal_signal` / `terminal_close` (terminal bundle) |
| Inspect Host plugins/services/tools | `cordis_inspect` |
| Manage profile plugins and bundles | `plugin_manager` (list, install, enable/disable, version exemptions) |
| Background job monitor | `job_output` / `job_list` / `job_kill` |
| Machine selection (execution host) | `list_host` |
| NotebookEdit | n/a (use read/write/edit) |
| background Bash | `bash` with `run_in_background:true`, collect via `job_output` / `job_list` / `job_kill` |
| load a skill (/skill or Skills tool) | `skill` tool (model); `/name` gesture (user) |

> `read_page` (an older DSH mapping name) no longer exists; the page/URL
> fetch tool is `web_fetch`.
> `working_directory` was removed in DSH 0.2.2-rc.3; only Host operations move
> a Session's directory. `create_worktree` was replaced by `enter_worktree`.
> `workflow` and `ralph` were removed in DSH 0.4.0-rc.1; delegate with the
> `subagent` tools instead, and orchestrate a fan-out with parallel `subagent`
> dispatches plus `list_agents` / `wait_agent`.

## DSH 0.4.0-rc.1 notes

- **Subagents are addressed by name.** `subagent` / `subagent_fork` accept an
  optional `name` and return `started subagent <name>`; `list_agents` returns
  shared capacity `{ running, limit, agents }` where each member is
  `{ name, status, description? }`. Continue with
  `send_message({ agent, message })` and stop with
  `interrupt_agent({ agent })` — `agent_id` no longer validates.
- **A subagent returns its final assistant output.** There is no
  `outputSchema` / `structured` result any more: the completion notice
  carries the closing text, and a caller that needs a structured artifact
  validates that file or output itself. A task-specific instruction in the
  prompt is how you ask for a shape (e.g. "return findings as `path:line`").
- **Ralph and Workflow are gone.** `ralph` and `workflow` no longer exist in
  0.4.0-rc.1; existing Sessions still show their old tool calls.
- **`interrupt_agent` is off in built-in presets.** The base bundle and the
  Web `standard` / `cordis` / `ptc` presets set `config.interrupt: false`;
  messaging, discovery, and runtime-context waiting still work.
- **Ordinary forks are independent.** They carry no `parentSession` and are
  not subagents; use `origin === "subagent"` to recognize delegated sessions.
- **`apply_patch` is on by default** wherever `edit` is available (0.2.3-alpha.2).
- **Inspection is one tool.** `cordis_inspect` replaces the older
  `cordis_inspect_list` / `cordis_inspect_query` pair.

## DSH-Only Capabilities Usable by the Methodology

- `subagent` / `subagent_fork` — spawn subagents (background by default).
  Child model selection is **opt-in**: DSH's `modelSelection` and
  `modelDiscovery` default to `false`, so the tools expose no per-call model
  argument and the child inherits the session route. When the host enables
  them, the tools accept `provider` + `model` (and `reasoning_effort`; an
  effort-only override is rejected), discovered with `list_subagent_models`.
  `agent_preset` selects a preset for the child when the host offers presets.
- `list_agents` / `send_message` / `interrupt_agent` / `wait_agent` — reconcile
  live children, continue a settled child's conversation, wait for input, or
  stop one
- `subagent_claude_code` / `subagent_codex` — optional external subagent
  providers, available when their bundles are installed in the profile
- `plugin_manager` — list and manage profile plugins and bundles
- `apply_patch` — apply a multi-file unified-diff patch in one call
- `todo_write` — task tracking (send the ENTIRE list every call)
- `create_goal` / `get_goal` / `update_goal` — persisted long-running goals
  that keep the session working across automatic continuation rounds
- `timeline_tree` / `timeline_tasks` / `timeline_read` / `timeline_pull` /
  `timeline_reply` — the shared task tree for a goal's planned work
- `enter_worktree` / `exit_worktree` — create or enter an isolated worktree
  and return to the source checkout (experimental worktree bundle)
- `terminal_open` and friends — persistent terminals the user can watch
- `session_search` and friends — query prior sessions and events as evidence
- `session_send_message` — message an independent session (only when the user
  explicitly asks)
- `exit_plan_mode` — plan-mode approval
- `present` — declare existing files as deliverables with an open/preview card
- `read_image` — read PNG/JPEG/WebP/GIF images directly
- `schedule_create` / `schedule_list` / `schedule_view` / `schedule_edit` —
  scheduled tasks
- background jobs — `job_output` (with `wait: true`) / `job_list` / `job_kill`

## Skill resources

Loaded skill content arrives inside `<skill_content>` together with a
`<skill_resources>` base-directory hint. Resolve the relative paths a skill
mentions (`references/…`, `prompts/…`, `templates/…`, companion `*.md`) against
that base directory before reading them.
