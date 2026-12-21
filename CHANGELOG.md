# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.0.35](https://github.com/brickhouse-tech/build-info/compare/v1.0.34...v1.0.35) (2026-12-21)


### Bug Fixes

* **deps:** scope the minimatch override so the release tooling keeps minimatch 3 ([50ab923](https://github.com/brickhouse-tech/build-info/commit/50ab92301c4147ceb25a5bd22fccae891a5f49b7))

## [1.0.34](https://github.com/brickhouse-tech/build-info/compare/v1.0.33...v1.0.34) (2026-12-03)

## [1.0.33](https://github.com/brickhouse-tech/build-info/compare/v1.0.32...v1.0.33) (2026-12-01)

## [1.0.32](https://github.com/brickhouse-tech/build-info/compare/v1.0.31...v1.0.32) (2026-11-09)


### Bug Fixes

* **deps:** bump simple-git to 4.0.2 for patched @simple-git/argv-parser ([6d40c16](https://github.com/brickhouse-tech/build-info/commit/6d40c16817ffc4cd85cf6b74a02ad170abed54b8))

## [1.0.31](https://github.com/brickhouse-tech/build-info/compare/v1.0.30...v1.0.31) (2026-10-30)

## [1.0.30](https://github.com/brickhouse-tech/build-info/compare/v1.0.29...v1.0.30) (2026-10-30)

## [1.0.29](https://github.com/brickhouse-tech/build-info/compare/v1.0.28...v1.0.29) (2026-10-21)

## [1.0.28](https://github.com/brickhouse-tech/build-info/compare/v1.0.27...v1.0.28) (2026-10-16)

## [1.0.27](https://github.com/brickhouse-tech/build-info/compare/v1.0.26...v1.0.27) (2026-10-16)

## [1.0.26](https://github.com/brickhouse-tech/build-info/compare/v1.0.25...v1.0.26) (2026-10-16)

## [1.0.25](https://github.com/brickhouse-tech/build-info/compare/v1.0.24...v1.0.25) (2026-09-10)

## [1.0.24](https://github.com/brickhouse-tech/build-info/compare/v1.0.23...v1.0.24) (2026-09-10)

## [1.0.23](https://github.com/brickhouse-tech/build-info/compare/v1.0.22...v1.0.23) (2026-09-02)

## [1.0.22](https://github.com/brickhouse-tech/build-info/compare/v1.0.21...v1.0.22) (2026-08-11)

## [1.0.21](https://github.com/brickhouse-tech/build-info/compare/v1.0.20...v1.0.21) (2026-08-05)

## [1.0.20](https://github.com/brickhouse-tech/build-info/compare/v1.0.19...v1.0.20) (2026-07-25)

## [1.0.19](https://github.com/brickhouse-tech/build-info/compare/v1.0.18...v1.0.19) (2026-07-25)

## [1.0.18](https://github.com/brickhouse-tech/build-info/compare/v1.0.17...v1.0.18) (2026-07-20)

## [1.0.17](https://github.com/brickhouse-tech/build-info/compare/v1.0.16...v1.0.17) (2026-06-29)

## [1.0.16](https://github.com/brickhouse-tech/build-info/compare/v1.0.15...v1.0.16) (2026-06-16)

## [1.0.15](https://github.com/brickhouse-tech/build-info/compare/v1.0.14...v1.0.15) (2026-06-16)

## [1.0.14](https://github.com/brickhouse-tech/build-info/compare/v1.0.13...v1.0.14) (2026-06-16)

## [1.0.13](https://github.com/brickhouse-tech/build-info/compare/v1.0.12...v1.0.13) (2026-05-18)

## [1.0.12](https://github.com/brickhouse-tech/build-info/compare/v1.0.11...v1.0.12) (2026-05-13)

## [1.0.11](https://github.com/brickhouse-tech/build-info/compare/v1.0.10...v1.0.11) (2026-05-12)

## [1.0.10](https://github.com/brickhouse-tech/build-info/compare/v1.0.9...v1.0.10) (2026-04-24)

## [1.0.9](https://github.com/brickhouse-tech/build-info/compare/v1.0.8...v1.0.9) (2026-04-11)

## [1.0.8](https://github.com/brickhouse-tech/build-info/compare/v1.0.7...v1.0.8) (2026-04-04)

## [1.0.7](https://github.com/brickhouse-tech/build-info/compare/v1.0.6...v1.0.7) (2026-04-01)

## [1.0.6](https://github.com/brickhouse-tech/build-info/compare/v1.0.5...v1.0.6) (2026-04-01)

## [1.0.5](https://github.com/brickhouse-tech/build-info/compare/v1.0.4...v1.0.5) (2026-03-26)

## [1.0.4](https://github.com/brickhouse-tech/build-info/compare/v1.0.3...v1.0.4) (2026-03-17)

## [1.0.3](https://github.com/brickhouse-tech/build-info/compare/v1.0.2...v1.0.3) (2026-03-15)

## [1.0.2](https://github.com/brickhouse-tech/build-info/compare/v1.0.1...v1.0.2) (2026-02-25)

## [1.0.1](https://github.com/brickhouse-tech/build-info/compare/v1.0.0...v1.0.1) (2026-02-24)

## [1.0.0](https://github.com/brickhouse-tech/build-info/compare/v0.1.1...v1.0.0) (2026-02-24)


### ⚠ BREAKING CHANGES

* Requires Node >= 18

Removed:
- esm (replaced by native ES modules via "type": "module")
- babel (all of it — @babel/cli, core, node, preset-env, runtime, plugin-transform-runtime)
- gulp + gulp-babel + gulp-eslint (no build step needed)
- bluebird (replaced by native Promise/async-await)
- lodash (replaced by native Object methods)
- macos-release (use os.platform() + os.release() directly)
- os-name (same)
- coveralls (eliminated last unfixable CVE)
- jest + jest-cli + jest-extended + jest-expect-message (replaced by vitest)
- eslint-watch + babel-eslint + eslint-config-gulp + eslint plugins
- del, sort-package-json, esm
- yarn.lock (migrated to npm)

Added:
- simple-git v3 (was v1)
- vitest (modern test runner with native ESM support)

Results:
- 0 CVEs (was 22)
- 2 dependencies (was 14 + 24 devDeps)
- 54 packages total (was 908)
- 6 tests passing
- No build step required (ship source directly)

### Features

* modernize to native ES modules, npm, zero CVEs ([64968a7](https://github.com/brickhouse-tech/build-info/commit/64968a7e096a70fbb2e08a5b73bbdcadea527c64))


### Bug Fixes

* **security:** resolve 21 of 22 CVE vulnerabilities ([7443e08](https://github.com/brickhouse-tech/build-info/commit/7443e083bffbe47cd536e8f49c05a919f3bb87ad))
