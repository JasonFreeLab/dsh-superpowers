# dsh-superpowers

English | [中文](README.zh.md)

[![npm version](https://img.shields.io/npm/v/@jasonfreelab/dsh-superpowers)](https://www.npmjs.com/package/@jasonfreelab/dsh-superpowers) [![GitHub release](https://img.shields.io/github/v/release/JasonFreeLab/dsh-superpowers)](https://github.com/JasonFreeLab/dsh-superpowers/releases) [![License](https://img.shields.io/npm/l/@jasonfreelab/dsh-superpowers)](./LICENSE)

A [DSH](https://github.com/deepseek-ai/deepseek-harness) (DeepSeek Harness) port of [obra/superpowers](https://github.com/obra/superpowers) — the full multi-agent software-development methodology, available out of the box as native DSH skills.

> Ported from upstream [obra/superpowers](https://github.com/obra/superpowers) (v7.1.0, by Jesse Vincent / Prime Radiant), targeting DSH 0.3.0-rc.4. Skill content is taken directly from upstream and mapped onto the DSH toolset.

## Table of Contents

- [Features](#features)
- [Install](#install)
- [Usage](#usage)
- [Included skills](#included-skills)
- [Tool mapping](#tool-mapping)
- [Layout](#layout)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Features

- **15 methodology skills** — brainstorm → plan → TDD → systematic debugging → code review → integrate, plus session diagnosis.
- **Native DSH skills** — injected into `ctx.skills` via a `SkillProvider` (rank 550; overridable by project/user skills).
- **English (i18n)** — skill content kept in original English; Chinese docs in `README.zh.md`.
- **Zero-build install** — `lib/` is committed, so GitHub installs need no build step.
- **Automated releases** — `release-please` (versioning + CHANGELOG + release notes) plus trusted publishing to npm and GitHub Packages.

## Install

Using the `web` profile as the example (change `--profile` for others). Requires `Node >= 24.22.3` (or `>= 26.13.1`; DSH 0.2.3+ requires these), `pnpm >= 9`, and DSH `0.3.0-rc.3` (`engines.dsh` in `package.json` pins the supported range).

```sh
# From npm (recommended)
dsh plugin --profile web add @jasonfreelab/dsh-superpowers

# Local path install (dev / offline)
git clone https://github.com/JasonFreeLab/dsh-superpowers.git && cd dsh-superpowers
pnpm install && pnpm build
dsh plugin --profile web add ./

# Verify: you should see id: superpowers
dsh --profile web --dump-config | grep -A2 '@jasonfreelab/dsh-superpowers'

# Update / uninstall
dsh plugin --profile web add @jasonfreelab/dsh-superpowers
dsh plugin --profile web remove @jasonfreelab/dsh-superpowers
```

> Also published to GitHub Packages (requires auth): `npm.pkg.github.com/@jasonfreelab/dsh-superpowers`.

## Usage

### In the DSH web UI

1. Start the web UI and open the printed URL: `dsh web` (alias of `dsh --profile web`).
2. Start a new session. The 15 skills are registered automatically in `ctx.skills` and appear in the model's `<available_skills>` catalog — no extra setup.
3. The model loads the matching skill by itself via the `skill` tool.
4. You can also invoke a skill explicitly with `/skill-name`, e.g. `/superpower-brainstorming`.

### Typical flows

```
Build me X    → superpower-brainstorming → superpower-writing-plans → superpower-subagent-driven-development
Fix this bug  → superpower-systematic-debugging
Review this   → superpower-requesting-code-review
Session went wrong → superpower-diagnosing-superpowers
```

Verify: inside a session `await ctx.skills.list({cwd})` should return 15 entries with `provider: superpowers`.

## Included skills

| Skill | When it triggers |
| --- | --- |
| `superpower-using-superpowers` | Use when starting any conversation — establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions |
| `superpower-brainstorming` | Use before any creative work — creating features, building components, adding functionality, or modifying behavior, or planning anything new (v7 rebuild: draws out intent before proposing) |
| `superpower-writing-plans` | Use when you have a spec or requirements for a multi-step task, before touching code |
| `superpower-using-git-worktrees` | Use when starting feature work that needs isolation from the current workspace, or before executing implementation plans |
| `superpower-executing-plans` | Use when executing a plan inline in the current session as the implementer yourself — your human partner chose inline execution, or no subagent tool is available |
| `superpower-subagent-driven-development` | Use when executing implementation plans with independent tasks in the current session |
| `superpower-dispatching-parallel-agents` | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| `superpower-test-driven-development` | Use when implementing any feature or bugfix, before writing implementation code |
| `superpower-systematic-debugging` | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| `superpower-verification-before-completion` | Use before claiming work is complete, fixed, or passing — run verification commands and confirm output before any success claim |
| `superpower-requesting-code-review` | Use when completing tasks, implementing major features, or before merging |
| `superpower-receiving-code-review` | Use when receiving code review feedback, before implementing suggestions |
| `superpower-finishing-a-development-branch` | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work |
| `superpower-writing-skills` | Use when creating new skills, editing existing skills, or verifying skills work before deployment |
| `superpower-diagnosing-superpowers` | Use when a superpowers session went wrong (repeated work, ignored plans, stumbles, a skill that didn't fire, unexpected cost) — investigate it, or build a maintainer bug report |

## Tool mapping

Upstream references Claude Code tools; this package maps them onto DSH tools (see `skills/superpower-using-superpowers/references/dsh-tools.md`):

| Claude Code | DSH |
| --- | --- |
| Bash | `bash` |
| Read / Write / Edit `/` multi-file patch | `read` / `write` / `edit` / `apply_patch` |
| Glob / Grep | `glob` / `grep` |
| TodoWrite | `todo_write` |
| Task (subagent) | `subagent` / `subagent_fork` (`name` to address; `list_agents` / `send_message` / `wait_agent`) |
| Worktree | `enter_worktree` / `exit_worktree` (experimental worktree bundle) |
| ExitPlanMode | `exit_plan_mode` |
| AskUserQuestion | `ask_user_question` |
| WebFetch / WebSearch | `web_fetch` / `web_search` |
| Present a deliverable | `present` |
| Read an image | `read_image` |
| Inspect Host plugins/tools | `cordis_inspect` |
| Persistent terminal | `terminal_open` / `terminal_send` / `terminal_read` |
| Timeline task tree | `timeline_tree` / `timeline_tasks` / `timeline_pull` |
| Load a skill | `skill` tool / `/name` gesture |

## Layout

```
src/superpowers.ts       # SkillProvider (rank 550), lazily loads SKILL.md bodies
skills/                  # 15 skills (English; references/ and companion scripts/)
lib/                     # build output (committed for zero-build installs)
scripts/                 # test.mjs + verify.mjs
cordis.patch.yml         # bundle patch
.github/workflows/       # ci.yml + release.yml + release-please.yml
```

## Development

```sh
pnpm install
npm run build        # or: pnpm build
npm run typecheck
npm test             # comprehensive (content hygiene + real SkillRegistry)
npm run verify       # structural + runtime smoke
```

### Release CI

Release PRs created with the default `GITHUB_TOKEN` do not start CI: GitHub holds that `pull_request` run in an approval-required state and reports it as failed when the PR merges. Add a fine-grained personal access token with `Contents` and `Pull requests` write access as the `RELEASE_PLEASE_TOKEN` repository secret; the release-please workflow then uses it and release PRs run CI normally. Without the secret, release PRs rely on the publish job's `npm test` / `verify` and the CI run after merge.

`release.yml` is manual-only (`workflow_dispatch`) for retrying a failed publish; the normal path is the `publish` job in `release-please.yml`. A tag push must not trigger it, because the tag is created with `RELEASE_PLEASE_TOKEN` and would publish the same version twice.

## Contributing

Issues and pull requests are welcome. The upstream methodology lives in [obra/superpowers](https://github.com/obra/superpowers).

## License

[MIT](./LICENSE), matching upstream [obra/superpowers](https://github.com/obra/superpowers) (Jesse Vincent / Prime Radiant).
