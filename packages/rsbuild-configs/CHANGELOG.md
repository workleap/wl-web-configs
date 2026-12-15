# @workleap/rsbuild-configs

## 5.1.7

### Patch Changes

- [#552](https://github.com/workleap/wl-web-configs/pull/552) [`e845bb8`](https://github.com/workleap/wl-web-configs/commit/e845bb8ef3b4310a0a4d4ad099ca0e9c15998fda) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.6

### Patch Changes

- [#550](https://github.com/workleap/wl-web-configs/pull/550) [`b26b715`](https://github.com/workleap/wl-web-configs/commit/b26b71530626772ad172ef23c56335ee2ce7ea43) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.5

### Patch Changes

- [#547](https://github.com/workleap/wl-web-configs/pull/547) [`4640785`](https://github.com/workleap/wl-web-configs/commit/4640785e90284186dfe12408792034f49a02816e) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.4

### Patch Changes

- [#542](https://github.com/workleap/wl-web-configs/pull/542) [`dc82740`](https://github.com/workleap/wl-web-configs/commit/dc8274023bf45cd6d02fce8cc691f0a0ad9a034b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.3

### Patch Changes

- [#539](https://github.com/workleap/wl-web-configs/pull/539) [`ab1c608`](https://github.com/workleap/wl-web-configs/commit/ab1c608b574680155ecbf8f564b989b145d25a99) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.2

### Patch Changes

- [#525](https://github.com/workleap/wl-web-configs/pull/525) [`e4fd08c`](https://github.com/workleap/wl-web-configs/commit/e4fd08ce60e64531e716540a1ec137f439084664) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Raised the minimum versions of the peer dependencies to the latest patch releases:
  
  - `@workleap/rsbuild-configs`: `@rsbuild/core` `^2.3.1` and `@rspack/core` `^2.3.1`.
  - `@workleap/rslib-configs`: `@rslib/core` `^1.0.6`.
  - `@workleap/swc-configs` and `@workleap/webpack-configs`: `@swc/core` `^1.16.22` and `@swc/helpers` `^0.5.24`.

## 5.1.1

### Patch Changes

- [#498](https://github.com/workleap/wl-web-configs/pull/498) [`30458b2`](https://github.com/workleap/wl-web-configs/commit/30458b2f164efd6646c8dcb0366e617e34bce323) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 5.1.0

### Minor Changes

- [#488](https://github.com/workleap/wl-web-configs/pull/488) [`0f5290d`](https://github.com/workleap/wl-web-configs/commit/0f5290d4013703b8392158bd0ec8ebf7c014b402) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Ship an agent skill inside the package. With pnpm `>=12.11`, approve it with `pnpm approve` to have it linked into your agent skills folders (e.g. `.claude/skills`).

## 5.0.0

### Major Changes

- [#485](https://github.com/workleap/wl-web-configs/pull/485) [`2d1b0c2`](https://github.com/workleap/wl-web-configs/commit/2d1b0c222ed03e4b0168e1ea206d804651a0d2e3) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.
  
  - `@workleap/rslib-configs` now requires `@rslib/core` `^1.0.3` as a peer dependency.
  - `@workleap/tsup-configs` now requires `tsup` `^9.0.0` as a peer dependency.
  - `@workleap/rsbuild-configs` now uses `@rsbuild/plugin-basic-ssl` 2.x. When customizing HTTPS with `https: (defaults) => ({ ... })`, the `selfsignedOptions.days` option has been removed; use `selfsignedOptions.notAfterDate` instead. Self-signed certificates are now cached in `node_modules/.cache/basic-ssl`, so a new certificate is generated (and must be trusted again) on first run after upgrading.

## 4.1.2

### Patch Changes

- [#469](https://github.com/workleap/wl-web-configs/pull/469) [`d52b6d7`](https://github.com/workleap/wl-web-configs/commit/d52b6d7bd0455eb902296e7a07dbbbf3d636331f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 4.1.1

### Patch Changes

- [#449](https://github.com/workleap/wl-web-configs/pull/449) [`33582c1`](https://github.com/workleap/wl-web-configs/commit/33582c1c96ae8dc4c01afa3893219b4755435028) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 4.1.0

### Minor Changes

- [#430](https://github.com/workleap/wl-web-configs/pull/430) [`0243027`](https://github.com/workleap/wl-web-configs/commit/02430272d8e9eb714b9c0b3a7e68fec91c750c6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Add new options aligned with [Rsbuild 2.0](https://rsbuild.rs/blog/v2-0):
  - New `polyfill` option on `defineBuildConfig`. Defaults to `"usage"`. `core-js` is now declared as a direct dependency of `@workleap/rsbuild-configs` to preserve out-of-the-box polyfill support after Rsbuild 2.0 stopped installing it by default.
  - New `splitChunks` option on `defineBuildConfig`. Defaults to `{ preset: "per-package", chunks: "all" }`, replacing the deprecated `performance.chunkSplit`. Each npm package is now emitted in its own chunk for better long-term caching.
  - New `setup` option on `defineDevConfig`, exposing Rsbuild's `server.setup` hook.

  Internal refactor of `getOptimizationConfig` to use Rsbuild's `output.minify` shape. The user-facing `optimize` and `minify` options behave identically.

  A new [Migrate to v2.0](https://workleap.github.io/wl-web-configs/rsbuild/migrate-to-v2/) page is available in the documentation.

### Patch Changes

- [#430](https://github.com/workleap/wl-web-configs/pull/430) [`0243027`](https://github.com/workleap/wl-web-configs/commit/02430272d8e9eb714b9c0b3a7e68fec91c750c6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - (Should have been 4.0.0 my bad) - Update the package configurations and API to match the new Rsbuild 2.0 features / improvements / deprecation.

## 4.0.0

### Major Changes

- [#425](https://github.com/workleap/wl-web-configs/pull/425) [`8de3e5a`](https://github.com/workleap/wl-web-configs/commit/8de3e5a26effe1f00cb905b4be5a24a961f50c5b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions. Migrated `@workleap/rsbuild-configs` to `@rsbuild/core` 2.x, `@rspack/core` 2.x, and `@rsbuild/plugin-react` 2.x — `removeAvailableModules` was removed from the rspack `Optimization` type and `reactRefreshOptions.overlay` was removed from the react plugin (overlay is now controlled solely via `dev.client.overlay`).

## 3.2.7

### Patch Changes

- [#420](https://github.com/workleap/wl-web-configs/pull/420) [`a0f5806`](https://github.com/workleap/wl-web-configs/commit/a0f58067a91bea18d1e8c5d3dc024a94d5d9a071) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated the dev config interface to accept options for the basic SSL plugin through the `https` option.

## 3.2.6

### Patch Changes

- [#414](https://github.com/workleap/wl-web-configs/pull/414) [`1113edf`](https://github.com/workleap/wl-web-configs/commit/1113edfcea611bdb29575b2ec18d742dd891fa72) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Update dependencies

## 3.2.5

### Patch Changes

- [#412](https://github.com/workleap/wl-web-configs/pull/412) [`fef3df8`](https://github.com/workleap/wl-web-configs/commit/fef3df84e5146a88f126d5aee4a62e44a612845b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.2.4

### Patch Changes

- [#405](https://github.com/workleap/wl-web-configs/pull/405) [`4f089fa`](https://github.com/workleap/wl-web-configs/commit/4f089faef6e643c344c9ba2c2b871489155f224f) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.2.3

### Patch Changes

- [#397](https://github.com/workleap/wl-web-configs/pull/397) [`6e759d1`](https://github.com/workleap/wl-web-configs/commit/6e759d1101a4e7c58d0469375d239c891969806b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.2.2

### Patch Changes

- [#378](https://github.com/workleap/wl-web-configs/pull/378) [`6353d7a`](https://github.com/workleap/wl-web-configs/commit/6353d7a6a27d1ab5ae45e9881126716744bfd826) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 3.2.1

### Patch Changes

- [#365](https://github.com/workleap/wl-web-configs/pull/365) [`613960a`](https://github.com/workleap/wl-web-configs/commit/613960a979c64bcb782552a31a30edc3611faa6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies

## 3.2.0

### Minor Changes

- [#343](https://github.com/workleap/wl-web-configs/pull/343) [`de86c49`](https://github.com/workleap/wl-web-configs/commit/de86c499bef3d361bd7623256ecde86ebd39e1ff) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated the Storybook config to disable module concatenation until the Rspack stats feature is fixed. It was preventing Chromatic's Turbosnap from working properly in a monorepo setup. Also bumped the dependencies.

## 3.1.5

### Patch Changes

- [#339](https://github.com/workleap/wl-web-configs/pull/339) [`4a85b91`](https://github.com/workleap/wl-web-configs/commit/4a85b9105a02f3fdad19beae1792a5cd096a2e47) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependency versions.

## 3.1.4

### Patch Changes

- [#302](https://github.com/workleap/wl-web-configs/pull/302) [`a0c552f`](https://github.com/workleap/wl-web-configs/commit/a0c552fb26428fe854077351b78fe6dbe393b140) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Bump release to test OIDC deployment

## 3.1.3

### Patch Changes

- [#300](https://github.com/workleap/wl-web-configs/pull/300) [`95ba69a`](https://github.com/workleap/wl-web-configs/commit/95ba69af8f342cfd5a69c4dd067b851f7a4817c3) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixing deployment of previous version.

## 3.1.2

### Patch Changes

- [#298](https://github.com/workleap/wl-web-configs/pull/298) [`ec6e2bb`](https://github.com/workleap/wl-web-configs/commit/ec6e2bba95dcedad667afae6ba99ed7d6ce27a6c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 3.1.1

### Patch Changes

- [#295](https://github.com/workleap/wl-web-configs/pull/295) [`0751463`](https://github.com/workleap/wl-web-configs/commit/075146304e97eeeb0866032e2c467e5c65823b27) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Latest version of rsbuild set "lazyCompilation" to true by default which breaks Storybook dev server. This version force "lazyCompilation" to false by default.

## 3.1.0

### Minor Changes

- [#290](https://github.com/workleap/wl-web-configs/pull/290) [`8f0a5a0`](https://github.com/workleap/wl-web-configs/commit/8f0a5a03f8c1a55f22c41b1850d7d20a036b259d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 3.0.2

### Patch Changes

- [#265](https://github.com/workleap/wl-web-configs/pull/265) [`de41d48`](https://github.com/workleap/wl-web-configs/commit/de41d48452860a28ab15fa8537c0df33edc4133a) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped peer dependencies.

## 3.0.1

### Patch Changes

- [#263](https://github.com/workleap/wl-web-configs/pull/263) [`4a3a5dc`](https://github.com/workleap/wl-web-configs/commit/4a3a5dc47cf8eb129b9c220b6cbaa865567aa8b7) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 3.0.0

### Major Changes

- [#258](https://github.com/workleap/wl-web-configs/pull/258) [`c562227`](https://github.com/workleap/wl-web-configs/commit/c562227c82d2b87a86fc6141d5eb18f9ece97fca) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Production bundle filenames now includes an hash.

## 2.0.1

### Patch Changes

- [#254](https://github.com/workleap/wl-web-configs/pull/254) [`b3a6ddf`](https://github.com/workleap/wl-web-configs/commit/b3a6ddfcb60e0f5d43b44f971601220ad17249ab) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Change rsbuild dev config default `assetPrefix` value to `/`.

## 2.0.0

### Major Changes

- [#252](https://github.com/workleap/wl-web-configs/pull/252) [`a4fa212`](https://github.com/workleap/wl-web-configs/commit/a4fa2122dbfd9e746abaf9d16212a9832b05580f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - The default `assetPrefix` of the build config is now `/`.

## 1.1.2

### Patch Changes

- [#244](https://github.com/workleap/wl-web-configs/pull/244) [`038d794`](https://github.com/workleap/wl-web-configs/commit/038d794458289e344502a56fd563c71e8d6dd0f8) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies

## 1.1.1

### Patch Changes

- [#242](https://github.com/workleap/wl-web-configs/pull/242) [`e165cb4`](https://github.com/workleap/wl-web-configs/commit/e165cb447e699e19f06d41532216e36c09d7b945) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.1.0

### Minor Changes

- [#234](https://github.com/workleap/wl-web-configs/pull/234) [`ad94f27`](https://github.com/workleap/wl-web-configs/commit/ad94f2714d520af580f01dab3dc02b31b5857673) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added a new `writeToDisk` predefined option for the dev config.

## 1.0.2

### Patch Changes

- [#230](https://github.com/workleap/wl-web-configs/pull/230) [`0a4279c`](https://github.com/workleap/wl-web-configs/commit/0a4279c40b7c2ea76c7e1884a8e2fd744ca9b7c1) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Packages now includes the source codes and sourcemap.

## 1.0.1

### Patch Changes

- [#221](https://github.com/workleap/wl-web-configs/pull/221) [`73204ed`](https://github.com/workleap/wl-web-configs/commit/73204eda439ba06f49f24db784f1834dade74b36) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Export transformer typings for Rsbuild configs.

## 1.0.0

### Major Changes

- [#219](https://github.com/workleap/wl-web-configs/pull/219) [`c48e34f`](https://github.com/workleap/wl-web-configs/commit/c48e34f6cdb562fede7fc59b15fd5deba2de8b8d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - The previous deployment should have been version 1.0.0 instead of 0.0.1.
