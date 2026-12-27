# Changelog

## [0.6.0](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.5.2...v0.6.0) (2026-12-27)


### Features

* **skills:** support DSH 0.4.0-rc.1 without the workflow tool ([b76ecea](https://github.com/JasonFreeLab/dsh-superpowers/commit/b76ecea480d2f1015366e156d8ce8d894e8418be))

## [0.5.2](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.5.1...v0.5.2) (2026-12-18)


### Bug Fixes

* **deps:** support DSH 0.3.0-rc.4 ([23c3630](https://github.com/JasonFreeLab/dsh-superpowers/commit/23c363023ac642ed09ad7a2159d5b39ad311f7fa))

## [0.5.1](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.5.0...v0.5.1) (2026-12-17)


### Bug Fixes

* **docs:** explain the skill base directory placeholder in SDD references ([5bfa9c8](https://github.com/JasonFreeLab/dsh-superpowers/commit/5bfa9c83e47bccd833804b9b465f77d4796f3043))

## [0.5.0](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.4.0...v0.5.0) (2026-12-17)


### Features

* **skills:** upgrade to obra/superpowers v7.1.0 for DSH 0.3.0-rc.3 ([996b892](https://github.com/JasonFreeLab/dsh-superpowers/commit/996b8927ed6fa3cd59e6b062e22f4254801d8127))

## [0.4.0](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.3.1...v0.4.0) (2026-11-18)


### Features

* **skills:** upgrade bundled skills to obra/superpowers v7.0.2 ([9818ac8](https://github.com/JasonFreeLab/dsh-superpowers/commit/9818ac862efa7ee05eea33c59a47b68859a41c64))

## [0.3.1](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.3.0...v0.3.1) (2026-10-04)


### Bug Fixes

* **deps:** require DSH 0.2.0-rc.2 peer versions ([5c33ee7](https://github.com/JasonFreeLab/dsh-superpowers/commit/5c33ee7919a85ddae5d026322fd26b075fdab09c))

## [0.3.0](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.2.0...v0.3.0) (2026-10-04)


### Features

* **skill:** orchestrate diagnosing fan-outs with DSH workflow + schema ([a385157](https://github.com/JasonFreeLab/dsh-superpowers/commit/a3851574af4d093c189892359e574ad427e76a9b))
* **skills:** upgrade bundled skills to obra/superpowers v6.4.2 ([283e291](https://github.com/JasonFreeLab/dsh-superpowers/commit/283e291d82d06aa59fa278abd42e291d9c582554))


### Bug Fixes

* **docs:** correct DSH tool mapping for 0.2.0-rc.2 ([773370d](https://github.com/JasonFreeLab/dsh-superpowers/commit/773370dcccd3176b22942bb0be3eaecf69acbbe8))

## [0.2.0](https://github.com/JasonFreeLab/dsh-superpowers/compare/v0.1.3...v0.2.0) (2026-09-05)


### Features

* use AGENTS.md/CLAUDE.md guidance instead of dsh.md ([ca2458c](https://github.com/JasonFreeLab/dsh-superpowers/commit/ca2458c24119e1223c1b425be71fff8e802807f0))

## 0.1.0

- Initial release: port the 14 skills from obra/superpowers v6.3.0 to DSH.
- Registers a global-layer SkillProvider via `ctx.skills.registerProvider` (rank 550, overridable by project/user skills).
- 14 skills kept in original English (i18n), mapped onto the DSH toolset.
- Ships `scripts/verify.mjs` structural check + runtime smoke.
