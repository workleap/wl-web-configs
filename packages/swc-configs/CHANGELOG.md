# @workleap/swc-configs

## 2.3.19

### Patch Changes

- [#552](https://github.com/workleap/wl-web-configs/pull/552) [`e845bb8`](https://github.com/workleap/wl-web-configs/commit/e845bb8ef3b4310a0a4d4ad099ca0e9c15998fda) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.18

### Patch Changes

- [#542](https://github.com/workleap/wl-web-configs/pull/542) [`dc82740`](https://github.com/workleap/wl-web-configs/commit/dc8274023bf45cd6d02fce8cc691f0a0ad9a034b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.17

### Patch Changes

- [#525](https://github.com/workleap/wl-web-configs/pull/525) [`e4fd08c`](https://github.com/workleap/wl-web-configs/commit/e4fd08ce60e64531e716540a1ec137f439084664) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Raised the minimum versions of the peer dependencies to the latest patch releases:
  
  - `@workleap/rsbuild-configs`: `@rsbuild/core` `^2.3.1` and `@rspack/core` `^2.3.1`.
  - `@workleap/rslib-configs`: `@rslib/core` `^1.0.6`.
  - `@workleap/swc-configs` and `@workleap/webpack-configs`: `@swc/core` `^1.16.22` and `@swc/helpers` `^0.5.24`.

## 2.3.16

### Patch Changes

- [#498](https://github.com/workleap/wl-web-configs/pull/498) [`30458b2`](https://github.com/workleap/wl-web-configs/commit/30458b2f164efd6646c8dcb0366e617e34bce323) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.15

### Patch Changes

- [#485](https://github.com/workleap/wl-web-configs/pull/485) [`2d1b0c2`](https://github.com/workleap/wl-web-configs/commit/2d1b0c222ed03e4b0168e1ea206d804651a0d2e3) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.
  
  - `@workleap/rslib-configs` now requires `@rslib/core` `^1.0.3` as a peer dependency.
  - `@workleap/tsup-configs` now requires `tsup` `^9.0.0` as a peer dependency.
  - `@workleap/rsbuild-configs` now uses `@rsbuild/plugin-basic-ssl` 2.x. When customizing HTTPS with `https: (defaults) => ({ ... })`, the `selfsignedOptions.days` option has been removed; use `selfsignedOptions.notAfterDate` instead. Self-signed certificates are now cached in `node_modules/.cache/basic-ssl`, so a new certificate is generated (and must be trusted again) on first run after upgrading.

## 2.3.14

### Patch Changes

- [#469](https://github.com/workleap/wl-web-configs/pull/469) [`d52b6d7`](https://github.com/workleap/wl-web-configs/commit/d52b6d7bd0455eb902296e7a07dbbbf3d636331f) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 2.3.13

### Patch Changes

- [#449](https://github.com/workleap/wl-web-configs/pull/449) [`33582c1`](https://github.com/workleap/wl-web-configs/commit/33582c1c96ae8dc4c01afa3893219b4755435028) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies to their latest versions.

## 2.3.12

### Patch Changes

- [#425](https://github.com/workleap/wl-web-configs/pull/425) [`8de3e5a`](https://github.com/workleap/wl-web-configs/commit/8de3e5a26effe1f00cb905b4be5a24a961f50c5b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions. Migrated `@workleap/rsbuild-configs` to `@rsbuild/core` 2.x, `@rspack/core` 2.x, and `@rsbuild/plugin-react` 2.x — `removeAvailableModules` was removed from the rspack `Optimization` type and `reactRefreshOptions.overlay` was removed from the react plugin (overlay is now controlled solely via `dev.client.overlay`).

## 2.3.11

### Patch Changes

- [#418](https://github.com/workleap/wl-web-configs/pull/418) [`f30d6b0`](https://github.com/workleap/wl-web-configs/commit/f30d6b0b9c3ee8eb1840b0f0f13be6157fd69e9b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.10

### Patch Changes

- [#414](https://github.com/workleap/wl-web-configs/pull/414) [`1113edf`](https://github.com/workleap/wl-web-configs/commit/1113edfcea611bdb29575b2ec18d742dd891fa72) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Update dependencies

## 2.3.9

### Patch Changes

- [#412](https://github.com/workleap/wl-web-configs/pull/412) [`fef3df8`](https://github.com/workleap/wl-web-configs/commit/fef3df84e5146a88f126d5aee4a62e44a612845b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.8

### Patch Changes

- [#397](https://github.com/workleap/wl-web-configs/pull/397) [`6e759d1`](https://github.com/workleap/wl-web-configs/commit/6e759d1101a4e7c58d0469375d239c891969806b) Thanks [@claude](https://github.com/apps/claude)! - Updated dependencies to their latest versions.

## 2.3.7

### Patch Changes

- [#378](https://github.com/workleap/wl-web-configs/pull/378) [`6353d7a`](https://github.com/workleap/wl-web-configs/commit/6353d7a6a27d1ab5ae45e9881126716744bfd826) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 2.3.6

### Patch Changes

- [#365](https://github.com/workleap/wl-web-configs/pull/365) [`613960a`](https://github.com/workleap/wl-web-configs/commit/613960a979c64bcb782552a31a30edc3611faa6b) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies

## 2.3.5

### Patch Changes

- [#343](https://github.com/workleap/wl-web-configs/pull/343) [`de86c49`](https://github.com/workleap/wl-web-configs/commit/de86c499bef3d361bd7623256ecde86ebd39e1ff) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependencies.

## 2.3.4

### Patch Changes

- [#339](https://github.com/workleap/wl-web-configs/pull/339) [`4a85b91`](https://github.com/workleap/wl-web-configs/commit/4a85b9105a02f3fdad19beae1792a5cd096a2e47) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped dependency versions.

## 2.3.3

### Patch Changes

- [#302](https://github.com/workleap/wl-web-configs/pull/302) [`a0c552f`](https://github.com/workleap/wl-web-configs/commit/a0c552fb26428fe854077351b78fe6dbe393b140) Thanks [@alexasselin008](https://github.com/alexasselin008)! - Bump release to test OIDC deployment

## 2.3.2

### Patch Changes

- [#300](https://github.com/workleap/wl-web-configs/pull/300) [`95ba69a`](https://github.com/workleap/wl-web-configs/commit/95ba69af8f342cfd5a69c4dd067b851f7a4817c3) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixing deployment of previous version.

## 2.3.1

### Patch Changes

- [#298](https://github.com/workleap/wl-web-configs/pull/298) [`ec6e2bb`](https://github.com/workleap/wl-web-configs/commit/ec6e2bba95dcedad667afae6ba99ed7d6ce27a6c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.3.0

### Minor Changes

- [#290](https://github.com/workleap/wl-web-configs/pull/290) [`8f0a5a0`](https://github.com/workleap/wl-web-configs/commit/8f0a5a03f8c1a55f22c41b1850d7d20a036b259d) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.2.8

### Patch Changes

- [#265](https://github.com/workleap/wl-web-configs/pull/265) [`de41d48`](https://github.com/workleap/wl-web-configs/commit/de41d48452860a28ab15fa8537c0df33edc4133a) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Bumped peer dependencies.

## 2.2.7

### Patch Changes

- [#263](https://github.com/workleap/wl-web-configs/pull/263) [`4a3a5dc`](https://github.com/workleap/wl-web-configs/commit/4a3a5dc47cf8eb129b9c220b6cbaa865567aa8b7) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.2.6

### Patch Changes

- [#244](https://github.com/workleap/wl-web-configs/pull/244) [`038d794`](https://github.com/workleap/wl-web-configs/commit/038d794458289e344502a56fd563c71e8d6dd0f8) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies

## 2.2.5

### Patch Changes

- [#242](https://github.com/workleap/wl-web-configs/pull/242) [`e165cb4`](https://github.com/workleap/wl-web-configs/commit/e165cb447e699e19f06d41532216e36c09d7b945) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.2.4

### Patch Changes

- [#230](https://github.com/workleap/wl-web-configs/pull/230) [`0a4279c`](https://github.com/workleap/wl-web-configs/commit/0a4279c40b7c2ea76c7e1884a8e2fd744ca9b7c1) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Packages now includes the source codes and sourcemap.

## 2.2.3

### Patch Changes

- [#186](https://github.com/workleap/wl-web-configs/pull/186) [`997054e`](https://github.com/workleap/wl-web-configs/commit/997054eb66118e5897ce686a446d98ac7ea6abd6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Loosen the dependencies version.

## 2.2.2

### Patch Changes

- [#179](https://github.com/workleap/wl-web-configs/pull/179) [`61d3721`](https://github.com/workleap/wl-web-configs/commit/61d37216198083ba78cd4b1480e38c8d772a6119) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated dependencies.

## 2.2.1

### Patch Changes

- [#177](https://github.com/workleap/wl-web-configs/pull/177) [`8936ce6`](https://github.com/workleap/wl-web-configs/commit/8936ce677cad205caba2f13a71f5c9208f1dd5e6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated packages dependencies.

## 2.2.0

### Minor Changes

- [#173](https://github.com/workleap/wl-web-configs/pull/173) [`65df9e7`](https://github.com/workleap/wl-web-configs/commit/65df9e7bd00bf631c0769d9abe90a5029f5187a0) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Added the `baseUrl` and `paths` predefined options.

## 2.1.2

### Patch Changes

- [#143](https://github.com/workleap/wl-web-configs/pull/143) [`334088f`](https://github.com/workleap/wl-web-configs/commit/334088fac63aad6cc245ee3300da076e5c201287) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated to SWC 1.3.85

## 2.1.1

### Patch Changes

- [#120](https://github.com/workleap/wl-web-configs/pull/120) [`0e66000`](https://github.com/workleap/wl-web-configs/commit/0e66000b2028cad9c606d3523e3bcf540e6350e2) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated configs

## 2.1.0

### Minor Changes

- [#106](https://github.com/workleap/wl-web-configs/pull/106) [`a747302`](https://github.com/workleap/wl-web-configs/commit/a74730233d78c71e45bcd8911a706630d359a67c) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Fixed SWC targets and support TS 5.2

## 2.0.0

### Major Changes

- [#98](https://github.com/workleap/wl-web-configs/pull/98) [`56ca32e`](https://github.com/workleap/wl-web-configs/commit/56ca32ee3194c51210aacc5189f3ebbec5a4a7b6) Thanks [@patricklafrance](https://github.com/patricklafrance)! - New start, every package has a major version bump

## 1.0.1

### Patch Changes

- [#92](https://github.com/workleap/wl-web-configs/pull/92) [`66e8f10`](https://github.com/workleap/wl-web-configs/commit/66e8f1033a987523c65fe9e61f53dac6d2e38777) Thanks [@ofrogon](https://github.com/ofrogon)! - Migrate project from GitHub organization

## 1.0.0

### Major Changes

- [#85](https://github.com/workleap/wl-web-configs/pull/85) [`bad2df7`](https://github.com/workleap/wl-web-configs/commit/bad2df75593fb70d431d73bdced653b157c50caa) Thanks [@patricklafrance](https://github.com/patricklafrance)! - Updated TSUP configuration and added a new SWC config package
