# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [4.5.1](https://github.com/yeskiy/rustwasm-loader/compare/v4.5.0...v4.5.1) (2026-12-18)

## [4.5.0](https://github.com/yeskiy/rustwasm-loader/compare/v4.4.1...v4.5.0) (2026-10-15)

### Features

* **build:** add an in-process queue for target folder locks ([c46e4cd](https://github.com/yeskiy/rustwasm-loader/commit/c46e4cdd0061643801c8011098b3718d448679ea))
* **build:** reuse one cargo target folder across the builds of a crate ([cd1cc38](https://github.com/yeskiy/rustwasm-loader/commit/cd1cc38e174726ff5a684d8eacfb44ca189ac51e))

### Bug Fixes

* build crates with relative paths and workspace membership ([92b44b6](https://github.com/yeskiy/rustwasm-loader/commit/92b44b61479c56fd43eb9fa8139852fcf2517713))
* **next:** skip rust module files in the edge prebuild ([4216101](https://github.com/yeskiy/rustwasm-loader/commit/42161011b83471564424336de5327b1595b3eb59))
* rebuild when any rust source file of an entry changes ([ec0a78f](https://github.com/yeskiy/rustwasm-loader/commit/ec0a78f56c014763b809395f8f2e3d791f3ce861))
* sort recorded sources with an explicit compare function ([94ed5c6](https://github.com/yeskiy/rustwasm-loader/commit/94ed5c60f7a3e023b7ae13828e7c1ca0f47b8cec))

## [4.4.1](https://github.com/yeskiy/rustwasm-loader/compare/v4.4.0...v4.4.1) (2026-09-20)

### Bug Fixes

* **ci:** pin the docs actions and install without lifecycle scripts ([1565a01](https://github.com/yeskiy/rustwasm-loader/commit/1565a01970327a6a6274313e2acaeb6cf0057f76))
* **ci:** publish on a supported node version without install scripts ([a8c9677](https://github.com/yeskiy/rustwasm-loader/commit/a8c967775b68b045f98e2c53079eaf0ef2cfca3e))

## [4.4.0](https://github.com/yeskiy/rustwasm-loader/compare/v4.3.0...v4.4.0) (2026-09-20)

### Features

* **loader:** expose and type wasm-bindgen classes ([344aa72](https://github.com/yeskiy/rustwasm-loader/commit/344aa72cc03a7523b4d181c441dcf6a69506bea3))

### Bug Fixes

* emit the memory initializer only when the glue defines it ([55c33a4](https://github.com/yeskiy/rustwasm-loader/commit/55c33a4e1f89e7a4b8d7c3d65e42b0855a651ac6))
* **loader:** apply the public path to the async wasm URL ([6adb635](https://github.com/yeskiy/rustwasm-loader/commit/6adb63550d6ef8e1ab67e9056cc3e0d96fdf0465))
* **loader:** fall through when binary-install is absent ([6979290](https://github.com/yeskiy/rustwasm-loader/commit/69792900641ba3e11c93f9f39b528901024b7733))
* **loader:** keep the emitted module identical when types are generated ([f416447](https://github.com/yeskiy/rustwasm-loader/commit/f4164479b6ad7df770f53c74aceb61a1a829a57f))
* **loader:** support an absolute public path for the async wasm URL ([a2acbaf](https://github.com/yeskiy/rustwasm-loader/commit/a2acbaf9d88161da7a92d3ffc477918322fab754))
* lock the shared build folder across processes ([e124b65](https://github.com/yeskiy/rustwasm-loader/commit/e124b656436eaede0421f97a0d9f031250fd1ca0))
* narrow the node range and refresh every dependency ([c6fc7fb](https://github.com/yeskiy/rustwasm-loader/commit/c6fc7fb7709a3e8d71b4aa77c48a449a12f4fb81))
* **next:** move the edge example off a broken route handler ([aca686a](https://github.com/yeskiy/rustwasm-loader/commit/aca686ad9fbde73f08b0d60d6bcbea218db9cb89))
* **next:** rebuild and resolve the wasm when the Rust inputs change ([b448344](https://github.com/yeskiy/rustwasm-loader/commit/b448344d337346862f530628e22e599032a66d1f))
* **next:** write the turbopack config shape the running next reads ([8c13d35](https://github.com/yeskiy/rustwasm-loader/commit/8c13d35fa7d9735b774247cecfb372780f2e6a6a))
* strip the merged wasm-bindgen glue footer ([280eb9d](https://github.com/yeskiy/rustwasm-loader/commit/280eb9d1b69361d21b724792fb6090825221c854))

## [4.3.0](https://github.com/yeskiy/rustwasm-loader/compare/v4.2.0...v4.3.0) (2026-06-29)


### Features

* add a tsserver plugin for live .rs types in the editor ([70e9c5c](https://github.com/yeskiy/rustwasm-loader/commit/70e9c5ce030f0f7fe3e1ef0729602f350496f4df))
* emit type sidecars during builds via the `types` option ([50e73a8](https://github.com/yeskiy/rustwasm-loader/commit/50e73a80a92e8d3154cbc30d1a5733606cc0a552))
* generate TypeScript types for .rs imports ([b00bb46](https://github.com/yeskiy/rustwasm-loader/commit/b00bb4628de0975df9dcffafdd2484e04f5c3ec8))

## [4.2.0](https://github.com/yeskiy/rustwasm-loader/compare/v4.1.0...v4.2.0) (2026-06-28)


### Features

* support the Next.js Edge runtime for .rs imports ([9d271e1](https://github.com/yeskiy/rustwasm-loader/commit/9d271e14b3066ea009cc2b91d3cb084f530a9afa))

## [4.1.0](https://github.com/yeskiy/rustwasm-loader/compare/v4.0.0...v4.1.0) (2026-06-28)


### Features

* **electron:** support Electron targets and add an example ([73398d1](https://github.com/yeskiy/rustwasm-loader/commit/73398d1bbf1128e86b11718b345c3ce760d1eb9b))


### Bug Fixes

* **loader:** serialize wasm-pack builds to avoid cargo cache contention ([52df4fc](https://github.com/yeskiy/rustwasm-loader/commit/52df4fc6b45df4aaff3462d1966dcb1f5ca90dac))

## [4.0.0](https://github.com/yeskiy/rustwasm-loader/compare/v3.4.0...v4.0.0) (2026-06-23)


### ⚠ BREAKING CHANGES

* **deps:** building Rust sources now requires Rust >= 1.88 (wasm-pack 0.15).
* **deps:** drops support for Node 18 and 20; the minimum is now Node 22.22.2.

* **deps:** bump toml, json2toml, which, and ncu to latest majors ([bf785f9](https://github.com/yeskiy/rustwasm-loader/commit/bf785f9d2ce05b406e771b73ede46d41a07ed02f))
* **deps:** upgrade wasm-pack to 0.15 and raise the rust floor ([81c3232](https://github.com/yeskiy/rustwasm-loader/commit/81c3232406171e9b34c1184d951c0eeb8171e858))


### Features

* **engine:** add option-driven target and import-based wasm delivery ([995a8cd](https://github.com/yeskiy/rustwasm-loader/commit/995a8cd36698a2629f2f77e6d0b4e1cceb953f65))
* **esbuild:** add a first-class esbuild plugin ([60d6529](https://github.com/yeskiy/rustwasm-loader/commit/60d6529806a3f9b95b4a011075bd3772933afd17))
* **next:** add Next.js support via a withRustWasm config helper ([a72cc58](https://github.com/yeskiy/rustwasm-loader/commit/a72cc58c531b164b2753a1e49479430765eaa815))
* **next:** support Turbopack via turbopack.rules ([44bca77](https://github.com/yeskiy/rustwasm-loader/commit/44bca77f7bb68702d24cef3fdbd6f03d0acfed9f))
* **rollup:** add a Rollup plugin ([26977ec](https://github.com/yeskiy/rustwasm-loader/commit/26977ec494c75912ab6818bd1f9e61847709e68b))
* **rspack:** support Rspack via the webpack loader ([ee38991](https://github.com/yeskiy/rustwasm-loader/commit/ee38991c3f6241a43d2ce37a4a6c009e66845c63))
* **vite:** add a Vite plugin with automatic SSR and client output ([82a1759](https://github.com/yeskiy/rustwasm-loader/commit/82a17593808f3b59ebac24bf540fa3192ff5cf17))


### Bug Fixes

* clear the SonarCloud quality gate on main ([51f9b92](https://github.com/yeskiy/rustwasm-loader/commit/51f9b927b0b942a0317ca9dc2cda7b98d5d3d58e))
* **loader:** isolate concurrent same-source builds per target ([d5396f7](https://github.com/yeskiy/rustwasm-loader/commit/d5396f7ab63e04fcf7ad34a56cdaeae8604c4f4c))
* **rspack:** compute publicPath only for the web target ([d0b400c](https://github.com/yeskiy/rustwasm-loader/commit/d0b400cfadb751fe9d8d5e4d45ce52e0103757c4))
* **vite:** emit a working client build via __wbg_init ([b2aa0e1](https://github.com/yeskiy/rustwasm-loader/commit/b2aa0e1d465b1b829d8e2933e1f0386551becfe6))

## [3.4.0](https://github.com/yeskiy/rustwasm-loader/compare/v3.3.2...v3.4.0) (2026-06-22)

## [3.3.2](https://github.com/yeskiy/rustwasm-loader/compare/v3.3.1...v3.3.2) (2025-12-14)


### Bug Fixes

* **docs:** correct example links in the documentation ([62d96c0](https://github.com/yeskiy/rustwasm-loader/commit/62d96c0ca51bad66908a2b85b617728fe0dab12b))

## [3.3.1](https://github.com/yeskiy/rustwasm-loader/compare/v3.3.0...v3.3.1) (2025-07-11)


### Bug Fixes

* **docs:** simplify installation guide and update Node.js version in workflow ([9bf787a](https://github.com/yeskiy/rustwasm-loader/commit/9bf787a53a0e6bc2de5745b07d48c5baa2b33320))

## [3.3.0](https://github.com/yeskiy/rustwasm-loader/compare/v3.2.0...v3.3.0) (2025-07-11)


### Features

* **ci:** reintroduce and enhance CI workflow with multiple environments ([fabb08b](https://github.com/yeskiy/rustwasm-loader/commit/fabb08bf79a3f48691a5739b756c116414f4515f))
* **docs:** add API reference and examples for rust-wasmpack-loader ([90f70b4](https://github.com/yeskiy/rustwasm-loader/commit/90f70b4ef95da35e3367aea04977f4240f233d3b))
* **docs:** add dedicated workflow for documentation deployment ([84fe184](https://github.com/yeskiy/rustwasm-loader/commit/84fe184f270a7def13d63cb16d82fae2ed52e822))
* **docs:** update links to use absolute URLs for better accessibility ([ba901dc](https://github.com/yeskiy/rustwasm-loader/commit/ba901dc2839dd1757f280247b44f54387063f704))
* **docs:** update navigation links and enhance workflow permissions ([b6c906c](https://github.com/yeskiy/rustwasm-loader/commit/b6c906cdd76541a2b00771b03f9b18bdb22c399b))
* **docs:** update navigation links and enhance workflow permissions ([e514157](https://github.com/yeskiy/rustwasm-loader/commit/e5141579c0beb179beebdde153da7881751ce142))
* **docs:** update navigation links and enhance workflow permissions ([b01f43a](https://github.com/yeskiy/rustwasm-loader/commit/b01f43a609337f3fc1b232f64ac7e307ba709cad))
* **docs:** update navigation links and enhance workflow permissions ([25c3ae4](https://github.com/yeskiy/rustwasm-loader/commit/25c3ae4287fc81efff3b01e34a446e19a68d4af3))
* **docs:** update navigation links and enhance workflow permissions ([5cb3e3c](https://github.com/yeskiy/rustwasm-loader/commit/5cb3e3c123fdbf6676f471b098c0d99b2bc2ac36))
* **docs:** update Node.js version and fix build command in workflow ([6d8376e](https://github.com/yeskiy/rustwasm-loader/commit/6d8376e16be1a65f6cf56cf41cec41038438e861))
* **docs:** update workflow for GitHub Pages deployment ([6213ee5](https://github.com/yeskiy/rustwasm-loader/commit/6213ee5b9df6a0289583876035cd0125e24e38b2))
* **workspace:** disable fail-fast in CI matrix and update README ([85c77fa](https://github.com/yeskiy/rustwasm-loader/commit/85c77fa42513777be24a0d8a87d211b3801e3489))
* **workspace:** expand CI matrix and update dependencies ([e7ff185](https://github.com/yeskiy/rustwasm-loader/commit/e7ff1856f3edbe5b1a12eaa09f93ef9c4a2ead2f))

## [3.2.0](https://github.com/yeskiy/rustwasm-loader/compare/v3.1.3...v3.2.0) (2025-03-04)


### Features

* **workspace:** update dependencies and upgrade eslint config, provide some tests. ([#12](https://github.com/yeskiy/rustwasm-loader/issues/12)) ([7166d42](https://github.com/yeskiy/rustwasm-loader/commit/7166d429ed2f3d0d68c7bfbb3c3176763e1356ef))

## [3.1.3](https://github.com/yeskiy/rustwasm-loader/compare/v3.1.2...v3.1.3) (2024-11-05)


### Bug Fixes

* **utils:** correct path parsing logic in `findNearestCargo.util.js` ([f8385b7](https://github.com/yeskiy/rustwasm-loader/commit/f8385b72f58fa3cb3bb4c362bb12ddbec2dded40))

## [3.1.2](https://github.com/yeskiy/rustwasm-loader/compare/v3.1.1...v3.1.2) (2024-11-05)


### Bug Fixes

* **utils:** adjust path handling in `findNearestCargo.util.js` ([03974ca](https://github.com/yeskiy/rustwasm-loader/commit/03974ca4cfc383e1b3046907bf1fa9e62b111778))

## [3.1.1](https://github.com/yeskiy/rustwasm-loader/compare/v3.1.0...v3.1.1) (2024-10-31)


### Bug Fixes

* **dependencies:** update `wasm-pack` to version `^0.13.1` and clean up redundant dependencies in `package-lock.json` ([10b0004](https://github.com/yeskiy/rustwasm-loader/commit/10b000467cafe1dcac4f7fbba510d6edd17fb129))

## [3.1.0](https://github.com/yeskiy/rustwasm-loader/compare/v3.0.2...v3.1.0) (2024-10-29)


### Features

* **loader:** add Bun support and update dependencies ([75b287e](https://github.com/yeskiy/rustwasm-loader/commit/75b287e7d70cbd3c5e85b2840e3b30c7f926adea))

### [3.0.2](https://github.com/yeskiy/rustwasm-loader/compare/v3.0.1...v3.0.2) (2024-01-31)


### Bug Fixes

* add release commands ([e585cf0](https://github.com/yeskiy/rustwasm-loader/commit/e585cf09573314b348da6a24d2fe1ed7950284dc))

### [3.0.1](https://github.com/yeskiy/rustwasm-loader/compare/v3.0.0...v3.0.1) (2024-01-31)


### Bug Fixes

* Upgrade dependencies; Update LICENSE year ([7a4aa1c](https://github.com/yeskiy/rustwasm-loader/commit/7a4aa1cb9b2a2664a381c6e2df9290d2b6502fad))

## [3.0.0](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.6...v3.0.0) (2023-11-20)


### ⚠ BREAKING CHANGES

* Drop `Node.js v16` support. Upgrade dependencies. Upgrade `LICENSE` year.

### Features

* Drop `Node.js v16` support. Upgrade dependencies. Upgrade `LICENSE` year. ([cd95c46](https://github.com/yeskiy/rustwasm-loader/commit/cd95c46eecb9b2355643ee70384e85da1fa8bf88))

### [2.3.6](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.5...v2.3.6) (2023-07-13)


### Bug Fixes

* 3rd Upgrade package content ([6c59c87](https://github.com/yeskiy/rustwasm-loader/commit/6c59c87cff0a49649b9eec85a63d3a1d3202f35b))

### [2.3.5](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.4...v2.3.5) (2023-07-13)


### Bug Fixes

* Another Upgrade package content ([39029c2](https://github.com/yeskiy/rustwasm-loader/commit/39029c298d8ff13e97e258e2c5ae335d0e239d9d))

### [2.3.4](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.3...v2.3.4) (2023-07-13)


### Bug Fixes

* Upgrade package content ([44a4771](https://github.com/yeskiy/rustwasm-loader/commit/44a4771883b825ec4cf8a64c67f775e8a18d8775))

### [2.3.3](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.2...v2.3.3) (2023-07-13)


### Bug Fixes

* Upgrade dependency versions. Upgrade `wasm-pack` to `0.12.1` ([35df276](https://github.com/yeskiy/rustwasm-loader/commit/35df2768329ae607064a55c5043ec7c194b12b64))

### [2.3.2](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.1...v2.3.2) (2023-05-27)


### Bug Fixes

* Upgrade dependency versions. Upgrade `wasm-pack` ([bfc9fdf](https://github.com/yeskiy/rustwasm-loader/commit/bfc9fdf3d6edd579831e5ba90fe73aa726d4ff18))

### [2.3.1](https://github.com/yeskiy/rustwasm-loader/compare/v2.3.0...v2.3.1) (2023-04-23)


### Bug Fixes

* Upgrade dependency versions ([6d01e7e](https://github.com/yeskiy/rustwasm-loader/commit/6d01e7ed1aaa7de9a197abf6aa9911effbae86dd))

## [2.3.0](https://github.com/yeskiy/rustwasm-loader/compare/v2.2.1...v2.3.0) (2023-03-26)


### Features

* Update `wasm-pack` to `0.11.0`. Upgrade dependency versions ([52e73d0](https://github.com/yeskiy/rustwasm-loader/commit/52e73d01f02b298088775a9dcdaf1a760259201d))

### [2.2.1](https://github.com/yeskiy/rustwasm-loader/compare/v2.2.0...v2.2.1) (2023-03-14)


### Bug Fixes

* Upgrade dependency versions ([a6d8f2b](https://github.com/yeskiy/rustwasm-loader/commit/a6d8f2b7554c93a440a3d6cc85a339801870533c))
* Upgrade dependency versions ([6edb792](https://github.com/yeskiy/rustwasm-loader/commit/6edb792df2f526503a477b756a2774ff27755041))

## [2.2.0](https://github.com/yeskiy/rustwasm-loader/compare/v2.1.1...v2.2.0) (2023-01-13)


### Features

* Upgrade dependency versions ([135ddb6](https://github.com/yeskiy/rustwasm-loader/commit/135ddb678a1e4923d6f19f3c448ac81d4e60e942))

### [2.1.1](https://github.com/yeskiy/rustwasm-loader/compare/v2.1.0...v2.1.1) (2022-11-30)


### Bug Fixes

* Update path to file, when `data.lib` set ([78ca1aa](https://github.com/yeskiy/rustwasm-loader/commit/78ca1aabba88b92ab972edd222bee373caebfbea))

## [2.1.0](https://github.com/yeskiy/rustwasm-loader/compare/v2.0.0...v2.1.0) (2022-10-12)


### Features

* Add logLevel option ([51bab71](https://github.com/yeskiy/rustwasm-loader/commit/51bab712d8023ad7e6b174fdb6c273231acc3f87))

## [2.0.0](https://github.com/yeskiy/rustwasm-loader/compare/v1.1.1...v2.0.0) (2022-09-29)


### ⚠ BREAKING CHANGES

* Make able to work with `web` target

### Features

* Make able to work with `web` target ([138d752](https://github.com/yeskiy/rustwasm-loader/commit/138d752a56733aecde1514b3cf56c4b3226ab4ba))

### [1.1.1](https://github.com/yeskiy/rustwasm-loader/compare/v1.0.3...v1.1.1) (2022-09-15)

### [1.0.3](https://github.com/yeskiy/rustwasm-loader/compare/v1.0.2...v1.0.3) (2022-09-15)

### [1.0.2](https://github.com/yeskiy/rustwasm-loader/compare/v1.0.1...v1.0.2) (2022-08-29)

### [1.0.1](https://github.com/yeskiy/rustwasm-loader/compare/v1.0.0...v1.0.1) (2022-08-17)

### 0.0.2 (2022-07-26)
