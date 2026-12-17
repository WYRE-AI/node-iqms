## [1.0.3](https://github.com/WYRE-AI/node-iqms/compare/v1.0.2...v1.0.3) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#34](https://github.com/WYRE-AI/node-iqms/issues/34)) ([6c45cb1](https://github.com/WYRE-AI/node-iqms/commit/6c45cb1beea1c3419e57b2b2714812666897bb6f))

## [1.0.2](https://github.com/wyre-technology/node-iqms/compare/v1.0.1...v1.0.2) (2026-08-13)


### Bug Fixes

* **ci:** bump add-to-project reusable-workflow pin to post-[#44](https://github.com/wyre-technology/node-iqms/issues/44) SHA ([#32](https://github.com/wyre-technology/node-iqms/issues/32)) ([7b4c479](https://github.com/wyre-technology/node-iqms/commit/7b4c479b61c6f6cffd66b41382ebbf0ad72e8814))

## [1.0.1](https://github.com/wyre-technology/node-iqms/compare/v1.0.0...v1.0.1) (2026-07-23)


### Bug Fixes

* **build:** ignoreDeprecations for TS7 DTS build breakage (already on ^6.0.3) ([#24](https://github.com/wyre-technology/node-iqms/issues/24)) ([e38dac1](https://github.com/wyre-technology/node-iqms/commit/e38dac17ac989a27e59da01a92b5ae37692526be))
* **ci:** drop Node 18.x from the test matrix (EOL, vitest 4 requires 20.12+) ([#25](https://github.com/wyre-technology/node-iqms/issues/25)) ([2bbee93](https://github.com/wyre-technology/node-iqms/commit/2bbee93bb9daf1fe7e2162df286d822d0631184e))
* **security:** SHA-pin auto-add-to-project.yml [@main](https://github.com/main) -> [@6ae1533dd72f](https://github.com/6ae1533dd72f) (warden C-4) ([#15](https://github.com/wyre-technology/node-iqms/issues/15)) ([03ff076](https://github.com/wyre-technology/node-iqms/commit/03ff0762cbf1c6f7a03d4f48e8d00b2ce72fc529))

# 1.0.0 (2026-05-04)


### Bug Fixes

* **add-to-project:** call shared reusable workflow ([#2](https://github.com/wyre-technology/node-iqms/issues/2)) ([d64d5b0](https://github.com/wyre-technology/node-iqms/commit/d64d5b0d1c291b4e2027fab2ab24e7271fd56417))


### Features

* initial scaffold of @wyre-technology/node-iqms ([5c15d15](https://github.com/wyre-technology/node-iqms/commit/5c15d15d6c38d7bea2d1cc1a2c3811a23acce23f))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added

- **The release job no longer persists a write-scoped git credential across `npm ci`.** It declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through the release job's dependency install and build steps — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250)

- Initial scaffold of `@wyre-technology/node-iqms` SDK.
- Oracle read driver with parameterized query layer for work orders, inventory, BOMs,
  sales orders, purchase orders, schedule, and quality entities. Queries are marked
  TENTATIVE pending design-partner schema validation.
- WebAPI write driver scaffold (DELMIAworks WebAPI module). All write operations are
  stubbed with `NotImplementedError` until access to vendor SDK documentation.
- Public resource classes that route reads to the Oracle driver and writes to the
  WebAPI driver, with a clear `DriverNotConfiguredError` when WebAPI credentials are
  not supplied.
