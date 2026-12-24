# Changelog

## [0.2.0](https://github.com/damacus/zitadel-tui/compare/v0.1.8...v0.2.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* apps delete and users grant-iam-owner now resolve the target through a required selector group before mutating; unknown or duplicate matches fail with not_found/ambiguous instead of reaching the mutation endpoint.
* --json and --once flags removed (unknown arg, exit 2). Headless commands always print the JSON envelope to stdout; there is no human output mode (the TUI is the human interface). Command failures now exit 1 instead of 0. auth login no longer prompts for a client ID on stdin; pass --client-id or set device_client_id in config.

### Features

* add an offline TUI demo ([#182](https://github.com/damacus/zitadel-tui/issues/182)) ([bb7842a](https://github.com/damacus/zitadel-tui/commit/bb7842a6aa096e9b3080a7980f29a40076df1a3c))
* browse Zitadel resources in a directory ([#179](https://github.com/damacus/zitadel-tui/issues/179)) ([32d9732](https://github.com/damacus/zitadel-tui/commit/32d9732bdfeafbe0663fbd8f5ec5bb642241b27f))
* JSON output contract + typed errors + summary projections (stack 3/4) ([#163](https://github.com/damacus/zitadel-tui/issues/163)) ([12914e8](https://github.com/damacus/zitadel-tui/commit/12914e8450b21399dbf3b865073d1204c8457972))
* manage scoped Zitadel resources in a tabbed workspace ([#180](https://github.com/damacus/zitadel-tui/issues/180)) ([fdb74ad](https://github.com/damacus/zitadel-tui/commit/fdb74ad794ae2bce376f95b10930a6c6261e3e6f))
* selectors, get/projects commands, --limit, env secrets, agent guide (stack 4/4) ([#164](https://github.com/damacus/zitadel-tui/issues/164)) ([3d1df1c](https://github.com/damacus/zitadel-tui/commit/3d1df1cba39b54f981cf0d61e0577be4d1c3fce8))


### Bug Fixes

* **deps:** update rust crate anyhow to v1.0.105 ([#181](https://github.com/damacus/zitadel-tui/issues/181)) ([d32a48b](https://github.com/damacus/zitadel-tui/commit/d32a48b02c3361944339e7ccf82338ee98264017))
* **deps:** update rust crate clap to v4.6.10 ([#183](https://github.com/damacus/zitadel-tui/issues/183)) ([19e4e3f](https://github.com/damacus/zitadel-tui/commit/19e4e3f3030bcf590d71e06f80d9b7d14c50381b))
* **deps:** update rust crate jsonwebtoken to v11 ([#136](https://github.com/damacus/zitadel-tui/issues/136)) ([89e9795](https://github.com/damacus/zitadel-tui/commit/89e9795972adf2d2bb95fc566cdd0332f815cf96))
* **deps:** update rust crate jsonwebtoken to v12 ([#173](https://github.com/damacus/zitadel-tui/issues/173)) ([74dd45a](https://github.com/damacus/zitadel-tui/commit/74dd45af8c7dbe9d475142e254041c737984c966))
* **deps:** update rust crate serde to v1.0.230 ([#188](https://github.com/damacus/zitadel-tui/issues/188)) ([caf4153](https://github.com/damacus/zitadel-tui/commit/caf415360fef988a3b7a3074fdcaca2163f5899d))
* **deps:** update rust crate serde_json to v1.0.157 ([#187](https://github.com/damacus/zitadel-tui/issues/187)) ([d05367c](https://github.com/damacus/zitadel-tui/commit/d05367c5e1a239384d92d29d69f749085dce468b))
* **deps:** update rust crate tokio to v1.54.2 ([#189](https://github.com/damacus/zitadel-tui/issues/189)) ([fdd22fc](https://github.com/damacus/zitadel-tui/commit/fdd22fc5817f8e7564ae078eb24f28f0cf4b4614))
* **deps:** update rust crate tokio to v1.55.0 ([#191](https://github.com/damacus/zitadel-tui/issues/191)) ([f65c714](https://github.com/damacus/zitadel-tui/commit/f65c714a724d3391d15d8904ea8f163234cb9193))
* **deps:** update rust crate toml to v1.2.1 ([#172](https://github.com/damacus/zitadel-tui/issues/172)) ([de51a69](https://github.com/damacus/zitadel-tui/commit/de51a69de06bbdc539cbdc97ca406b5eba675749))
* **deps:** update rust crate toml to v1.2.2 ([#178](https://github.com/damacus/zitadel-tui/issues/178)) ([20143f6](https://github.com/damacus/zitadel-tui/commit/20143f628ca8775df69d32ce294ee9f25873460f))
* **deps:** update rust crate toml to v1.2.3 ([#184](https://github.com/damacus/zitadel-tui/issues/184)) ([54ca516](https://github.com/damacus/zitadel-tui/commit/54ca516c5a952554bbdf8db94619e20877d8e24f))
* **deps:** update rust docker tag to v1.100 ([#152](https://github.com/damacus/zitadel-tui/issues/152)) ([e358cc6](https://github.com/damacus/zitadel-tui/commit/e358cc6d4e81e836207a821c6ea75d8fcf7534c4))
* gate dependency automerge on shipped builds ([#177](https://github.com/damacus/zitadel-tui/issues/177)) ([1aed4ff](https://github.com/damacus/zitadel-tui/commit/1aed4ff295a9cd8dff02f0ae5abde8e37f11280f))
* gate Renovate automerge on age and CI ([756df36](https://github.com/damacus/zitadel-tui/commit/756df36619045dfe35a2f5d4c86c5b2f6b121d84))

## [0.1.8](https://github.com/damacus/zitadel-tui/compare/v0.1.7...v0.1.8) (2026-07-13)


### Bug Fixes

* **auth:** protect existing token cache ([#124](https://github.com/damacus/zitadel-tui/issues/124)) ([caaad51](https://github.com/damacus/zitadel-tui/commit/caaad5139ab10d2a8e64a58b381c31d6bc993fbe))

## [0.1.7](https://github.com/damacus/zitadel-tui/compare/v0.1.6...v0.1.7) (2026-05-12)


### Features

* improve TUI form UX with cursor and keystroke fix ([8f74020](https://github.com/damacus/zitadel-tui/commit/8f7402055f4f0d829c8cbbfd84f9c5398f9ef02e))


### Bug Fixes

* add clippy allow for await_holding_lock in test ([#107](https://github.com/damacus/zitadel-tui/issues/107)) ([9844f13](https://github.com/damacus/zitadel-tui/commit/9844f138dfb8d77a2da9ebcfa6567705cb872fe0))
* **auth:** reject OIDC sessions for API commands ([24ec9a8](https://github.com/damacus/zitadel-tui/commit/24ec9a893afcf10af8143b504f398c77c887a832))
* clear ZITADEL_TOKEN env var in tests that rely on config/cache credentials ([b21a0a3](https://github.com/damacus/zitadel-tui/commit/b21a0a3c46e2f4310a50b7f659f8bc14460d7410))

## [0.1.6](https://github.com/damacus/zitadel-tui/compare/v0.1.5...v0.1.6) (2026-04-27)


### Bug Fixes

* **auth:** use userinfo for session status ([f2e46d1](https://github.com/damacus/zitadel-tui/commit/f2e46d115839d5ab965524c11c3b1c2c29966916))

## [0.1.5](https://github.com/damacus/zitadel-tui/compare/v0.1.4...v0.1.5) (2026-04-27)


### Bug Fixes

* **auth:** validate device login with userinfo ([a30740f](https://github.com/damacus/zitadel-tui/commit/a30740fee2a592c57fc3da2ee7f23967599c6fd4))

## [0.1.4](https://github.com/damacus/zitadel-tui/compare/v0.1.3...v0.1.4) (2026-04-27)


### Bug Fixes

* allow subcommands without once ([3625aba](https://github.com/damacus/zitadel-tui/commit/3625abab84e6b0bcc3e4f64e1954c25b8cefce7f))
* classify API app records ([#91](https://github.com/damacus/zitadel-tui/issues/91)) ([e10ac65](https://github.com/damacus/zitadel-tui/commit/e10ac6587e0d37852b99139bbc8fe61eade98e85))
* classify oidc apps without auth method ([444ac75](https://github.com/damacus/zitadel-tui/commit/444ac75fc8ec5992df76c0c2b3321e9d6283bc3e)), closes [#88](https://github.com/damacus/zitadel-tui/issues/88)
* handle machine user records ([#92](https://github.com/damacus/zitadel-tui/issues/92)) ([dbbfa8e](https://github.com/damacus/zitadel-tui/commit/dbbfa8e5289b759723838d8192a6e59febdf4257))
* hide deprecated once flag ([898cd85](https://github.com/damacus/zitadel-tui/commit/898cd8516cd430a98a299ca661f2de8a800af200))
* read service account auth status id ([#95](https://github.com/damacus/zitadel-tui/issues/95)) ([dd87e13](https://github.com/damacus/zitadel-tui/commit/dd87e131d18785e22157ecd43edb0ad1d34170f2))
* remember device login client id ([#85](https://github.com/damacus/zitadel-tui/issues/85)) ([dcb4972](https://github.com/damacus/zitadel-tui/commit/dcb497273ade344fa44566c5378329d3767611ec))
* show empty list feedback ([#93](https://github.com/damacus/zitadel-tui/issues/93)) ([06ec567](https://github.com/damacus/zitadel-tui/commit/06ec56746066ec7edc01cfa0efe497a95bfe952e))

## [0.1.3](https://github.com/damacus/zitadel-tui/compare/v0.1.2...v0.1.3) (2026-04-27)


### Features

* add responsive TUI shell ([#80](https://github.com/damacus/zitadel-tui/issues/80)) ([da6a905](https://github.com/damacus/zitadel-tui/commit/da6a905c6270fff11a71b08d817f43eac9a4efc6))
* OAuth2 Device Flow login/logout (auth login, auth logout) ([#63](https://github.com/damacus/zitadel-tui/issues/63)) ([4a974f9](https://github.com/damacus/zitadel-tui/commit/4a974f9639d951414593856ab1b3091513a870fa))

## [0.1.2](https://github.com/damacus/zitadel-tui/compare/v0.1.1...v0.1.2) (2026-04-02)


### Features

* add token cache and OIDC device flow modules ([#66](https://github.com/damacus/zitadel-tui/issues/66)) ([ec893af](https://github.com/damacus/zitadel-tui/commit/ec893af10b02259c0cbf619c372731318229e139))


### Bug Fixes

* **docs:** document all CLI options and correct config guidance ([#61](https://github.com/damacus/zitadel-tui/issues/61)) ([3db4ac9](https://github.com/damacus/zitadel-tui/commit/3db4ac9f90c99c33e0d57dd3ed7c7d96ce97f129))

## [0.1.1](https://github.com/damacus/zitadel-tui/compare/v0.1.0...v0.1.1) (2026-03-26)


### Features

* add GitHub workflows and make app public-ready ([9b90e12](https://github.com/damacus/zitadel-tui/commit/9b90e122fb6a46d925063dfeabf8367f991d28f3))
* add interactive command atelier workflows ([3efa7b0](https://github.com/damacus/zitadel-tui/commit/3efa7b0a9d602a875bddf8c1db6b94c9feaa633d))
* add YAML-based predefined users configuration ([b60dc8e](https://github.com/damacus/zitadel-tui/commit/b60dc8e23f83c28e2e9a66e6b81691f73a961617))
* bootstrap rust zitadel tui migration ([3ae1dbb](https://github.com/damacus/zitadel-tui/commit/3ae1dbb98cd47b1abe61f91c5804b3fe266fa7f3))


### Bug Fixes

* correct Ruby version requirement in README ([#7](https://github.com/damacus/zitadel-tui/issues/7)) ([3166e22](https://github.com/damacus/zitadel-tui/commit/3166e22e7a7a270729094e291cb1190f1529bd93))
* harden config and auth handling ([5bc0ecc](https://github.com/damacus/zitadel-tui/commit/5bc0ecc14af92d50ec37853065bbe018e2617cb0))


### Performance Improvements

* parallelize conductor refreshes ([75f4bbc](https://github.com/damacus/zitadel-tui/commit/75f4bbc1bfe86659c624ef054a709bcb8dd2a2e4))

## [1.0.1](https://github.com/damacus/zitadel-tui/compare/v1.0.0...v1.0.1) (2026-01-22)


### Bug Fixes

* correct Ruby version requirement in README ([#7](https://github.com/damacus/zitadel-tui/issues/7)) ([3166e22](https://github.com/damacus/zitadel-tui/commit/3166e22e7a7a270729094e291cb1190f1529bd93))

## 1.0.0 (2026-01-22)


### Features

* add GitHub workflows and make app public-ready ([9b90e12](https://github.com/damacus/zitadel-tui/commit/9b90e122fb6a46d925063dfeabf8367f991d28f3))
* add YAML-based predefined users configuration ([b60dc8e](https://github.com/damacus/zitadel-tui/commit/b60dc8e23f83c28e2e9a66e6b81691f73a961617))
