# .github

Shared reusable GitHub Actions workflows. Designed for use by `krypsis-io` repos but fully generic — private forks (mirrors) can use these workflows by replacing `krypsis-io` with their own org in the `uses:` references below.

All actions are SHA-pinned. Shell injection mitigations applied (env vars instead of direct `${{ }}` interpolation in `run:` blocks).

`release.yml` and `semgrep.yml` install their toolchains (semantic-release, Semgrep) from lockfiles in this repo. They check out `krypsis-io/.github` at the commit the caller's `uses:` resolved to, read from the `job.workflow_sha` context, so pinning the `uses:` ref to a SHA also pins the toolchain. The repository is public, so neither workflow needs extra permissions or secrets from the caller. Those contexts are not available on GitHub Enterprise Server, where both workflows fail at the toolchain step rather than fall back to the default branch.

## Available Workflows

| Workflow | Description | Key Inputs |
|----------|-------------|------------|
| `release.yml` | Semantic-release with SBOM generation | `node-version`, `generate-sbom` |
| `release-please.yml` | release-please with a reviewable Release PR and pre-1.0 bump control | `release-type`, `bump-minor-pre-major`, `generate-sbom` |
| `goreleaser.yml` | GoReleaser binary builds on release | `go-version-file` |
| `npm-publish.yml` | npm publish with trusted publishing (OIDC) and provenance; skips versions already on npm | `packages`, `ref`, `build-command`, `dist-tag`, `dry-run` |
| `container-build.yml` | Buildah multi-arch container build, push & cosign signing | `dockerfile`, `platforms`, `dockerhub-image` |
| `cleanup-container.yml` | Delete branch-tagged container images on branch deletion | `image-name`, `registry` |
| `sign-release-assets.yml` | Keyless cosign signatures for files attached to an existing GitHub Release | `tag`, `files`, `bundle-suffix` |
| `dependency-review.yml` | PR dependency change review | `fail-on-severity` |
| `trivy.yml` | Filesystem vulnerability scan | `severity`, `scan-type` |
| `semgrep.yml` | Static analysis that reports findings in PR comments (and the job summary) without changing the branch. Scans the PR head, including fork PRs | `semgrep-config` |
| `scorecard.yml` | OpenSSF Scorecard analysis with SARIF upload | `publish-results` |
| `cleanup-preview.yml` | Vercel preview deployment cleanup | `production-keep-count` |
| `renovate.yml` | Self-hosted Renovate dependency updates | `dry-run`, `log-level` |
| `sync-upstream.yml` | Auto-sync private mirrors from upstream | _(schedule/manual)_ |

## Usage

Create thin caller workflows in your repo.

### PR checks

```yaml
# .github/workflows/pr.yml
name: PR
on:
  pull_request:
    branches: [main]
permissions:
  contents: read
  issues: write
  pull-requests: write
jobs:
  dependency-review:
    uses: krypsis-io/.github/.github/workflows/dependency-review.yml@main
  trivy:
    uses: krypsis-io/.github/.github/workflows/trivy.yml@main
  semgrep:
    uses: krypsis-io/.github/.github/workflows/semgrep.yml@main
```

### Release

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
permissions:
  contents: write
  issues: write
  pull-requests: write
jobs:
  release:
    uses: krypsis-io/.github/.github/workflows/release.yml@main
    secrets:
      APP_CLIENT_ID: ${{ secrets.APP_CLIENT_ID }}
      APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}
```

Runs semantic-release to determine version bumps from conventional commits, generates SBOM via Trivy, and creates a GitHub release. App credentials are optional — falls back to `GITHUB_TOKEN`.

### Release (release-please)

An alternative to `release.yml`. Both are supported; pick one per repo.

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
permissions:
  contents: write
  issues: write
  pull-requests: write
jobs:
  release:
    uses: krypsis-io/.github/.github/workflows/release-please.yml@main
    with:
      release-type: go
    secrets:
      APP_CLIENT_ID: ${{ secrets.APP_CLIENT_ID }}
      APP_PRIVATE_KEY: ${{ secrets.APP_PRIVATE_KEY }}
```

Releases are two-phase. A push to the target branch opens or updates a **Release PR** whose title carries the pending version and whose body is the pending changelog. Nothing is tagged until you merge it, so the version is reviewable before it exists.

Choose this over `release.yml` when either matters:

- **The version needs a review gate.** semantic-release tags on merge to `main`, so a `BREAKING CHANGE:` footer buried in a squashed PR body bumps the major with no chance to catch it.
- **The repo is pre-1.0 and should stay there.** `bump-minor-pre-major` (default `true`) maps a breaking change onto a minor bump while the version is `0.x`. semantic-release has no equivalent and will promote `0.x` straight to `1.0.0`.

Outputs match `release.yml` (`new-release-published`, `new-release-version`), so downstream jobs like `container-build.yml` need no changes — they just fire on the run that merges the Release PR rather than on the feature merge. Two extra outputs are available: `new-release-tag` and `release-pr-created`.

#### Configuration

release-please reads `release-please-config.json` and `.release-please-manifest.json` **from the branch over the GitHub API**, not from the workflow's checkout, so both must be committed. On first run this workflow writes them for you from the org defaults, seeding the manifest from the repo's newest `v*` tag so an existing version line continues rather than restarting at `0.0.0`. After that the repo owns both files and may override any key; the `with:` inputs only ever affect bootstrap. Set `bootstrap-config: false` to require the repo to supply them itself.

Note that `release-type` is passed to bootstrap only and is deliberately **not** forwarded to the action — supplying it there would switch release-please to `Manifest.fromConfig()`, which ignores the committed config file entirely, and `bump-minor-pre-major` exists nowhere but that file.

#### GitHub App permissions

App credentials are effectively required here, unlike `release.yml`: the default `GITHUB_TOKEN` cannot trigger downstream workflows when the Release PR merges, so a `release: published` consumer such as `goreleaser.yml` would never fire.

The App needs more than `release.yml` did. semantic-release only ever pushed commits and tags, so a `Contents`-only App was sufficient; release-please additionally opens and labels a PR:

| App permission | Why |
|----------------|-----|
| `Contents: Read and write` | Push the release branch, create tags and releases, commit the bootstrap files |
| `Pull requests: Read and write` | Open and update the Release PR, and apply the `autorelease: pending` / `autorelease: tagged` labels |

`Issues` is **not** required. Labelling goes through the issues endpoint, but GitHub resolves the required fine-grained permission by target type, so labelling a pull request needs `Pull requests: write`. Requesting `issues` from an installation that was never granted it fails token minting with a `422`.

Granting `Contents` alone fails partway through, after the release branch already exists:

```text
✔ Successfully updated reference release-please--branches--main to <sha>
##[error]release-please failed: Resource not accessible by integration
         https://docs.github.com/rest/pulls/pulls#create-a-pull-request
```

Grant the permissions at `https://github.com/settings/apps/<app-slug>/permissions`, then approve the pending permission request on each installation at `https://github.com/settings/installations` — the grant does not take effect until the installation accepts it.

The job-level `permissions:` block in the caller does not help here. When the App token is present it supersedes `GITHUB_TOKEN`, and the App's own permissions govern.

The workflow mints the token with `permission-contents` and `permission-pull-requests` set to `write` and nothing else, so an App that holds broader permissions for other workflows does not pass them to this job. The trade-off is that requesting a permission the installation lacks fails token minting immediately with `The permissions requested are not granted to this installation`. That is the better failure — it happens before anything is written, rather than surfacing as `Resource not accessible by integration` once the release branch already exists.

The checkout runs with `persist-credentials: false`. The bootstrap step, the only one that pushes, authenticates that push on its own; nothing else in the job needs a git credential, since release-please works entirely over the API.

#### Changelog structure

New entries are inserted by matching this regex against the existing file:

```js
const DEFAULT_VERSION_HEADER_REGEX = '\n###? v?[0-9[]';
```

Note the leading `\n`. **A version heading on the very first line of the file has no newline before it and will not match**, so the new entry is inserted before the *second* heading instead of at the top — silently, and only visibly wrong once you have two entries.

A `CHANGELOG.md` must therefore start with a title line. release-please writes `# Changelog` when it creates the file itself; keep it:

```markdown
# Changelog

## [0.4.0](...) (2026-08-02)
...
```

This matters when migrating a repo off `release.yml`. semantic-release writes its newest entry at line 1 with no title, and formats minor/major entries as `#` rather than `##`. Before the first release-please run, prepend `# Changelog` and normalise any `# [x.y.z]` headings to `## [x.y.z]` — the regex only matches `##` or `###`.

Sections come from `changelog-sections`. Types default to hidden unless listed with `"hidden": false`, and **un-hiding a type also makes it release-triggering** — with the config below, a `ci:`-only change cuts a patch release, which is not the default behaviour.

#### Common config overrides

Everything below is a key in the repo's `release-please-config.json`. Root-level keys apply to all packages; per-package keys go under `packages["."]`.

| Key | Level | Effect |
|-----|-------|--------|
| `bump-minor-pre-major` | root | While `0.x`, a breaking change bumps minor instead of promoting to `1.0.0`. Org default `true`. |
| `bump-patch-for-minor-pre-major` | root | While `0.x`, a `feat` bumps patch instead of minor. Org default `false`. |
| `pull-request-title-pattern` | root | Release PR title. Org default `chore: release ${version}`; upstream default is `chore(${scope}): release ${version}`. |
| `pull-request-header` | root | First line of the Release PR body. Org default replaces upstream's `:robot: I have created a release *beep* *boop*`. |
| `pull-request-footer` | root | Last line of the body. Left at the upstream "generated with Release Please" credit. |
| `changelog-sections` | root | Section names, ordering, and which commit types appear at all. |
| `release-as` | package | Force an exact next version, ignoring what the commits imply. |
| `extra-files` | package | Stamp the version into arbitrary files. |
| `changelog-path` | package | Defaults to `CHANGELOG.md`. |

```json
{
  "$schema": "https://raw.githubusercontent.com/googleapis/release-please/main/schemas/config.json",
  "bump-minor-pre-major": true,
  "bump-patch-for-minor-pre-major": false,
  "pull-request-title-pattern": "chore: release ${version}",
  "pull-request-header": "Release notes below. Merge this PR to tag the release and publish it.",
  "changelog-sections": [
    { "type": "feat", "section": "Features" },
    { "type": "fix", "section": "Bug Fixes" },
    { "type": "perf", "section": "Performance" },
    { "type": "ci", "section": "CI/CD", "hidden": false },
    { "type": "docs", "section": "Documentation", "hidden": false },
    { "type": "chore", "section": "Chores", "hidden": true }
  ],
  "packages": {
    ".": {
      "release-type": "go",
      "changelog-path": "CHANGELOG.md",
      "extra-files": [{ "type": "generic", "path": "main.go" }]
    }
  }
}
```

`extra-files` with the `generic` updater rewrites any line carrying an `x-release-please-version` annotation, which covers the usual Go and shell cases:

```go
var version = "0.4.0" // x-release-please-version
```

#### Which commit types cut a release, and at what level

The bump level is fixed. `DefaultVersioningStrategy.determineReleaseType` special-cases only two things — a breaking change and `feat`/`feature` — and everything else that reaches it falls through to a patch:

| Commit | Bump | Pre-1.0 override |
|--------|------|------------------|
| breaking change | major | minor, with `bump-minor-pre-major` |
| `feat` / `feature` | minor | patch, with `bump-patch-for-minor-pre-major` |
| any other visible type | patch | — |

What *is* configurable is whether a type reaches the strategy at all, via `hidden` in `changelog-sections`. Un-hiding a type makes it release-triggering at patch level; hiding it means those commits never cut a release. So `docs` producing a patch bump is achievable, `docs` producing a minor bump is not.

This cuts both ways — un-hiding a type purely to get it into the changelog also makes it release-triggering, which is rarely what you meant. Verified: with `docs` un-hidden, a lone `docs:` commit took `0.10.1` to `0.10.2`.

There is also a `versioning` key, settable at the root or under a package (the package value wins, falling back to the root). It selects the whole strategy rather than mapping individual types: `default`, `always-bump-patch`, `always-bump-minor`, `always-bump-major`, `service-pack`, `prerelease`. The schema types it as a bare string with no enum, so an editor will accept the key but will not catch a misspelled value.

Note the config key is `versioning`, not `versioning-strategy` — the latter is the CLI flag name and is silently ignored in `release-please-config.json`.

**Commit types are not a fixed vocabulary.** `filterCommits` matches `commit.type` as a plain string against the types in `changelog-sections`, and your `changelog-sections` replaces the built-in list rather than extending it. So a type that release-please has never heard of works: give it a `section` and `hidden: false` and it gets its own changelog heading and triggers a patch release. Verified with a `deps:` type — absent from `DEFAULT_CHANGELOG_SECTIONS` — which rendered under `### Dependencies` and took `0.10.2` to `0.10.3`.

This is the clean way to keep dependency bumps out of `Bug Fixes`. Point Renovate at a dedicated type rather than folding it into `fix`:

```jsonc
// renovate.json — production deps get their own type, dev deps stay silent
{
  "packageRules": [
    { "matchDepTypes": ["dependencies"],
      "semanticCommitType": "deps", "semanticCommitScope": null },
    { "matchDepTypes": ["devDependencies"], "semanticCommitType": "chore" }
  ]
}
```

```jsonc
// release-please-config.json
{ "type": "deps", "section": "Dependencies", "hidden": false }
```

Keep `chore` hidden. Type matching ignores scope, so un-hiding `chore` to catch `chore(deps)` also catches every other chore in the repo — automated schema dumps and housekeeping commits included.

**The header and footer are not templated.** `${version}` is substituted in `pull-request-title-pattern` but not in `pull-request-header` or `pull-request-footer`, which are emitted verbatim (`PullRequestBody.toString`) — put a literal `${version}` in the header and that is exactly what renders. The version is already visible in the PR title and in the changelog heading inside the body. Both also fall back to the upstream default on any falsy value (`options?.header || DEFAULT_HEADER`), so `""` restores the robot text rather than suppressing it — verified against `workflow-test`, where an empty header rendered `:robot: I have created a release *beep* *boop*`. Use a short string instead.

**`release-as` is sticky.** It forces that exact version on *every* subsequent run, including after that version is already tagged — you get a fresh Release PR proposing a version that exists. Remove the key once the forced release is cut; the next run then recovers to a computed version on its own.

Pushing more commits while a Release PR is open **updates that PR in place** rather than opening another, so the open PR always reflects the full set of unreleased changes.

### npm publish (after release-please)

```yaml
# .github/workflows/release.yml (add to the release-please caller)
jobs:
  release:
    uses: krypsis-io/.github/.github/workflows/release-please.yml@main
    # ...
  npm:
    needs: release
    if: needs.release.outputs.new-release-published == 'true'
    permissions:
      contents: read
      id-token: write
    uses: krypsis-io/.github/.github/workflows/npm-publish.yml@main
    with:
      ref: ${{ needs.release.outputs.new-release-tag }}
      packages: packages/sdk packages/cli
      bun-version: "1.4.4"
      install-command: bun install --frozen-lockfile
      build-command: bun run build
```

Before the first run, each package must already exist on npm. On npmjs.com, open the package → Settings → Trusted publisher, and add GitHub Actions with the **caller** repository and the **caller** workflow file (here `release.yml`). No `NPM_TOKEN` secret is used.

- Each package's `package.json` needs a `repository` field naming the caller repository (for example `"repository": { "type": "git", "url": "git+https://github.com/OWNER/REPO.git", "directory": "packages/sdk" }`). The workflow always requests provenance, and npm rejects a provenance publish whose repository metadata doesn't match the repository that built it.
- Under **Allowed actions**, select direct **`npm publish`**. Trusted publishers created since September 2026 allow only `npm stage publish` by default, and this workflow publishes directly, so without it the first run fails with a 403.
- Add the trusted publisher shortly before the first release: npm expires a new trusted publisher that has not published within a few days.
- `ref` must resolve to the commit that triggered the run (for example the tag release-please just created on the merged release commit), because npm's provenance names that commit. The workflow fails on a mismatch. Versions containing a `-` publish under the `next` dist-tag unless `dist-tag` is set.

### GoReleaser (Go projects)

```yaml
# .github/workflows/goreleaser.yml
name: GoReleaser
on:
  release:
    types: [published]
permissions:
  contents: write
jobs:
  goreleaser:
    uses: krypsis-io/.github/.github/workflows/goreleaser.yml@main
```

Requires a `.goreleaser.yml` in the repo root. Builds multi-arch Go binaries and uploads them to the GitHub release created by semantic-release.

Example `.goreleaser.yml`:

```yaml
version: 2
project_name: my-tool
builds:
  - main: ./cmd/my-tool
    binary: my-tool
    env:
      - CGO_ENABLED=0
    goos: [linux, darwin]
    goarch: [amd64, arm64]
    ldflags:
      - -s -w
      - -X main.version={{ .Version }}
      - -X main.commit={{ .ShortCommit }}
      - -X main.date={{ .Date }}
archives:
  - format: tar.gz
    name_template: "{{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}"
checksum:
  name_template: checksums.txt
changelog:
  disable: true
```

### Container build (Buildah)

```yaml
# .github/workflows/container-build.yml
name: Container Build
on:
  release:
    types: [published]
permissions:
  contents: read
  packages: write
  id-token: write
jobs:
  build:
    uses: krypsis-io/.github/.github/workflows/container-build.yml@main
    with:
      dockerfile: deploy/docker/Dockerfile
      platforms: linux/amd64,linux/arm64
```

Rootless Buildah build, multi-arch manifest, pushes to GHCR, and signs with cosign.

A version tag, with or without a leading `v` (`v1.2.3`, `1.2.3`, `1.2.3-rc.1`), is pushed as that tag and `latest`. Pull requests and branch pushes push the sanitized branch name (`refs/heads/main` → `:main`). Any other ref, including a tag with `+build` metadata, pushes `sha-<short sha>`.

The caller must grant `contents: read`, `packages: write` and `id-token: write` (the last for the keyless cosign signature). Each job in the workflow asks only for the subset it uses.

`build-args` takes one `KEY=VALUE` per line, and each line is passed to buildah as a single argument. Spaces in a value need no quoting; a value wrapped in matching quotes (`KEY="a b"`) has them removed. Nothing else is expanded, so `$VAR` stays literal: use a `${{ }}` expression in the caller instead.

Each per-platform build job times out after `build-timeout-minutes` (default 120). The other jobs have fixed, shorter timeouts.

#### With Docker Hub

```yaml
jobs:
  build:
    uses: krypsis-io/.github/.github/workflows/container-build.yml@main
    with:
      dockerfile: deploy/docker/Dockerfile
      platforms: linux/amd64,linux/arm64
      dockerhub-image: docker.io/user/repo
    secrets:
      DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
      DOCKERHUB_TOKEN: ${{ secrets.DOCKERHUB_TOKEN }}
```

#### Prereleases

By default a prerelease is tagged `latest` like any other release. Set `latest-on-prerelease: false` to push only its version tag (on GHCR and Docker Hub alike), so `latest` keeps pointing at the newest stable release:

```yaml
jobs:
  build:
    uses: krypsis-io/.github/.github/workflows/container-build.yml@main
    with:
      latest-on-prerelease: false
```

A release tag counts as a prerelease when its version has a `-` suffix (`1.2.3-rc.1`, `v2.0.0-beta.1`) or when the run was triggered by a GitHub Release marked as a prerelease.

### Container cleanup

```yaml
# .github/workflows/cleanup-container.yml
name: Cleanup Container Images
on:
  delete:
jobs:
  cleanup:
    if: github.event.ref_type == 'branch'
    uses: krypsis-io/.github/.github/workflows/cleanup-container.yml@main
```

Deletes branch-tagged container images from GHCR when a branch is deleted.

### Sign release assets

Signs files that are already attached to a GitHub Release with keyless cosign, and attaches one Sigstore bundle per file (`<file>.sigstore.json`) to the same release. Sign a checksum file, such as the default `SHA256SUMS`, and that one signature covers every file it lists.

```yaml
# .github/workflows/binaries.yml
name: Binaries
on:
  release:
    types: [published]
permissions:
  contents: read
jobs:
  build:
    # ... builds the files and uploads them, with SHA256SUMS, to the release
  sign:
    needs: build
    permissions:
      contents: write
      id-token: write
    uses: krypsis-io/.github/.github/workflows/sign-release-assets.yml@main
    with:
      tag: ${{ github.event.release.tag_name }}
```

| Input | Default | Description |
|-------|---------|-------------|
| `tag` | _(required)_ | Tag of the existing release. The workflow fails if the tag has no release; it never creates one. |
| `files` | `SHA256SUMS` | Newline-separated asset names to sign. Exact names only: letters, digits, `.`, `_`, `+`, `-`, with no paths or wildcards. The workflow fails if any is missing from the release, listed twice, or equal to another listed name plus `bundle-suffix` (its bundle would overwrite that asset). |
| `bundle-suffix` | `.sigstore.json` | Appended to each asset name to name its bundle. |

The calling job must grant `contents: write` (download and upload release assets) and `id-token: write` (the keyless signature). The workflow checks out nothing. Bundles are uploaded with `--clobber`, so a re-run replaces them. Each bundle is verified before upload, and the job summary shows the certificate identity.

#### Verifying a download

For a reusable workflow, the certificate identity is **this shared workflow at the ref the caller used**, not the caller's workflow. The calling repository is recorded separately, so check it with `--certificate-github-workflow-repository`:

```sh
cosign verify-blob SHA256SUMS \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity 'https://github.com/krypsis-io/.github/.github/workflows/sign-release-assets.yml@<ref>' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository OWNER/REPO \
  && sha256sum -c --ignore-missing SHA256SUMS   # macOS: shasum -a 256 -c
```

The `&&` matters: the checksum check proves a download matches `SHA256SUMS`, but only the signature check proves `SHA256SUMS` itself is genuine. Run as two separate commands, a failed signature check can scroll past while the checksum check still prints `OK` against a tampered `SHA256SUMS`.

`<ref>` is exactly what follows `@` in the caller's `uses:` line, expanded: `refs/heads/main` for `@main`, `refs/tags/v1.12.0` for `@v1.12.0`, or the full 40-character commit sha when pinned by sha. To publish one command that survives pin bumps, match the path and keep the repository check:

```sh
  --certificate-identity-regexp '^https://github\.com/krypsis-io/\.github/\.github/workflows/sign-release-assets\.yml@'
```

Add `--certificate-github-workflow-ref refs/tags/<tag>` to also require that the signature came from the run for that release tag. A private mirror signs as its own org (`your-org/.github/...`), so use that in the identity.

### OpenSSF Scorecard

```yaml
# .github/workflows/scorecard.yml
name: Scorecard
on:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1"
permissions:
  contents: read
  security-events: write
  id-token: write
  actions: read
jobs:
  scorecard:
    uses: krypsis-io/.github/.github/workflows/scorecard.yml@main
```

### Vercel cleanup

```yaml
# .github/workflows/cleanup-preview.yml
name: Cleanup Deployments
on:
  pull_request:
    types: [closed]
jobs:
  cleanup:
    uses: krypsis-io/.github/.github/workflows/cleanup-preview.yml@main
    secrets:
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
```

### Renovate (self-hosted)

For orgs that prefer not to use the public Renovate GitHub App (e.g., to avoid private repo access by third parties), this workflow runs Renovate entirely within your own GitHub Actions runner.

```yaml
# .github/workflows/renovate.yml
name: Renovate
on:
  schedule:
    - cron: "0 4 * * *"
  workflow_dispatch:
jobs:
  renovate:
    uses: krypsis-io/.github/.github/workflows/renovate.yml@main
    secrets: inherit
```

**How it works:**

- When run from a `.github` repo, Renovate autodiscovers all repos in the org (excluding `.github` itself)
- When called from a single repo, it scans only that repo
- Repos without a Renovate config receive an onboarding PR
- Skipped in `krypsis-io/.github` — only activates in downstream orgs

**GitHub App permissions required:**

The app referenced by `APP_CLIENT_ID` / `APP_PRIVATE_KEY` must have these **repository permissions**:

| Permission | Access | Why |
|------------|--------|-----|
| Contents | Read & Write | Read dependency files, create update branches |
| Pull requests | Read & Write | Open and manage dependency update PRs |
| Issues | Read & Write | Onboarding issues and dependency notices |
| Checks | Read | Read CI status before automerging |
| Metadata | Read | Repository discovery (always granted) |

The app must be installed on every repo Renovate should manage.

### Upstream sync (private mirrors)

The `sync-upstream.yml` workflow automatically keeps private mirrors in sync with this repo. It runs weekly (Mondays at 6am UTC) and supports manual trigger.

- Skipped in the upstream repo (`krypsis-io/.github`) — only activates in mirrors
- Uses `git reset --hard` and force push to ensure the mirror is an exact copy of upstream
- Requires a GitHub App token (`APP_CLIENT_ID` and `APP_PRIVATE_KEY` secrets) with Contents and Workflows write permissions to push workflow file changes

No configuration needed — it's included automatically when you mirror the repo.

## Private mirrors

GitHub doesn't allow private forks of public repos. To use these workflows in a private org, create a mirror:

```bash
# 1. Create an empty private repo in your org
gh repo create your-org/.github --private --description "Shared GitHub Actions workflows"

# 2. Bare clone and mirror push
git clone --bare https://github.com/krypsis-io/.github.git /tmp/.github-bare
cd /tmp/.github-bare
git push --mirror https://github.com/your-org/.github.git
rm -rf /tmp/.github-bare

# 3. Clone a working copy and add upstream for manual syncs
gh repo clone your-org/.github /tmp/.github
cd /tmp/.github
git remote add upstream https://github.com/krypsis-io/.github.git
```

Your repos then reference the mirror instead of the upstream:

```yaml
jobs:
  release:
    uses: your-org/.github/.github/workflows/release.yml@main
```

The sync and Renovate workflows require a GitHub App installed on your org. At minimum it needs **Contents** and **Workflows** write permissions (sync), plus **Pull requests**, **Issues**, and **Checks** read permissions (Renovate). Add the app credentials as repo secrets:

- `APP_CLIENT_ID` — the GitHub App's Client ID
- `APP_PRIVATE_KEY` — the GitHub App's private key (`.pem` file contents)

The included `sync-upstream.yml` workflow will keep the mirror up to date automatically (weekly on Mondays). You can also trigger it manually from the Actions tab.

> **Note:** The sync does a hard reset to upstream, so any changes made directly to the mirror's `.github` repo will be overwritten. Place org-specific workflows in individual repos instead.

`release.yml` and `semgrep.yml` fetch their toolchain lockfiles from public `krypsis-io/.github` at the mirror commit that the caller's `uses:` resolved to. This works because the mirror keeps upstream's commit SHAs, so callers of a private mirror need no token to read the mirror. A commit made only in the mirror does not exist upstream, so those two workflows fail at the toolchain checkout when called at that commit.

## Private repo compatibility

Workflows that require public repo features are automatically gated:

| Workflow | Behavior in private repos |
|----------|--------------------------|
| `dependency-review.yml` | Skipped |
| `release.yml` (SBOM step) | Skipped |
| `release-please.yml` (SBOM step) | Skipped |
| `scorecard.yml` | Skipped |
| `release-self.yml` | Skipped (only runs in `krypsis-io/.github`) |

All other workflows work in both public and private repos.

## Overriding Defaults

All workflows accept optional inputs with sensible defaults:

```yaml
jobs:
  scan:
    uses: krypsis-io/.github/.github/workflows/trivy.yml@main
    with:
      severity: "CRITICAL"
```

## Testing Changes

1. Push to a feature branch in this repo
2. Point a consuming repo at the branch: `@my-branch` instead of `@main`
3. Open a PR in the consuming repo to trigger it
4. After validating, merge here, revert the consuming repo back to `@main`
