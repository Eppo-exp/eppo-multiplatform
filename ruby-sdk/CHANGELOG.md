# ruby-sdk

## 3.9.0

### Minor Changes

- [#447](https://github.com/Eppo-exp/eppo-multiplatform/pull/447) [`a514620`](https://github.com/Eppo-exp/eppo-multiplatform/commit/a5146203d494a9d1eaa6fb549013b9a0cc26495f) Thanks [@aarsilv](https://github.com/aarsilv)! - The locked dependencies for the Ruby native extension require Rust 1.88.0 or newer when building from source.

### Patch Changes

- [#420](https://github.com/Eppo-exp/eppo-multiplatform/pull/420) [`9c813d4`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9c813d45679921d87b9142a454492c15c70a33c4) Thanks [@aarsilv](https://github.com/aarsilv)! - Update `serde_with` 3.20 → 3.21.

- [#410](https://github.com/Eppo-exp/eppo-multiplatform/pull/410) [`c080b7c`](https://github.com/Eppo-exp/eppo-multiplatform/commit/c080b7ceb5ec9bed6d1fde5f683836c565c4f1f2) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Sanitize sdkKey from logs on non-200 responses.

- [#446](https://github.com/Eppo-exp/eppo-multiplatform/pull/446) [`aae80a8`](https://github.com/Eppo-exp/eppo-multiplatform/commit/aae80a84b87cfe76b2697cfb36f2d65c7d35de84) Thanks [@aarsilv](https://github.com/aarsilv)! - Update `rustls` 0.23.40 → 0.23.46, `rustls-webpki` 0.103.13 → 0.103.16, `webpki-roots` 1.0.7 → 1.0.10, `tokio` 1.52.3 → 1.53.3 and `url` 2.5.8 → 2.5.9 to fix security advisories.

- [#447](https://github.com/Eppo-exp/eppo-multiplatform/pull/447) [`a514620`](https://github.com/Eppo-exp/eppo-multiplatform/commit/a5146203d494a9d1eaa6fb549013b9a0cc26495f) Thanks [@aarsilv](https://github.com/aarsilv)! - `eppo_core` now requires reqwest 0.12.16 or later in the 0.12 series and `webpki-roots` 1.0.12 or later in the 1.x series for its rustls TLS client. The root updates remove CAs that Mozilla no longer trusts for TLS.

## 3.8.0

### Minor Changes

- [#380](https://github.com/Eppo-exp/eppo-multiplatform/pull/380) [`6c66f91`](https://github.com/Eppo-exp/eppo-multiplatform/commit/6c66f91ba2b85c46591a3f361c037ce5c2d5e7a7) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - [ruby] support ruby-4.0

### Patch Changes

- [#386](https://github.com/Eppo-exp/eppo-multiplatform/pull/386) [`83c8fd3`](https://github.com/Eppo-exp/eppo-multiplatform/commit/83c8fd3acafc9b99e76bef9c5eaecb2de10edf0e) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump ring from 0.17.8 to 0.17.14

- [#394](https://github.com/Eppo-exp/eppo-multiplatform/pull/394) [`aa6130d`](https://github.com/Eppo-exp/eppo-multiplatform/commit/aa6130d19693b6318c826e450ec09bc455460b86) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Added experimental support for CityHash-based hashing in bandit evaluation via the `EPPO_EXPERIMENTAL_BANDITS_CITYHASH` environment variable (set to `"1"`, `"true"`, or `"TRUE"` to enable). This provides significant performance improvements over the default MD5 implementation, especially when evaluating bandits with many actions.

  **Warning**: This feature is experimental and unstable. Enabling CityHash will produce different bandit evaluation results compared to the default MD5 implementation and other Eppo SDKs. Do not enable this if you need consistent results across multiple SDKs, services, or for historical data comparisons.

- [#331](https://github.com/Eppo-exp/eppo-multiplatform/pull/331) [`7a87ece`](https://github.com/Eppo-exp/eppo-multiplatform/commit/7a87ececb0870ae7302623caec7526d76b0c5193) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump log from 0.4.22 to 0.4.28

- [#402](https://github.com/Eppo-exp/eppo-multiplatform/pull/402) [`94a6aae`](https://github.com/Eppo-exp/eppo-multiplatform/commit/94a6aae1c62c9c3ef42adb875c162f6da64fafef) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump tokio from 1.48.0 to 1.49.0

- [#391](https://github.com/Eppo-exp/eppo-multiplatform/pull/391) [`415a90f`](https://github.com/Eppo-exp/eppo-multiplatform/commit/415a90f188cae978e98a8f944502ef7662bd7861) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Use faster md5 implementation.

- [#392](https://github.com/Eppo-exp/eppo-multiplatform/pull/392) [`8995232`](https://github.com/Eppo-exp/eppo-multiplatform/commit/89952327ca6d5c863e7f06ce4f9903ce72e3223f) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Improve bandit evaluation performance.

- [#393](https://github.com/Eppo-exp/eppo-multiplatform/pull/393) [`21b48a2`](https://github.com/Eppo-exp/eppo-multiplatform/commit/21b48a2fdebb29c402670282935d8f958edc75c1) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - perf: use faster hash function for internal hashmaps (ahash).

## 3.7.4

### Patch Changes

- [#367](https://github.com/Eppo-exp/eppo-multiplatform/pull/367) [`8a5ffef`](https://github.com/Eppo-exp/eppo-multiplatform/commit/8a5ffef082754076b8dff60232b428652ca42513) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Bump rb_sys to 0.9.105. This is the first version that adds Ruby 3.4 to the list of supported versions.

## 3.7.3

### Patch Changes

- [#359](https://github.com/Eppo-exp/eppo-multiplatform/pull/359) [`9dab003`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9dab00339c429ee85246b65244586ae59e121a05) Thanks [@dd-oleksii](https://github.com/dd-oleksii)! - Fix `get_boolean_assignment_details` debug method incorrectly overriding boolean false values with default.

## 3.7.2

### Patch Changes

- [#287](https://github.com/Eppo-exp/eppo-multiplatform/pull/287) [`6271dd9`](https://github.com/Eppo-exp/eppo-multiplatform/commit/6271dd98731ea37bd092967729ed2c14b1fa8589) Thanks [@rasendubi](https://github.com/rasendubi)! - Add prebuilt libraries for Ruby 3.4.

## 3.7.1

### Patch Changes

- [#274](https://github.com/Eppo-exp/eppo-multiplatform/pull/274) [`161fb42`](https://github.com/Eppo-exp/eppo-multiplatform/commit/161fb422301bd59c57d4a725a661d3b820c6c5ee) Thanks [@rasendubi](https://github.com/rasendubi)! - Bump rb_sys to support Ruby 3.4.

## 3.7.0

### Minor Changes

- [#268](https://github.com/Eppo-exp/eppo-multiplatform/pull/268) [`2ec98c6`](https://github.com/Eppo-exp/eppo-multiplatform/commit/2ec98c6f006d9e86c186fc99a903188d9837d653) Thanks [@rasendubi](https://github.com/rasendubi)! - Fix casing of `evaluationDetails`.

  In Ruby SDK v3.4.0, the name of `evaluationDetails` was inadvertently changed to `evaluation_details`. This was a bug that caused backward incompatibility in a minor release.

  This release fixes the casing back to `evaluationDetails`.

## 3.6.0

### Minor Changes

- [#247](https://github.com/Eppo-exp/eppo-multiplatform/pull/247) [`2e3bf09`](https://github.com/Eppo-exp/eppo-multiplatform/commit/2e3bf093d23a2b63f55f3e5336662489ed689a09) Thanks [@rasendubi](https://github.com/rasendubi)! - Add `wait_for_initialization()` method.

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.5.1

### Patch Changes

- [#94](https://github.com/Eppo-exp/eppo-multiplatform/pull/94) [`30a0062`](https://github.com/Eppo-exp/eppo-multiplatform/commit/30a0062169f030edb6c7b6280850af7c618aae65) Thanks [@dependabot](https://github.com/apps/dependabot)! - Update magnus from 0.6.4 to 0.7.1

- [#94](https://github.com/Eppo-exp/eppo-multiplatform/pull/94) [`30a0062`](https://github.com/Eppo-exp/eppo-multiplatform/commit/30a0062169f030edb6c7b6280850af7c618aae65) Thanks [@dependabot](https://github.com/apps/dependabot)! - Update serde_magnus from 0.8.1 to 0.9.0

- [#223](https://github.com/Eppo-exp/eppo-multiplatform/pull/223) [`9504e92`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9504e928c37f82147e65fe25aab558cad3bbac2a) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump rb_sys from 0.9.110 to 0.9.111

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.5.0

### Minor Changes

- [#197](https://github.com/Eppo-exp/eppo-multiplatform/pull/197) [`a4da91f`](https://github.com/Eppo-exp/eppo-multiplatform/commit/a4da91f1a962708924063f3f076d3064441c2f76) Thanks [@rasendubi](https://github.com/rasendubi)! - Change TLS implementation from openssl to rustls.

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.6

### Patch Changes

- [#212](https://github.com/Eppo-exp/eppo-multiplatform/pull/212) [`095c5f5`](https://github.com/Eppo-exp/eppo-multiplatform/commit/095c5f54b48a8d41bae53125507a9939ae5ce9ec) Thanks [@bennettandrews](https://github.com/bennettandrews)! - Fix `AttributeValue` serialization, so `Null` attributes are properly serialized as None instead of unit value.

- [#206](https://github.com/Eppo-exp/eppo-multiplatform/pull/206) [`8c04c92`](https://github.com/Eppo-exp/eppo-multiplatform/commit/8c04c9254dc24660f172614b867c0324d94663bd) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump openssl from 0.10.68 to 0.10.70

- [#213](https://github.com/Eppo-exp/eppo-multiplatform/pull/213) [`9ea7865`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9ea78657dbbfe8fb733dd67fb71357872db9f8b2) Thanks [@rasendubi](https://github.com/rasendubi)! - Bump Minimum Supported Rust Version (MSRV) to 1.80.0.

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.5

### Patch Changes

- [#201](https://github.com/Eppo-exp/eppo-multiplatform/pull/201) [`1d310c7`](https://github.com/Eppo-exp/eppo-multiplatform/commit/1d310c7019dde1aa5a965e064eab15187b064d96) Thanks [@felipecsl](https://github.com/felipecsl)! - [Unstable] Event Ingestion: Fix JSON serialization of Event timestamp field

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.4

### Patch Changes

- [#198](https://github.com/Eppo-exp/eppo-multiplatform/pull/198) [`9c6990e`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9c6990ec77dc3ffe8f1b6384f92fcc24db94916f) Thanks [@felipecsl](https://github.com/felipecsl)! - [unstable] Event Ingestion: Fix JSON serialization of Event type field

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.3

### Patch Changes

- [#185](https://github.com/Eppo-exp/eppo-multiplatform/pull/185) [`1623ee2`](https://github.com/Eppo-exp/eppo-multiplatform/commit/1623ee215be5f07075f25a7c7413697082fd90cc) Thanks [@dependabot](https://github.com/apps/dependabot)! - [core] update rand requirement from 0.8.5 to 0.9.0

- [#168](https://github.com/Eppo-exp/eppo-multiplatform/pull/168) [`9d40446`](https://github.com/Eppo-exp/eppo-multiplatform/commit/9d40446c2346ac0869566699100baf69287da560) Thanks [@rasendubi](https://github.com/rasendubi)! - refactor(core): split poller thread into background thread and configuration poller.

  In preparation for doing more work in the background, we're refactoring poller thread into a more generic background thread / background runtime with configuration poller running on top of it.

  This changes API of the core but should be invisible for SDKs. The only noticeable difference is that client should be more responsive to graceful shutdown requests.

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.2

### Patch Changes

- Updated dependencies [[`aa0ca89`](https://github.com/Eppo-exp/eppo-multiplatform/commit/aa0ca8912bab269613d3da25c06f81b1f19ffb36)]:
  - eppo_core@7.0.2

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.1

### Patch Changes

- Updated dependencies [[`82d05ae`](https://github.com/Eppo-exp/eppo-multiplatform/commit/82d05aea0263639be56ba5667500f6940b4832ab)]:
  - eppo_core@7.0.1

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.

## 3.4.0

### Minor Changes

- [#136](https://github.com/Eppo-exp/eppo-multiplatform/pull/136) [`74d42bf`](https://github.com/Eppo-exp/eppo-multiplatform/commit/74d42bf1afab1509b87711f0d62e730c8b51e996) Thanks [@rasendubi](https://github.com/rasendubi)! - Preserve types for numeric and boolean attributes.

  Previously, when using numeric and boolean attributes as context attributes, they were converted to strings. Now, the internal type is correctly preserved throughout evaluation to logging.

### Patch Changes

- [#135](https://github.com/Eppo-exp/eppo-multiplatform/pull/135) [`712b5d8`](https://github.com/Eppo-exp/eppo-multiplatform/commit/712b5d83f9022d8b855a8a0cc846aad4573a83b3) Thanks [@dependabot](https://github.com/apps/dependabot)! - chore(deps): bump rb_sys from 0.9.103 to 0.9.105.

- [#136](https://github.com/Eppo-exp/eppo-multiplatform/pull/136) [`74d42bf`](https://github.com/Eppo-exp/eppo-multiplatform/commit/74d42bf1afab1509b87711f0d62e730c8b51e996) Thanks [@rasendubi](https://github.com/rasendubi)! - Exit poller thread when PollerThread handle is dropped/disconnected.

  This makes SDK more stable in the environment where the main process is killed without calling shutdown on the poller thread.

  For Rust SDK that is a breaking change as you now need to make sure that `PollerThread` handle is not dropped prematurely.

- [#136](https://github.com/Eppo-exp/eppo-multiplatform/pull/136) [`74d42bf`](https://github.com/Eppo-exp/eppo-multiplatform/commit/74d42bf1afab1509b87711f0d62e730c8b51e996) Thanks [@rasendubi](https://github.com/rasendubi)! - Fix serialization format for JSON assignments.

  JSON assignments were incorrectly serialized as:

  ```json
  {
    "type": "JSON",
    "value": {
      "raw": "{\"hello\":\"world\"}",
      "parsed": { "hello": "world" }
    }
  }
  ```

  For Ruby, this caused incorrect values to be returned.

  This has been fixed and the proper format is:

  ```json
  {
    "type": "JSON",
    "value": { "hello": "world" }
  }
  ```

- Updated dependencies [[`3a18f95`](https://github.com/Eppo-exp/eppo-multiplatform/commit/3a18f95f0aa25030aeba6676b76e20862a5fcead)]:
  - eppo_core@7.0.0

### Known Issues

- Starting with v3.4.0, in result of evaluation details methods, the name of `evaluationDetails` key is spelled as `evaluation_details`. This is fixed in 3.7.0.
