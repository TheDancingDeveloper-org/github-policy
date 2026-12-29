# Release standard

How a repository in TheDancingDeveloper-org cuts a release. It extends the CI
guardrails in [README.md](README.md): rules `CI-21`, `CI-22` and `CI-24` in
[`rules.yaml`](rules.yaml) are the machine-checked part, and this document is
the written part. **rustnzb is the reference implementation** (operator
decision, 2026-12-28); rustTorrent is the second repository brought under it.

Status: the `REL-*` rules below are written policy. They are not yet checks in
`ci-auditor`; the survey at the end records where each repository stands.

## The rules

| ID | Area | Rule |
|---|---|---|
| REL-01 | tags | A release is a `v*` tag on a commit reachable from `main`. There are no release branches. The release workflow checks reachability before it builds. |
| REL-02 | version | Tags are `vX.Y.Z` (stable) or `vX.Y.Z-{alpha,beta,rc}.N` (pre-release). The tag equals `v` + the version in the repository's single version source, and the release workflow fails when it does not. |
| REL-03 | version | Versions are bumped once, in the release PR or at tag time. A feature PR never bumps a version. A release PR carries the bump, the assembled changelog and the notes file, and no feature work. |
| REL-04 | channels | A pre-release tag publishes the immutable `:<tag>` image and the moving `:beta`, and a GitHub pre-release. It never moves `:latest`. A stable tag publishes `:<tag>` and `:latest`. Every build also gets an immutable `:sha-<commit>`. |
| REL-05 | promotion | Stable normally comes from a soaked pre-release through a manual `promote-release.yml` (`workflow_dispatch`, input `beta_tag`). The image is copied **by digest**, never rebuilt, and the copy is verified. A stable tag pushed directly is allowed as a hotfix. |
| REL-06 | changelog | A PR does not edit `CHANGELOG.md`. It adds a fragment `changes/<key>.md` (a repository that already has `changelog.d/` keeps it). The release PR groups the fragments under `## [X.Y.Z] - YYYY-MM-DD` and deletes them, never `changes/README.md`. |
| REL-07 | notes | Release notes are a checked-in `docs/releases/<tag>.md`, used verbatim as the GitHub release body. Generated notes are the fallback only. |
| REL-08 | notes | Each entry in the notes, and in the `CHANGELOG.md` section they are built from, links the pull request and the commits that made it, as full URLs. |
| REL-09 | artefacts | Release assets are named `<product>-<tag>-<target>.<ext>` and listed in `SHA256SUMS-<tag>.txt`. The checksum file is verified before anything is published. |
| REL-10 | signing | `SHA256SUMS-<tag>.txt` is signed keyless with cosign from the release workflow's OIDC identity (`.sig` and `.pem` on the release). Binary assets carry a build-provenance attestation. An SBOM ships with the release. |
| REL-11 | container | The release image is multi-architecture (`linux/amd64`, `linux/arm64`), built once, pushed with max-mode provenance and an SBOM, and signed keyless by digest. |
| REL-12 | dry run | A release dry run (the same build, nothing published, signed with real keys or attested) runs on every PR that touches the release workflows, packaging or release scripts, and on `workflow_dispatch`. Run it on `main` before cutting a tag when the release path changed since the last tag. A tag is never the first run of the release build. See "Nightly dry runs" below. |
| REL-13 | permissions | Workflows default to `contents: read`. `id-token: write`, `attestations: write`, `packages: write` and `contents: write` are granted per job, only to the job that signs or publishes. Publishing jobs use the `publish` runner class (CI-06). |
| REL-14 | analysis | CodeQL runs when a release build is cut and at no other time, and never gates the build (CI-24). |
| REL-15 | rollback | A published tag is never moved or replaced. Revert on `main` and release a new patch version. |
| REL-16 | docs | The repository documents its release process in a `RELEASING.md` (root or `docs/`): channels, promotion, the checklist, notes and rollback. `CONTRIBUTING.md` names the fragment rule and the version rule. |

### Nightly dry runs

`CI-21` and `CI-22` ask for a nightly dry run on `main`. The operator removed
every nightly schedule on 2026-12-18 (this repository #22, rustnzb #367,
rustTorrent #417 for the remaining crons), so no repository can meet them as
written. REL-12 is the rule in force: the PR path trigger plus a manual dry
run before a tag. `CI-21`, `CI-22` and `templates/release-dry-run-stub.yml`
still describe the schedule and need a follow-up change to match; until then
they report against every repository that tags.

### Approvals

Neither reference repository uses a GitHub environment or a tag ruleset. The
gate is the reviewed release PR, plus who can push a `v*` tag or dispatch
`promote-release.yml`. Adding a protected `release` environment or a tag
ruleset is an open operator decision, not part of this standard yet.

## Recorded exceptions

An exception is a difference that stays. It has a reason, and it is listed
here so the next audit does not raise it again.

| Repo | Exception | Reason |
|---|---|---|
| rustnzb | `resign-release.yml`: a manual workflow that signs the checksum file and adds SBOMs to an already-published stable release. | Backfill for releases promoted before `promote-release.yml` signed its assets (v1.7.0). Keyless signing needs the workflow's OIDC identity, so it can't be done from a workstation. |
| rustnzb | `macos-dmg.yml` on the hosted `macos-15` runner; dmgs are unsigned, not notarised and kept as workflow artefacts, not release assets. | The runner pool has no Mac. Not signing is a decision; no Apple identity or secret is held. Runner exception recorded in #25. |
| rustnzb | The image is also copied by digest to a rollback registry and to the old public GHCR namespace. | Rollback source, and users still pulling from the old namespace. |
| rustnzb | Package-manager manifests (Homebrew, Scoop, winget) are rendered by CI and submitted by the operator. | Decision: CI publishes nothing to package managers. |
| rustnzb | The standalone `nzb-*` crates are published to crates.io from their own repositories with their own version numbers. | They are separate packages with their own consumers. |
| rustTorrent | Windows executables and the MSI are Authenticode-signed; the desktop client is built on a self-hosted Windows runner. | It ships a native Windows desktop client; the DirectX shaders can't be cross-compiled. |
| rustTorrent | The image is published by `container.yml`, not by `release.yml`, and `main` also publishes `:staging`. | The same workflow builds the dev image and runs the merge-queue container smoke. |
| rustTorrent | Assets are also mirrored to a download host, and stable releases are submitted to AUR, Homebrew and winget by the `submit` job. | The download host is the install script's source; submission is automated here by design. |
| rustTorrent | `release.yml` can be dispatched for an existing tag to re-publish it. | Repairs a failed release without moving the tag. |
| both | The version source differs: `[workspace.package]` in `Cargo.toml` checked by `ci/check-version.sh` (rustnzb); `crates/rtbit/Cargo.toml` checked by `scripts/check-repo-hygiene.sh` (rustTorrent). | Each is a single enforced source, which is what REL-02 asks for. |

## Survey, 2026-12-28

Read from `main` of each repository: rustnzb at `fd88701` (v1.8.2, stable
releases), rustTorrent at `4882921` (v0.2.0-beta.11, pre-releases only).
Paths are relative to each repository; `wf/` is `.github/workflows/`.

| Row | rustnzb | rustTorrent | Result |
|---|---|---|---|
| Triggers | `push: tags: ['v*']` only (`wf/release.yml:3-5`) | `push: tags: ['v*']`, plus `workflow_dispatch` and `workflow_call` with a `tag` input (`wf/release.yml:3-22`); the image comes from `wf/container.yml:3-9` (main, `dev`, tags, dispatch, merge queue) | different: recorded exceptions (re-publish, separate image workflow) |
| Tag guard (REL-01, REL-02) | `verify-release-ref`: tag reachable from `main`, tag equals the workspace version (`wf/release.yml:15-28`, `ci/check-version.sh`) | None on a tag push. Reachability is checked only on promotion (`wf/promote-release.yml:49-53`); the built binaries' `--version` is compared with the tag (`wf/release.yml:146`, `255-258`) | **different: proposed change** |
| Channels and version scheme (REL-04) | `vX.Y.Z` and `-alpha/-beta/-rc`; pre-release moves `:beta`, stable moves `:latest` (`wf/release.yml:55-67`, `360-361`; `docs/RELEASING.md:6-18`) | Same scheme and the same channel rule (`wf/container.yml:42-51`, `wf/release.yml:660-666`; `RELEASING.md:7-25`) | same |
| Version source (REL-02, REL-03) | `[workspace.package]` in `Cargo.toml:19`, enforced by `ci/check-version.sh`; "a release PR bumps versions only" (`AGENTS.md:164-165`) | `crates/rtbit/Cargo.toml`, enforced by `scripts/check-repo-hygiene.sh:36-49`; "versions bump at release" (`CONTRIBUTING.md:71-75`) | same rule, different mechanism (exception) |
| Artefacts and targets (REL-09) | Linux x86_64 and aarch64 tarballs, amd64 and arm64 `.deb`, Windows setup `.exe`, two AppImages, `SHA256SUMS` (`wf/release.yml:220-253`, `314-322`); macOS dmgs as workflow artefacts (`396-398`) | Linux x86_64 binary, Windows `.exe`, `.deb`, `.rpm`, desktop client, MSI, `SHA256SUMS` (`wf/release.yml:155-180`, `385-392`) | different by product; naming and checksum rule the same |
| Signing and attestations (REL-10) | cosign keyless on `SHA256SUMS` (`wf/release.yml:270-276`); provenance attestation (`311-322`); syft SPDX SBOM per asset, attested (`279-288`, `323-347`) | cosign keyless on `SHA256SUMS` (`wf/release.yml:504-512`); provenance attestation (`471`); one CycloneDX SBOM (`171-177`); Authenticode (`321-329`, `461-469`); a verify gate before publish (`598-605`) | same baseline; Authenticode is a recorded exception |
| Container publishing (REL-11) | `release-image` job: multi-arch, provenance and SBOM, cosign sign by digest, anonymous-pull check, two mirrors (`wf/release.yml:39-201`) | `wf/container.yml:61-71`: multi-arch on tags, provenance and SBOM. No cosign signature (no `cosign` or `id-token` in the file) | **different: proposed change** (image signing) |
| Notes source (REL-07) | `docs/releases/<tag>.md` verbatim, else generated (`wf/release.yml:362-380`). A promoted stable release always gets generated notes (`wf/promote-release.yml:211-212`) | `docs/releases/<tag>.md` verbatim, else generated (`wf/release.yml:706-713`); promotion goes through the same step | same on a tag; **different on promotion: proposed change** (rustnzb) |
| Notes link PRs and commits (REL-08) | `docs/releases/v1.8.2.md` and the 1.8.2 `CHANGELOG.md` section do, as full URLs; the five older notes files do not. The rule is not written in `docs/RELEASING.md` | No notes file and no `CHANGELOG.md` entry links a PR or commit. The rule is not written in `RELEASING.md` | **different: docs PR on each** |
| Changelog fragments (REL-06) | `changes/README.md:1-21`, assembled per `docs/RELEASING.md:50-58`. `CONTRIBUTING.md` does not mention fragments, and `CHANGELOG.md:9-12` still says entries are generated from commit subjects | No `changes/`. `CONTRIBUTING.md:45` tells contributors to edit `CHANGELOG.md` under Unreleased | **different: docs PR on each** |
| Dry run (REL-12) | PR paths and dispatch (`wf/release-dry-run.yml:17-26`); builds the image without push and the full asset set, smokes the binaries. No schedule, but `docs/ci.md:18-19` and `110-112` still say "nightly on `main`" | PR paths and dispatch (`wf/release-dry-run.yml:20-26`); full build, throwaway Authenticode certificate, opens a tracking issue when a dispatched run fails (`607-615`). `docs/ci.md:161-163` says there is no schedule | same triggers; **rustnzb docs stale: docs PR** |
| Promotion (REL-05) | Manual; digest copy with verification to three registries (`wf/promote-release.yml:64-106`); assets rebuilt inside the promote workflow (`108-198`, a second copy of the build); the release API call creates the stable tag (`199-228`); no provenance attestation, no CodeQL call | Manual; digest copy with verification (`wf/promote-release.yml:64-96`); creates the stable tag (`98-122`); calls `release.yml` (`124-136`) and `codeql.yml` (`138-148`) | **different: proposed change** (rustnzb reuses `release.yml`) |
| CodeQL (REL-14) | Called by `release.yml` on every tag (`wf/release.yml:30-37`; `wf/codeql.yml:11-16`) | `push: tags` plus a call from promotion (`wf/codeql.yml:10-26`) | same outcome, different wiring |
| Approvals and environments | No `environment:` in any workflow; no environments; one ruleset ("main merge queue", branch) | Same | same (open decision above) |
| Repair of a published release | `wf/resign-release.yml` | `workflow_dispatch` on `wf/release.yml:11-16` | rustnzb-only: recorded exception |
| Package managers | Rendered, uploaded as an artefact, submitted by hand (`wf/release.yml:289-308`; `docs/RELEASING.md:96-107`) | `submit` job for stable tags (`wf/release.yml:727-753`) | different: recorded exceptions |
| Process docs (REL-16) | `docs/RELEASING.md` | `RELEASING.md` and `docs/ReleaseProcess.md` | same content, different location; left as is |

## Adopting the standard

1. Add `changes/README.md` and point `CONTRIBUTING.md` at it (REL-06).
2. Write `RELEASING.md` (REL-16), including the notes rule (REL-07, REL-08).
3. Add the tag guard as the first job of the release workflow (REL-01, REL-02).
4. Add `release-dry-run.yml` from
   [`templates/release-dry-run-stub.yml`](../templates/release-dry-run-stub.yml),
   without the `schedule:` block (REL-12).
5. Add `promote-release.yml` when the repository ships an image (REL-05).
