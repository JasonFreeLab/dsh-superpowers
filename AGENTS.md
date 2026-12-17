# AGENTS.md

This repository is a DSH plugin that ports the obra/superpowers skills.

- Skill content is English (i18n); only README.md and README.zh.md may contain Chinese.
- Skill names use the `superpower-` prefix; cross-references use `superpower-<name>`.
- Claude Code tools are mapped to DSH tools (see `skills/superpower-using-superpowers/references/dsh-tools.md`).
- `engines.dsh` in `package.json` is the single source of truth for the supported DSH range; DSH reads it before `peerDependencies`, so both must match the DSH release the port targets.
- Release PRs are created by `release-please` with `GITHUB_TOKEN` by default; GitHub holds their `pull_request` CI run in an approval-required state (it is reported as failed when the PR merges). Configure a fine-grained PAT as the `RELEASE_PLEASE_TOKEN` repository secret and the workflow picks it up automatically; without it, release PRs rely on the publish job's checks and the post-merge CI.
- Run `npm run build && npm test && npm run verify` before committing.
