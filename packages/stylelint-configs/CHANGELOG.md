# @workleap/stylelint-config

## 3.0.3

### Patch Changes

- [#552](https://github.com/workleap/wl-web-configs/pull/552) [`e845bb8`](https://github.com/workleap/wl-web-configs/commit/e845bb8ef3b4310a0a4d4ad099ca0e9c15998fda) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.0.2

### Patch Changes

- [#547](https://github.com/workleap/wl-web-configs/pull/547) [`4640785`](https://github.com/workleap/wl-web-configs/commit/4640785e90284186dfe12408792034f49a02816e) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.0.1

### Patch Changes

- [#542](https://github.com/workleap/wl-web-configs/pull/542) [`dc82740`](https://github.com/workleap/wl-web-configs/commit/dc8274023bf45cd6d02fce8cc691f0a0ad9a034b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 3.0.0

### Major Changes

- [#520](https://github.com/workleap/wl-web-configs/pull/520) [`01c399d`](https://github.com/workleap/wl-web-configs/commit/01c399dcf83141cbc5ff9fe392fa30917dc9dac2) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Support Stylelint 18 and drop support for Stylelint 16.
  
  - The `stylelint` peer dependency is now `^18.0.0`, and `stylelint-config-standard` is updated from `^39.0.1` to `^41.0.0`.
  - Stylelint 18 requires Node.js `^22.22.2`, `^24.15.0` or `>=26.0.0`.
  - The `declaration-block-single-line-max-declarations` rule was removed from the config because Stylelint 18 removed it. Prettier still puts each declaration on its own line.
  - `stylelint-config-recommended` 19, which `stylelint-config-standard` 41 extends, adds the `at-charset-rule-no-invalid`, `selector-no-deprecated`, `selector-no-invalid`, `selector-no-unmatchable` and `value-no-invalid` rules. They report warnings, so projects that run Stylelint with `--max-warnings=0` may need to fix new problems.
  - Stylelint 18 no longer resolves `extends` and `plugins` paths written without a file extension (e.g. `./my-config` instead of `./my-config.js`), nor packages installed in the global `node_modules` directory.
  - The package is now ESM and built with Rslib, and it ships TypeScript declarations. `extends: "@workleap/stylelint-configs"` works as before, from JSON, CommonJS and ESM configs. A CommonJS file that calls `require("@workleap/stylelint-configs")` directly now gets the module namespace, so it must read `.default` to get the config.
  - If you call Stylelint from code, note that Stylelint 17 removed its CommonJS Node.js API. Running the CLI or extending the config isn't affected.
  
  To upgrade, install `stylelint@^18.0.0` alongside the new version of `@workleap/stylelint-configs`, and remove `declaration-block-single-line-max-declarations` from your own `.stylelintrc.json` if you configured it there. See the [Stylelint 17](https://stylelint.io/migration-guide/to-17) and [Stylelint 18](https://stylelint.io/migration-guide/to-18) migration guides.

## 2.2.1

### Patch Changes

- [#514](https://github.com/workleap/wl-web-configs/pull/514) [`e7c0b6a`](https://github.com/workleap/wl-web-configs/commit/e7c0b6aea7c3d29498a8d270d370ef0396137174) Thanks [@patricklafrance](https://github.com/patricklafrance)! - The bundled agent skill now sets up a CSS-scoped `.prettierrc.json5` instead of the `.prettierignore` that broke oxfmt and hid CSS files in subfolders from Prettier.

## 2.2.0

### Minor Changes

- [#488](https://github.com/workleap/wl-web-configs/pull/488) [`0f5290d`](https://github.com/workleap/wl-web-configs/commit/0f5290d4013703b8392158bd0ec8ebf7c014b402) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Ship an agent skill inside the package. With pnpm `>=12.11`, approve it with `pnpm approve` to have it linked into your agent skills folders (e.g. `.claude/skills`).

## 2.1.13

### Patch Changes

- [#485](https://github.com/workleap/wl-web-configs/pull/485) [`2d1b0c2`](https://github.com/workleap/wl-web-configs/commit/2d1b0c222ed03e4b0168e1ea206d804651a0d2e3) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.
  
  - `@workleap/rslib-configs` now requires `@rslib/core` `^1.0.3` as a peer dependency.
  - `@workleap/tsup-configs` now requires `tsup` `^9.0.0` as a peer dependency.
  - `@workleap/rsbuild-configs` now uses `@rsbuild/plugin-basic-ssl` 2.x. When customizing HTTPS with `https: (defaults) => ({ ... })`, the `selfsignedOptions.days` option has been removed; use `selfsignedOptions.notAfterDate` instead. Self-signed certificates are now cached in `node_modules/.cache/basic-ssl`, so a new certificate is generated (and must be trusted again) on first run after upgrading.

## 2.1.12

### Patch Changes

- [#469](https://github.com/workleap/wl-web-configs/pull/469) [`d52b6d7`](https://github.com/workleap/wl-web-configs/commit/d52b6d7bd0455eb902296e7a07dbbbf3d636331f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 2.1.11

### Patch Changes

- [#449](https://github.com/workleap/wl-web-configs/pull/449) [`33582c1`](https://github.com/workleap/wl-web-configs/commit/33582c1c96ae8dc4c01afa3893219b4755435028) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 2.1.10

### Patch Changes

- [#425](https://github.com/workleap/wl-web-configs/pull/425) [`8de3e5a`](https://github.com/workleap/wl-web-configs/commit/8de3e5a26effe1f00cb905b4be5a24a961f50c5b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions. Migrated `@workleap/rsbuild-configs` to `@rsbuild/core` 2.x, `@rspack/core` 2.x, and `@rsbuild/plugin-react` 2.x — `removeAvailableModules` was removed from the rspack `Optimization` type and `reactRefreshOptions.overlay` was removed from the react plugin (overlay is now controlled solely via `dev.client.overlay`).

## 2.1.9

### Patch Changes

- [#414](https://github.com/workleap/wl-web-configs/pull/414) [`1113edf`](https://github.com/workleap/wl-web-configs/commit/1113edfcea611bdb29575b2ec18d742dd891fa72) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Update dependencies

## 2.1.8

### Patch Changes

- [#378](https://github.com/workleap/wl-web-configs/pull/378) [`6353d7a`](https://github.com/workleap/wl-web-configs/commit/6353d7a6a27d1ab5ae45e9881126716744bfd826) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 2.1.7

### Patch Changes

- [#365](https://github.com/workleap/wl-web-configs/pull/365) [`613960a`](https://github.com/workleap/wl-web-configs/commit/613960a979c64bcb782552a31a30edc3611faa6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies

## 2.1.6

### Patch Changes

- [#352](https://github.com/workleap/wl-web-configs/pull/352) [`4ac8196`](https://github.com/workleap/wl-web-configs/commit/4ac8196a596587d93aa44a6d9c826872fc801cc1) Thanks [@PatrickDeVries](https://github.com/PatrickDeVries)! - Allow the use of dynamic viewport units

## 2.1.5

### Patch Changes

- [#343](https://github.com/workleap/wl-web-configs/pull/343) [`de86c49`](https://github.com/workleap/wl-web-configs/commit/de86c499bef3d361bd7623256ecde86ebd39e1ff) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 2.1.4

### Patch Changes

- [#339](https://github.com/workleap/wl-web-configs/pull/339) [`4a85b91`](https://github.com/workleap/wl-web-configs/commit/4a85b9105a02f3fdad19beae1792a5cd096a2e47) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependency versions.

## 2.1.3

### Patch Changes

- [#302](https://github.com/workleap/wl-web-configs/pull/302) [`a0c552f`](https://github.com/workleap/wl-web-configs/commit/a0c552fb26428fe854077351b78fe6dbe393b140) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Bump release to test OIDC deployment

## 2.1.2

### Patch Changes

- [#300](https://github.com/workleap/wl-web-configs/pull/300) [`95ba69a`](https://github.com/workleap/wl-web-configs/commit/95ba69af8f342cfd5a69c4dd067b851f7a4817c3) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixing deployment of previous version.

## 2.1.1

### Patch Changes

- [#298](https://github.com/workleap/wl-web-configs/pull/298) [`ec6e2bb`](https://github.com/workleap/wl-web-configs/commit/ec6e2bba95dcedad667afae6ba99ed7d6ce27a6c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.1.0

### Minor Changes

- [#290](https://github.com/workleap/wl-web-configs/pull/290) [`8f0a5a0`](https://github.com/workleap/wl-web-configs/commit/8f0a5a03f8c1a55f22c41b1850d7d20a036b259d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.0.7

### Patch Changes

- [#265](https://github.com/workleap/wl-web-configs/pull/265) [`de41d48`](https://github.com/workleap/wl-web-configs/commit/de41d48452860a28ab15fa8537c0df33edc4133a) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped peer dependencies.

## 2.0.6

### Patch Changes

- [#263](https://github.com/workleap/wl-web-configs/pull/263) [`4a3a5dc`](https://github.com/workleap/wl-web-configs/commit/4a3a5dc47cf8eb129b9c220b6cbaa865567aa8b7) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.0.5

### Patch Changes

- [#244](https://github.com/workleap/wl-web-configs/pull/244) [`038d794`](https://github.com/workleap/wl-web-configs/commit/038d794458289e344502a56fd563c71e8d6dd0f8) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies

## 2.0.4

### Patch Changes

- [#230](https://github.com/workleap/wl-web-configs/pull/230) [`0a4279c`](https://github.com/workleap/wl-web-configs/commit/0a4279c40b7c2ea76c7e1884a8e2fd744ca9b7c1) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Packages now includes the source codes and sourcemap.

## 2.0.3

### Patch Changes

- [#186](https://github.com/workleap/wl-web-configs/pull/186) [`997054e`](https://github.com/workleap/wl-web-configs/commit/997054eb66118e5897ce686a446d98ac7ea6abd6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Loosen the dependencies version.

## 2.0.2

### Patch Changes

- [#179](https://github.com/workleap/wl-web-configs/pull/179) [`61d3721`](https://github.com/workleap/wl-web-configs/commit/61d37216198083ba78cd4b1480e38c8d772a6119) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.0.1

### Patch Changes

- [#177](https://github.com/workleap/wl-web-configs/pull/177) [`8936ce6`](https://github.com/workleap/wl-web-configs/commit/8936ce677cad205caba2f13a71f5c9208f1dd5e6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated packages dependencies.

## 2.0.0

### Major Changes

- [#98](https://github.com/workleap/wl-web-configs/pull/98) [`56ca32e`](https://github.com/workleap/wl-web-configs/commit/56ca32ee3194c51210aacc5189f3ebbec5a4a7b6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - New start, every package has a major version bump

## 1.2.3

### Patch Changes

- [#92](https://github.com/workleap/wl-web-configs/pull/92) [`66e8f10`](https://github.com/workleap/wl-web-configs/commit/66e8f1033a987523c65fe9e61f53dac6d2e38777) Thanks [@ofrogon](https://github.com/ofrogon)! - Migrate project from GitHub organization

## 1.2.2

### Patch Changes

- [#85](https://github.com/workleap/wl-web-configs/pull/85) [`bad2df7`](https://github.com/workleap/wl-web-configs/commit/bad2df75593fb70d431d73bdced653b157c50caa) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated TSUP configuration and added a new SWC config package

## 1.2.1

### Patch Changes

- [#74](https://github.com/workleap/wl-web-configs/pull/74) [`43c9eb1`](https://github.com/workleap/wl-web-configs/commit/43c9eb11e61896855666c44beb0e711c82a560a3) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Updated installation documentation

## 1.2.0

### Minor Changes

- [#25](https://github.com/workleap/wl-web-configs/pull/25) [`26447ac`](https://github.com/workleap/wl-web-configs/commit/26447acc2cb2dca69667e171ab37bca330ecfde5) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Update to repository setups:
  - feat: #19 clean, test and lint:types scripts shouldn't be delegated to packages
  - chore: #18 clean script != reset script
  - feat: #17 tsup setup

## 1.1.1

### Patch Changes

- [#14](https://github.com/workleap/wl-web-configs/pull/14) [`3da3332`](https://github.com/workleap/wl-web-configs/commit/3da33327fd24874b9f26568f54d4dad0941753c2) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Update the package.json to update repository url

## 1.1.0

### Minor Changes

- [#9](https://github.com/workleap/wl-web-configs/pull/9) [`d4365f6`](https://github.com/workleap/wl-web-configs/commit/d4365f63033989ac4d7358186c188175d5ef60e9) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Updated the documentation

## 1.0.0

### Major Changes

- [#2](https://github.com/workleap/wl-web-configs/pull/2) [`9d18deb`](https://github.com/workleap/wl-web-configs/commit/9d18debcaa1704806b04f7045789823245fd1c9b) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Initial commit of the package
