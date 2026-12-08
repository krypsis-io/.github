# [1.12.0](https://github.com/krypsis-io/.github/compare/v1.11.1...v1.12.0) (2026-12-08)


### Bug Fixes

* **container-build:** run buildah without eval and set job permissions and timeouts ([#130](https://github.com/krypsis-io/.github/issues/130)) ([920025f](https://github.com/krypsis-io/.github/commit/920025f503afafb186aeaaf3dbd482feebe0ac5e))
* **semgrep:** check out the toolchain at the pinned commit, not main ([#132](https://github.com/krypsis-io/.github/issues/132)) ([c251922](https://github.com/krypsis-io/.github/commit/c2519222bce4cd39b890d0897b990c6d1a3fd7ef))


### Features

* **container-build:** add latest-on-prerelease to keep :latest off prereleases ([#131](https://github.com/krypsis-io/.github/issues/131)) ([a8a1717](https://github.com/krypsis-io/.github/commit/a8a171701e8780942f0837cb94515926cf03b440))
* **sign-release-assets:** sign existing release assets with keyless cosign ([#127](https://github.com/krypsis-io/.github/issues/127)) ([459cf50](https://github.com/krypsis-io/.github/commit/459cf500b93ea8b774a4cf6a3e3286a99505e268))

## [1.11.1](https://github.com/krypsis-io/.github/compare/v1.11.0...v1.11.1) (2026-12-04)


### Bug Fixes

* **container-build:** treat version tags without a leading v as releases ([#115](https://github.com/krypsis-io/.github/issues/115)) ([f2a708f](https://github.com/krypsis-io/.github/commit/f2a708f792f4815e1be076542608cdd0f58ec5eb))

# [1.11.0](https://github.com/krypsis-io/.github/compare/v1.10.4...v1.11.0) (2026-12-01)


### Features

* **npm-publish:** reusable npm publish with trusted publishing and provenance ([#111](https://github.com/krypsis-io/.github/issues/111)) ([3c71e04](https://github.com/krypsis-io/.github/commit/3c71e047c8dd8dbfc0968fac71e1ea36b8a02e5a))

## [1.10.4](https://github.com/krypsis-io/.github/compare/v1.10.3...v1.10.4) (2026-12-01)


### Bug Fixes

* **deps:** refresh semantic-release lockfile for undici and cross-spawn CVEs ([#112](https://github.com/krypsis-io/.github/issues/112)) ([eb57180](https://github.com/krypsis-io/.github/commit/eb5718014968993b8d9823ef3cae3f16ea7aeebb))

## [1.10.3](https://github.com/krypsis-io/.github/compare/v1.10.2...v1.10.3) (2026-12-01)


### Bug Fixes

* **semgrep:** report findings without pushing autofix commits ([#106](https://github.com/krypsis-io/.github/issues/106)) ([f8ca1d6](https://github.com/krypsis-io/.github/commit/f8ca1d625e8b88474b21b3ea46a84a2b62769ccc))

## [1.10.2](https://github.com/krypsis-io/.github/compare/v1.10.1...v1.10.2) (2026-10-18)


### Bug Fixes

* **deps:** refresh semantic-release lockfile to clear Trivy findings ([70fc465](https://github.com/krypsis-io/.github/commit/70fc465cc80fce97533cd54de55e0e6e9bab4757))

## [1.10.1](https://github.com/krypsis-io/.github/compare/v1.10.0...v1.10.1) (2026-09-07)


### Bug Fixes

* **release:** pin semantic-release toolchain via lockfile with sha512 integrity ([#90](https://github.com/krypsis-io/.github/issues/90)) ([f0249a8](https://github.com/krypsis-io/.github/commit/f0249a8b345d005ce7b0d677e678bdf82cde645e)), closes [semantic-release/release-notes-generator#992](https://github.com/semantic-release/release-notes-generator/issues/992)

# [1.10.0](https://github.com/krypsis-io/.github/compare/v1.9.1...v1.10.0) (2026-08-10)


### Features

* **release-please:** add release-please reusable workflow ([#80](https://github.com/krypsis-io/.github/issues/80)) ([5fc3c69](https://github.com/krypsis-io/.github/commit/5fc3c69af4e52f90ef066500628eaf438fd36d53))

## [1.9.1](https://github.com/krypsis-io/.github/compare/v1.9.0...v1.9.1) (2026-07-03)


### Bug Fixes

* **container-build:** sanitize invalid chars in branch-derived image tags ([#62](https://github.com/krypsis-io/.github/issues/62)) ([d0ddda2](https://github.com/krypsis-io/.github/commit/d0ddda2a8724b60f821fbc7f3f5d9d6a669daabe))

# [1.9.0](https://github.com/krypsis-io/.github/compare/v1.8.3...v1.9.0) (2026-04-14)


### Features

* add self-hosted Renovate workflow for downstream orgs ([#33](https://github.com/krypsis-io/.github/issues/33)) ([ffe16ef](https://github.com/krypsis-io/.github/commit/ffe16efbef15cbd2ebed471d996bcebf3e51ca2c))

## [1.8.3](https://github.com/krypsis-io/.github/compare/v1.8.2...v1.8.3) (2026-04-14)


### Bug Fixes

* use hard reset for upstream sync ([#32](https://github.com/krypsis-io/.github/issues/32)) ([28e3ca3](https://github.com/krypsis-io/.github/commit/28e3ca3e188a08038d2901b7df9d8d5d3d66c8c3))

## [1.8.2](https://github.com/krypsis-io/.github/compare/v1.8.1...v1.8.2) (2026-04-14)


### Bug Fixes

* **sync:** allow sync upstream workflow to write permissions ([#31](https://github.com/krypsis-io/.github/issues/31)) ([bfc4686](https://github.com/krypsis-io/.github/commit/bfc4686e487a3d388b4ef7dc9096e41e939e6089))

## [1.8.1](https://github.com/krypsis-io/.github/compare/v1.8.0...v1.8.1) (2026-03-29)


### Bug Fixes

* add Node 24 env var to release and goreleaser workflows ([#19](https://github.com/krypsis-io/.github/issues/19)) ([137bbee](https://github.com/krypsis-io/.github/commit/137bbee314f7c2e1516a32439b6f1b27f09814c0))

# [1.8.0](https://github.com/krypsis-io/.github/compare/v1.7.0...v1.8.0) (2026-03-29)


### Features

* add upstream sync workflow for private mirrors ([#18](https://github.com/krypsis-io/.github/issues/18)) ([560080b](https://github.com/krypsis-io/.github/commit/560080bccaf2b41490bf714ff6ce01946a73f290))

# [1.7.0](https://github.com/krypsis-io/.github/compare/v1.6.3...v1.7.0) (2026-03-29)


### Bug Fixes

* install conventional commits preset for releases ([#16](https://github.com/krypsis-io/.github/issues/16)) ([7e8ac13](https://github.com/krypsis-io/.github/commit/7e8ac135572240fd147dc422957375a112b2b67d))
* use local paths for self-test workflows ([#17](https://github.com/krypsis-io/.github/issues/17)) ([4250b67](https://github.com/krypsis-io/.github/commit/4250b67984b37f4621b6c1d7187502da170cb96c))


### Features

* generate app token for Homebrew tap in goreleaser workflow ([#15](https://github.com/krypsis-io/.github/issues/15)) ([fb2e7a6](https://github.com/krypsis-io/.github/commit/fb2e7a6cd35feffe083017dbdfdc29042b8e99c0))

## [1.6.3](https://github.com/krypsis-io/.github/compare/v1.6.2...v1.6.3) (2026-03-24)


### Bug Fixes

* pass App token to checkout for git push bypass ([#12](https://github.com/krypsis-io/.github/issues/12)) ([3a6cb0d](https://github.com/krypsis-io/.github/commit/3a6cb0d5173b43e2f206cad16cab26dc200c0061))

## [1.6.2](https://github.com/krypsis-io/.github/compare/v1.6.1...v1.6.2) (2026-03-24)


### Bug Fixes

* use App token for git push in release workflow ([#11](https://github.com/krypsis-io/.github/issues/11)) ([ded1387](https://github.com/krypsis-io/.github/commit/ded1387aa497110003ee1195ec8a9f6417cbcd69))

## [1.6.1](https://github.com/krypsis-io/.github/compare/v1.6.0...v1.6.1) (2026-03-24)


### Bug Fixes

* grant semgrep required permissions in pr.yml ([4640192](https://github.com/krypsis-io/.github/commit/46401924479c0acae9bd0b493b10535581ef8dd5))
* pin all actions to SHA commits and suppress Node.js 20 warnings ([635eac4](https://github.com/krypsis-io/.github/commit/635eac485bd1a7787cf4dec53737faf1673016fe))
* remove skip ci from semantic-release commit message ([a53b2b0](https://github.com/krypsis-io/.github/commit/a53b2b0e96f23614a13effbe4232b3cbac8494b2))
* use env vars instead of direct interpolation in run steps ([5a57340](https://github.com/krypsis-io/.github/commit/5a573404aacc399c0488f0bdd0e9d26b03b36ecf))

# [1.6.0](https://github.com/krypsis-io/.github/compare/v1.5.2...v1.6.0) (2026-03-24)


### Features

* remove Go build steps from release workflow ([#9](https://github.com/krypsis-io/.github/issues/9)) ([ecb699d](https://github.com/krypsis-io/.github/commit/ecb699df270990be809b39bfcb8b9c08b786ff88))

## [1.5.2](https://github.com/krypsis-io/.github/compare/v1.5.1...v1.5.2) (2026-03-19)


### Bug Fixes

* move scorecard write permissions to job level ([#7](https://github.com/krypsis-io/.github/issues/7)) ([1bdc765](https://github.com/krypsis-io/.github/commit/1bdc76598a12bc9c4831de0def4da141908599df))

## [1.5.1](https://github.com/krypsis-io/.github/compare/v1.5.0...v1.5.1) (2026-03-19)


### Bug Fixes

* pin scorecard-action to v2.4.3 ([#6](https://github.com/krypsis-io/.github/issues/6)) ([6785415](https://github.com/krypsis-io/.github/commit/6785415118f11f24f1a29f4cc247b476de92406f))

# [1.5.0](https://github.com/krypsis-io/.github/compare/v1.4.0...v1.5.0) (2026-03-19)


### Features

* add reusable OpenSSF Scorecard workflow ([#5](https://github.com/krypsis-io/.github/issues/5)) ([5b69976](https://github.com/krypsis-io/.github/commit/5b6997646658146953d52205e809e62ae0459b47))

# [1.4.0](https://github.com/krypsis-io/.github/compare/v1.3.0...v1.4.0) (2026-03-19)


### Features

* add optional Docker Hub publishing to container build workflow ([#4](https://github.com/krypsis-io/.github/issues/4)) ([ac16452](https://github.com/krypsis-io/.github/commit/ac164521e1ae6ca88b4a4de43c93cd2709763d61))

# [1.3.0](https://github.com/krypsis-io/.github/compare/v1.2.1...v1.3.0) (2026-03-18)


### Bug Fixes

* use env var check for app credentials instead of secrets context ([#3](https://github.com/krypsis-io/.github/issues/3)) ([2f46251](https://github.com/krypsis-io/.github/commit/2f46251c3e730de758b945f8ed5e1b0ec61d2d49))


### Features

* support GitHub App token for triggering downstream workflows ([#2](https://github.com/krypsis-io/.github/issues/2)) ([2b1360b](https://github.com/krypsis-io/.github/commit/2b1360b800dc67e120d286c122480ec0a37a64df))

## [1.2.1](https://github.com/krypsis-io/.github/compare/v1.2.0...v1.2.1) (2026-03-16)


### Bug Fixes

* **release:** use single Trivy step for SBOM dependency submission ([1e8b592](https://github.com/krypsis-io/.github/commit/1e8b5920fa72c05beb9fd7ba43495c4fd0d38c2d))

# [1.2.0](https://github.com/krypsis-io/.github/compare/v1.1.2...v1.2.0) (2026-03-16)


### Features

* add container image cleanup workflow for deleted branches ([1e1869c](https://github.com/krypsis-io/.github/commit/1e1869c3e15699a9da93072989d5762ed8a7779a))

## [1.1.2](https://github.com/krypsis-io/.github/compare/v1.1.1...v1.1.2) (2026-03-16)


### Bug Fixes

* **release:** disable go cache when go.sum missing ([2d3a59b](https://github.com/krypsis-io/.github/commit/2d3a59bbda43924b91f5596e76c87c53782efada))

## [1.1.1](https://github.com/krypsis-io/.github/compare/v1.1.0...v1.1.1) (2026-03-16)


### Bug Fixes

* **release:** bump setup-go to v6, sbom-action to v0.23.1 ([8adfbdf](https://github.com/krypsis-io/.github/commit/8adfbdfd8f5aea63f66ae0d8f250cff35d885bd4))

# [1.1.0](https://github.com/krypsis-io/.github/compare/v1.0.0...v1.1.0) (2026-03-16)


### Bug Fixes

* **container-build:** add docker login for cosign signature push ([ccebc90](https://github.com/krypsis-io/.github/commit/ccebc90003203710b82ced067d5801e30aaa64e6))
* **container-build:** install cosign, sign by digest via --digestfile ([643d653](https://github.com/krypsis-io/.github/commit/643d653f6720b9c4cdaae1a4637b781384ee35b8))
* **container-build:** use ubuntu-24.04-arm runner label ([d8b76ef](https://github.com/krypsis-io/.github/commit/d8b76ef90a2651f74cc2a281089dc8b0ea83d846))
* detect new releases via tag comparison, gate features for private repos ([b7c20e1](https://github.com/krypsis-io/.github/commit/b7c20e16f786c5e891bfd12a8516e7cf3bf25ac5))
* install QEMU for cross-platform container builds ([9479417](https://github.com/krypsis-io/.github/commit/94794173e4ca6e1915470bc565f885ca80b66269))
* remove top-level permissions from reusable workflows ([38d5abd](https://github.com/krypsis-io/.github/commit/38d5abd624bf35bec48371fd495f5657549c9d03))


### Features

* add Renovate config for GitHub Actions version updates ([0a02387](https://github.com/krypsis-io/.github/commit/0a0238705660fa6a0ca9c8bef60bcbce3d88d500))
* **container-build:** add cosign keyless signing ([b65ef70](https://github.com/krypsis-io/.github/commit/b65ef70c652e7b3fae54f86737171f6e93693cdb))
* **container-build:** use native ARM runners with QEMU fallback ([c7b1cb4](https://github.com/krypsis-io/.github/commit/c7b1cb43e6078241edbf2fc2a39d5deca4089435))
* **release:** surface outputs for downstream job chaining ([a4b8543](https://github.com/krypsis-io/.github/commit/a4b8543c04c98e19a51a3d7b876e5f79d810fcb3))
* support release and push triggers for container builds ([441ed9f](https://github.com/krypsis-io/.github/commit/441ed9f0ae48edde8c5f666e358eeff90b9b30fb))
* tag container builds with branch name for PRs ([a29ef44](https://github.com/krypsis-io/.github/commit/a29ef448a02b3126064efc5d025268e9fbb2b1d9))

# 1.0.0 (2026-03-16)


### Features

* add Go binary builds to release, add Buildah container workflow ([d7456c2](https://github.com/krypsis-io/.github/commit/d7456c25f633f84a98bcb3f8a4e845d84dab9fe3))
* add shared reusable GitHub Actions workflows ([8f5252b](https://github.com/krypsis-io/.github/commit/8f5252b3f95b5a9ea928f05a675bfa7b3a75996a))
