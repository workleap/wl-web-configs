# @workleap/webpack-configs

## 1.6.24

### Patch Changes

- [#552](https://github.com/workleap/wl-web-configs/pull/552) [`e845bb8`](https://github.com/workleap/wl-web-configs/commit/e845bb8ef3b4310a0a4d4ad099ca0e9c15998fda) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.23

### Patch Changes

- [#550](https://github.com/workleap/wl-web-configs/pull/550) [`b26b715`](https://github.com/workleap/wl-web-configs/commit/b26b71530626772ad172ef23c56335ee2ce7ea43) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.22

### Patch Changes

- [#547](https://github.com/workleap/wl-web-configs/pull/547) [`4640785`](https://github.com/workleap/wl-web-configs/commit/4640785e90284186dfe12408792034f49a02816e) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.21

### Patch Changes

- [#542](https://github.com/workleap/wl-web-configs/pull/542) [`dc82740`](https://github.com/workleap/wl-web-configs/commit/dc8274023bf45cd6d02fce8cc691f0a0ad9a034b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.20

### Patch Changes

- [#525](https://github.com/workleap/wl-web-configs/pull/525) [`e4fd08c`](https://github.com/workleap/wl-web-configs/commit/e4fd08ce60e64531e716540a1ec137f439084664) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Raised the minimum versions of the peer dependencies to the latest patch releases:
  
  - `@workleap/rsbuild-configs`: `@rsbuild/core` `^2.3.1` and `@rspack/core` `^2.3.1`.
  - `@workleap/rslib-configs`: `@rslib/core` `^1.0.6`.
  - `@workleap/swc-configs` and `@workleap/webpack-configs`: `@swc/core` `^1.16.22` and `@swc/helpers` `^0.5.24`.

## 1.6.19

### Patch Changes

- [#515](https://github.com/workleap/wl-web-configs/pull/515) [`1eeb3d7`](https://github.com/workleap/wl-web-configs/commit/1eeb3d7f6d7696552528bd7d5cb5a415c92fc20e) Thanks [@patricklafrance](https://github.com/patricklafrance)! - `removeModuleRules` now prints the matcher in its "no match" error instead of `[object Object]`.

## 1.6.18

### Patch Changes

- [#498](https://github.com/workleap/wl-web-configs/pull/498) [`30458b2`](https://github.com/workleap/wl-web-configs/commit/30458b2f164efd6646c8dcb0366e617e34bce323) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.17

### Patch Changes

- [#485](https://github.com/workleap/wl-web-configs/pull/485) [`2d1b0c2`](https://github.com/workleap/wl-web-configs/commit/2d1b0c222ed03e4b0168e1ea206d804651a0d2e3) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.
  
  - `@workleap/rslib-configs` now requires `@rslib/core` `^1.0.3` as a peer dependency.
  - `@workleap/tsup-configs` now requires `tsup` `^9.0.0` as a peer dependency.
  - `@workleap/rsbuild-configs` now uses `@rsbuild/plugin-basic-ssl` 2.x. When customizing HTTPS with `https: (defaults) => ({ ... })`, the `selfsignedOptions.days` option has been removed; use `selfsignedOptions.notAfterDate` instead. Self-signed certificates are now cached in `node_modules/.cache/basic-ssl`, so a new certificate is generated (and must be trusted again) on first run after upgrading.

## 1.6.16

### Patch Changes

- [#469](https://github.com/workleap/wl-web-configs/pull/469) [`d52b6d7`](https://github.com/workleap/wl-web-configs/commit/d52b6d7bd0455eb902296e7a07dbbbf3d636331f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 1.6.15

### Patch Changes

- [#453](https://github.com/workleap/wl-web-configs/pull/453) [`311d85e`](https://github.com/workleap/wl-web-configs/commit/311d85e08112b164d12cf6f9677cf998bf4470a2) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added support for webpack 5.108+.

  Previously, on webpack 5.108+, a pnpm workspace that resolved two physical copies of webpack (for example when the app depends on `webpack-cli`) crashed with `The 'compilation' argument must be an instance of Compilation`, because `DefinePlugin` was created from this package's own webpack copy instead of the one that owns the compilation. `DefinePlugin` is now created from the compiler's own webpack instance (`compiler.webpack`) at apply time, so it works regardless of how pnpm resolves the peer graph. The plugin still appears in the config as a `DefinePlugin` instance (`constructor.name === "DefinePlugin"`), so `matchConstructorName("DefinePlugin")` and the plugin transformer utilities keep working unchanged.

  The `webpack` peer range is now `^5.108.4` (the fix itself works on any webpack 5, but the repository tracks a single webpack version).

## 1.6.14

### Patch Changes

- [#449](https://github.com/workleap/wl-web-configs/pull/449) [`33582c1`](https://github.com/workleap/wl-web-configs/commit/33582c1c96ae8dc4c01afa3893219b4755435028) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 1.6.13

### Patch Changes

- [#425](https://github.com/workleap/wl-web-configs/pull/425) [`8de3e5a`](https://github.com/workleap/wl-web-configs/commit/8de3e5a26effe1f00cb905b4be5a24a961f50c5b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions. Migrated `@workleap/rsbuild-configs` to `@rsbuild/core` 2.x, `@rspack/core` 2.x, and `@rsbuild/plugin-react` 2.x — `removeAvailableModules` was removed from the rspack `Optimization` type and `reactRefreshOptions.overlay` was removed from the react plugin (overlay is now controlled solely via `dev.client.overlay`).

## 1.6.12

### Patch Changes

- [#418](https://github.com/workleap/wl-web-configs/pull/418) [`f30d6b0`](https://github.com/workleap/wl-web-configs/commit/f30d6b0b9c3ee8eb1840b0f0f13be6157fd69e9b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.11

### Patch Changes

- [#414](https://github.com/workleap/wl-web-configs/pull/414) [`1113edf`](https://github.com/workleap/wl-web-configs/commit/1113edfcea611bdb29575b2ec18d742dd891fa72) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Update dependencies

## 1.6.10

### Patch Changes

- [#412](https://github.com/workleap/wl-web-configs/pull/412) [`fef3df8`](https://github.com/workleap/wl-web-configs/commit/fef3df84e5146a88f126d5aee4a62e44a612845b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.9

### Patch Changes

- [#405](https://github.com/workleap/wl-web-configs/pull/405) [`4f089fa`](https://github.com/workleap/wl-web-configs/commit/4f089faef6e643c344c9ba2c2b871489155f224f) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.8

### Patch Changes

- [#397](https://github.com/workleap/wl-web-configs/pull/397) [`6e759d1`](https://github.com/workleap/wl-web-configs/commit/6e759d1101a4e7c58d0469375d239c891969806b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 1.6.7

### Patch Changes

- [#378](https://github.com/workleap/wl-web-configs/pull/378) [`6353d7a`](https://github.com/workleap/wl-web-configs/commit/6353d7a6a27d1ab5ae45e9881126716744bfd826) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 1.6.6

### Patch Changes

- [#365](https://github.com/workleap/wl-web-configs/pull/365) [`613960a`](https://github.com/workleap/wl-web-configs/commit/613960a979c64bcb782552a31a30edc3611faa6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies

## 1.6.5

### Patch Changes

- [#343](https://github.com/workleap/wl-web-configs/pull/343) [`de86c49`](https://github.com/workleap/wl-web-configs/commit/de86c499bef3d361bd7623256ecde86ebd39e1ff) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 1.6.4

### Patch Changes

- [#339](https://github.com/workleap/wl-web-configs/pull/339) [`4a85b91`](https://github.com/workleap/wl-web-configs/commit/4a85b9105a02f3fdad19beae1792a5cd096a2e47) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependency versions.

## 1.6.3

### Patch Changes

- [#302](https://github.com/workleap/wl-web-configs/pull/302) [`a0c552f`](https://github.com/workleap/wl-web-configs/commit/a0c552fb26428fe854077351b78fe6dbe393b140) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Bump release to test OIDC deployment

## 1.6.2

### Patch Changes

- [#300](https://github.com/workleap/wl-web-configs/pull/300) [`95ba69a`](https://github.com/workleap/wl-web-configs/commit/95ba69af8f342cfd5a69c4dd067b851f7a4817c3) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixing deployment of previous version.

## 1.6.1

### Patch Changes

- [#298](https://github.com/workleap/wl-web-configs/pull/298) [`ec6e2bb`](https://github.com/workleap/wl-web-configs/commit/ec6e2bba95dcedad667afae6ba99ed7d6ce27a6c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.6.0

### Minor Changes

- [#290](https://github.com/workleap/wl-web-configs/pull/290) [`8f0a5a0`](https://github.com/workleap/wl-web-configs/commit/8f0a5a03f8c1a55f22c41b1850d7d20a036b259d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.5.7

### Patch Changes

- [#265](https://github.com/workleap/wl-web-configs/pull/265) [`de41d48`](https://github.com/workleap/wl-web-configs/commit/de41d48452860a28ab15fa8537c0df33edc4133a) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped peer dependencies.

## 1.5.6

### Patch Changes

- [#263](https://github.com/workleap/wl-web-configs/pull/263) [`4a3a5dc`](https://github.com/workleap/wl-web-configs/commit/4a3a5dc47cf8eb129b9c220b6cbaa865567aa8b7) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.5.5

### Patch Changes

- [#244](https://github.com/workleap/wl-web-configs/pull/244) [`038d794`](https://github.com/workleap/wl-web-configs/commit/038d794458289e344502a56fd563c71e8d6dd0f8) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies

## 1.5.4

### Patch Changes

- [#242](https://github.com/workleap/wl-web-configs/pull/242) [`e165cb4`](https://github.com/workleap/wl-web-configs/commit/e165cb447e699e19f06d41532216e36c09d7b945) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.5.3

### Patch Changes

- [#230](https://github.com/workleap/wl-web-configs/pull/230) [`0a4279c`](https://github.com/workleap/wl-web-configs/commit/0a4279c40b7c2ea76c7e1884a8e2fd744ca9b7c1) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Packages now includes the source codes and sourcemap.

## 1.5.2

### Patch Changes

- [#215](https://github.com/workleap/wl-web-configs/pull/215) [`d6dfe8f`](https://github.com/workleap/wl-web-configs/commit/d6dfe8f61ab56a606c84c7c580dded75ba5e7bfc) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixed typings.

## 1.5.1

### Patch Changes

- [#201](https://github.com/workleap/wl-web-configs/pull/201) [`de5804b`](https://github.com/workleap/wl-web-configs/commit/de5804b352496fe0a6d4e01a5b6bb5e6a56aca18) Thanks [@bsokol-wl](https://github.com/bsokol-wl)! - Remove hashes from chunk file names and asset/resource file names in order to prevent chunk load errors for users during a deployment

## 1.5.0

### Minor Changes

- [#190](https://github.com/workleap/wl-web-configs/pull/190) [`b6246b3`](https://github.com/workleap/wl-web-configs/commit/b6246b30a505821e36b09579fb14e3c0f99c963a) Thanks [@bsokol-wl](https://github.com/bsokol-wl)! - Enable in-memory webpack cache by default

## 1.4.2

### Patch Changes

- [#188](https://github.com/workleap/wl-web-configs/pull/188) [`37b6253`](https://github.com/workleap/wl-web-configs/commit/37b625375848907b34a5c86bd95de69b25a5342f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.4.1

### Patch Changes

- [#186](https://github.com/workleap/wl-web-configs/pull/186) [`997054e`](https://github.com/workleap/wl-web-configs/commit/997054eb66118e5897ce686a446d98ac7ea6abd6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Loosen the dependencies version.

## 1.4.0

### Minor Changes

- [#183](https://github.com/workleap/wl-web-configs/pull/183) [`77128e6`](https://github.com/workleap/wl-web-configs/commit/77128e666574333035e6bb077fc1982f327751eb) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added a "readable" option to Webpack optimize option.

## 1.3.2

### Patch Changes

- [#179](https://github.com/workleap/wl-web-configs/pull/179) [`61d3721`](https://github.com/workleap/wl-web-configs/commit/61d37216198083ba78cd4b1480e38c8d772a6119) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 1.3.1

### Patch Changes

- [#177](https://github.com/workleap/wl-web-configs/pull/177) [`8936ce6`](https://github.com/workleap/wl-web-configs/commit/8936ce677cad205caba2f13a71f5c9208f1dd5e6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated packages dependencies.

## 1.3.0

### Minor Changes

- [#175](https://github.com/workleap/wl-web-configs/pull/175) [`0f5077c`](https://github.com/workleap/wl-web-configs/commit/0f5077cdc9592e02099c498fcb6ebda6e1637e0c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added an `svgr` option.

## 1.2.1

### Patch Changes

- [#167](https://github.com/workleap/wl-web-configs/pull/167) [`55e0bd4`](https://github.com/workleap/wl-web-configs/commit/55e0bd4a7574f3cc6c138474eca90b84a62ad16f) Thanks [@tjosepo](https://github.com/tjosepo)! - Fix file extension RegEx rules being too lenient

## 1.2.0

### Minor Changes

- [#164](https://github.com/workleap/wl-web-configs/pull/164) [`b747f5b`](https://github.com/workleap/wl-web-configs/commit/b747f5b1d1bc7f0b7935e04ab971dad256e8ed8c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - - Added a `publicPath` prop to the development configuration.

## 1.1.1

### Patch Changes

- [#162](https://github.com/workleap/wl-web-configs/pull/162) [`fff9d08`](https://github.com/workleap/wl-web-configs/commit/fff9d087ebfe941fb38de8a46b3af79258f7f80d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - - Removed the `build` config `preflight` function because it's not enforced by TypeScript typings.
  - Updated the `build` config non-optimized options.

## 1.1.0

### Minor Changes

- [#155](https://github.com/workleap/wl-web-configs/pull/155) [`5a02365`](https://github.com/workleap/wl-web-configs/commit/5a02365e18b002c48c20e4ae23114d7063027b2f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added an overlay predefined options for the webpack config.

## 1.0.8

### Patch Changes

- [#146](https://github.com/workleap/wl-web-configs/pull/146) [`0b259b0`](https://github.com/workleap/wl-web-configs/commit/0b259b0849e32c49f78be2f9869a5daea0b4c6f3) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Replaced build option "minify" for "optimize"

## 1.0.7

### Patch Changes

- [#143](https://github.com/workleap/wl-web-configs/pull/143) [`334088f`](https://github.com/workleap/wl-web-configs/commit/334088fac63aad6cc245ee3300da076e5c201287) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated to SWC 1.3.85

## 1.0.6

### Patch Changes

- [#135](https://github.com/workleap/wl-web-configs/pull/135) [`0b36530`](https://github.com/workleap/wl-web-configs/commit/0b365307c97c4f1ef9c7ced8867a3bf103223c7a) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Release webpack-configs

## 1.0.5

### Patch Changes

- [#131](https://github.com/workleap/wl-web-configs/pull/131) [`11bb287`](https://github.com/workleap/wl-web-configs/commit/11bb287847b4f525faa83abd23e46c56f58e41f4) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added a default key to exports

## 1.0.4

### Patch Changes

- [#127](https://github.com/workleap/wl-web-configs/pull/127) [`f440b12`](https://github.com/workleap/wl-web-configs/commit/f440b1251e2b3c1960dfc7f68bd090f573ec67d6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fix environment variables

## 1.0.3

### Patch Changes

- [#123](https://github.com/workleap/wl-web-configs/pull/123) [`1c5458f`](https://github.com/workleap/wl-web-configs/commit/1c5458fba56494648b896e5263addaeb6380848e) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated web-configs

## 1.0.2

### Patch Changes

- [#120](https://github.com/workleap/wl-web-configs/pull/120) [`0e66000`](https://github.com/workleap/wl-web-configs/commit/0e66000b2028cad9c606d3523e3bcf540e6350e2) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated configs

## 1.0.1

### Patch Changes

- [#116](https://github.com/workleap/wl-web-configs/pull/116) [`5d7f448`](https://github.com/workleap/wl-web-configs/commit/5d7f4486b80f397efb59361935c8e944fcd00d97) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Move fast-refresh package to a dependency rather than an optional peerDependency and move webpack config swcConfig as the first param

## 1.0.0

### Major Changes

- [#98](https://github.com/workleap/wl-web-configs/pull/98) [`56ca32e`](https://github.com/workleap/wl-web-configs/commit/56ca32ee3194c51210aacc5189f3ebbec5a4a7b6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - New start, every package has a major version bump

## 0.0.2

### Patch Changes

- [#92](https://github.com/workleap/wl-web-configs/pull/92) [`66e8f10`](https://github.com/workleap/wl-web-configs/commit/66e8f1033a987523c65fe9e61f53dac6d2e38777) Thanks [@ofrogon](https://github.com/ofrogon)! - Migrate project from GitHub organization
