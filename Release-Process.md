# Release Process

Releases are **tag-driven**. Pushing an annotated tag `v<X.Y.Z>` makes the
GitLab pipeline build a real, runnable libnvmpi + FFmpeg for every supported
FFmpeg version, package each as a self-installing archive, publish a **GitLab
Release** with an auto-generated changelog, and mirror it to **GitHub**.

---

## Versioning

The version is the **libnvmpi version** in `CMakeLists.txt`
(`project(nvmpi VERSION X.Y.Z ...)`). The release tag must match it: tag
`v2.0.0` for `VERSION 2.0.0`. Follow [SemVer](https://semver.org/) and
[Conventional Commits](https://www.conventionalcommits.org/) (enforced repo-wide
— see `CLAUDE.md`), which is what the changelog generator keys on.

## One-time setup

1. **CI/CD variables** (Settings → CI/CD → Variables), for the GitHub mirror —
   both **Protected** and (token) **Masked**:
   - `GITHUB_REPO` — `owner/repo`, `owner/repo.git`, or the full
     `https://github.com/owner/repo` URL (all normalized automatically).
   - `GITHUB_TOKEN` — a PAT with `contents:write` on that repo.
   If either is unset, the GitHub mirror step is skipped (GitLab release still runs).
2. **Protected tags** (Settings → Repository → Protected tags): protect `v*`.
   Protected variables are only exposed to protected refs, and releases run on
   tags — without this the mirror won't see `GITHUB_TOKEN`.
3. **Group CI variables** (already provided instance-wide by the cluster
   convention, same as other projects here): `HARBOR_REGISTRY`,
   `DOCKER_HUB_PROXY`, `DOCKER_AUTH_CONFIG`.
4. **Release-tools image**: the `release` job runs in
   `harbor.local/jetson/jetson-ffmpeg-release-tools:latest-<sha8>`, built by the
   separate `timmertech/jetson-builder` project (release-cli + git-cliff + gh)
   and pinned through `JETSON_BUILDER_SHA` in `.gitlab-ci.yml`. Nothing to build
   in this repository.

## Cutting a release

```bash
# 1. Bump the version in CMakeLists.txt
#    edit CMakeLists.txt: project(nvmpi VERSION 1.2.0 ...)

# 2. Regenerate CHANGELOG.md
git-cliff --config cliff.toml --tag v1.2.0 -o CHANGELOG.md

# 3. Commit and push
git add CMakeLists.txt CHANGELOG.md
git commit -m "chore: release 1.2.0"
git push origin main

# 4. Tag and push (the tag must match the version, prefixed with v)
git tag -a v1.2.0 -m "v1.2.0"
git push origin v1.2.0
```

Pushing the tag starts the release pipeline.

## What the pipeline does on a tag

| Stage | Job(s) | Result |
|-------|--------|--------|
| build | `nvmpi:jp6`, `ffmpeg:jp6` (matrix) | Stub builds, the artifacts the release gate tests |
| release-test | `release:test:ffmpeg-<ver>` (6.0, 6.1, 7.0, 7.1, 8.0, 8.1) | **Release gate**: full hardware tier on the Orin, see below |
| dist | `dist:jp6` (matrix `FFVER` 6.0, 6.1, 7.0, 7.1, 8.0, 8.1), `dist:jp5` (same matrix, L4T r35.4.1) | Plain arm64 container, **no Jetson hardware**: installs NVIDIA's real tegra userspace libs from the jetson apt repo, builds **real** libnvmpi + that FFmpeg (`scripts/build.sh --no-stubs --ffmpeg`), then `scripts/package.sh`. Both `need` all six gate jobs. Artifact: `dist/jetson-ffmpeg_<ver>_ffmpeg<ff>_l4t<tag>_aarch64.tar.gz` (`l4tr36.4.0` from `dist:jp6`, `l4tr35.4.1` from `dist:jp5`), 12 archives per release |
| release | `release` | `scripts/release.sh`: git-cliff changelog → upload archives to the generic Package Registry → GitLab Release with asset links → mirror to GitHub |

### Release gate

The tag pipeline itself enforces the full hardware tier. Each
`release:test:ffmpeg-<ver>` job extends the matching `test:hw-full:ffmpeg-<ver>`
job with `HW_TIER=full` and an empty `HW_SUITES_EXCLUDE`, so every suite runs on
real Jetson hardware (no mock or stub) for every FFmpeg version, one job at a
time (`resource_group: jetson`). The `dist:*` and `release` jobs `need` all six
gate jobs, so a single failure leaves the pipeline red and nothing is packaged,
uploaded or released. The gate jobs only exist on `v<X.Y.Z>` tags; branch, MR,
schedule and web pipelines never create them. Keep the pre-tag check (a green
full-tier pipeline on the commit to be tagged) so failures show up before the
tag exists.

Branch/MR pipelines (build, `test:stub`, `test:hw-fast`/`test:hw-full`, see
[GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI)) are skipped on
tags, and the release stages only run on tags (`v<X.Y.Z>`). The stub-linked
build artifacts are not runnable, which is why `dist:*` rebuilds against the real
tegra libs.

Before tagging, confirm a green **full-tier** pipeline on the exact commit (weekly
schedule run, or a web run with `HW_TIER=full`); see the pre-tag gate in
[GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI#weekly-full-tier-pre-tag-gate-and-release-gate).

## The release artifacts

Each archive is self-contained:

```
jetson-ffmpeg_1.2.0_ffmpeg7.1_l4tr36.4.0_aarch64/
├── bin/        ffmpeg, ffprobe (built --enable-nvmpi)
├── lib/        libnvmpi + FFmpeg shared libraries
├── include/
├── install.sh  copies into a prefix, ldconfig, verifies nvmpi codecs
└── README.txt
```

End-user install on a Jetson:

```bash
tar xzf jetson-ffmpeg_1.2.0_ffmpeg7.1_l4tr36.4.0_aarch64.tar.gz
cd jetson-ffmpeg_1.2.0_ffmpeg7.1_l4tr36.4.0_aarch64
sudo ./install.sh            # or: sudo ./install.sh /opt/jetson-ffmpeg
ffmpeg -hide_banner -encoders | grep nvmpi
```

## Local dry-runs

- Build + package one version exactly like CI:
  `scripts/build.sh --ffmpeg 7.1 --install --prefix /tmp/pfx --ffmpeg-prefix /tmp/pfx`
  then `scripts/package.sh --prefix /tmp/pfx --version 1.2.0 --ffmpeg-version 7.1`.
- Full matrix build + hardware test: `test/smoke-all.sh`.
- The changelog/release orchestration (`scripts/release.sh`) needs the GitLab CI
  environment; it is exercised by the actual tag pipeline.

## Files

| File | Role |
|------|------|
| `scripts/package.sh` | Stage a prefix into a versioned archive + `install.sh` |
| `scripts/release.sh` | Changelog + GitLab Release + GitHub mirror (CI) |
| `CHANGELOG.md` | Full project changelog (regenerated by git-cliff at release time) |
| `cliff.toml` | git-cliff changelog config (Conventional Commits) |
| `.gitlab-ci.yml` | `release-test`, `dist` and `release` stages, pinned builder images |
