# Changelog

## [0.4.0](https://github.com/loonghao/umbrella_maya_plugin/compare/v0.3.2...v0.4.0) (2026-12-14)


### Features

* **detect:** recover base64-encoded scriptNode payloads in Maya scenes ([c21ebba](https://github.com/loonghao/umbrella_maya_plugin/commit/c21ebba9abd2fc10d846391a84e430387aa8dc95))


### Bug Fixes

* **detect:** tighten encoded payload filter and fail closed on truncated decode ([428663c](https://github.com/loonghao/umbrella_maya_plugin/commit/428663cc66daa5e2223f528a18f762f6fff9eb8b))

## [0.3.2](https://github.com/loonghao/umbrella_maya_plugin/compare/v0.3.1...v0.3.2) (2026-10-22)


### Bug Fixes

* fail closed on unsafe binary scene cleanup ([9b852b1](https://github.com/loonghao/umbrella_maya_plugin/commit/9b852b1fa41a7758c6496cc2061c9d1a53475fbf)), closes [#3](https://github.com/loonghao/umbrella_maya_plugin/issues/3)

## [0.3.1](https://github.com/loonghao/umbrella_maya_plugin/compare/v0.3.0...v0.3.1) (2026-10-06)


### Bug Fixes

* **build:** use rustls for reqwest so the Linux wheel builds without OpenSSL ([8c4c43d](https://github.com/loonghao/umbrella_maya_plugin/commit/8c4c43df0c9e861de3c0b9a60924f148e430c968))
* **macos:** export the plugin entry points from the bundle, plus PR [#10](https://github.com/loonghao/umbrella_maya_plugin/issues/10) follow-ups ([af30c41](https://github.com/loonghao/umbrella_maya_plugin/commit/af30c412ffe7ffa1dbf0a02b6c1cd267af27c95d))

## [0.3.0](https://github.com/loonghao/umbrella_maya_plugin/compare/v0.2.0...v0.3.0) (2026-10-05)


### Features

* validate Maya SDK and portable Windows toolchains ([300a978](https://github.com/loonghao/umbrella_maya_plugin/commit/300a9781a18194e594ef733f48ca5bfb2ac217d7))


### Bug Fixes

* **windows:** detect the installed Visual Studio generator ([d7a2384](https://github.com/loonghao/umbrella_maya_plugin/commit/d7a238458f04cceabcdf7a6914b4aab5390128e2))

## [0.2.0](https://github.com/loonghao/umbrella_maya_plugin/compare/v0.1.0...v0.2.0) (2026-05-22)


### Features

* add release-please artifact builds ([895667c](https://github.com/loonghao/umbrella_maya_plugin/commit/895667c608a2b1c8f022b81a40fe9bf2e3329577))

## Changelog

All notable changes to this project will be documented in this file.
