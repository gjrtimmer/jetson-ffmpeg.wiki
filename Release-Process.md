# Release Process

Releases are **tag-driven**. Pushing an annotated tag `v<X.Y.Z>` makes the
GitLab pipeline build FFmpeg for every supported FFmpeg version, bundle the
released libnvmpi (jetson-nvmpi package pinned by `NVMPI_VERSION`), package each
as a self-installing archive, publish a **GitLab
Release** with an auto-generated changelog, and create the matching **GitHub**
release with the archives attached.

---

## Versioning

The version is the **git tag** (`v<X.Y.Z>`); there is no version file. (Up to
v3.10.0 it was the libnvmpi version in `CMakeLists.txt`; libnvmpi and its
versioning moved to [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi).)
The libnvmpi release bundled into the archives is `NVMPI_VERSION` in
`.gitlab-ci.yml`; check it is the intended one before tagging. Follow
[SemVer](https://semver.org/) and
[Conventional Commits](https://www.conventionalcommits.org/) (enforced repo-wide
— see the repository contributor guidelines), which is what the changelog generator keys on.

## One-time setup

1. **CI/CD variables** (Settings → CI/CD → Variables), for the GitHub release —
   both **Protected** and (token) **Masked**:
   - `GITHUB_REPO` — `owner/repo`, `owner/repo.git`, or the full
     `https://github.com/owner/repo` URL (all normalized automatically).
   - `GITHUB_TOKEN` — a PAT with `contents:write` on that repo.
   If either is unset, the GitHub release job is skipped (GitLab release still runs).
2. **Protected tags** (Settings → Repository → Protected tags): protect `v*`.
   Protected variables are only exposed to protected refs, and releases run on
   tags — without this the release job won't see `GITHUB_TOKEN`.
3. **Registry settings**: the pipeline pulls its job images through a registry
   proxy configured with the CI variables `HARBOR_REGISTRY`, `DOCKER_HUB_PROXY`
   and `DOCKER_AUTH_CONFIG` (set at group or instance level).
4. **Release-tools image**: the `release` jobs run in
   `<registry>/jetson/jetson-ffmpeg-release-tools:latest-<sha8>` (release-cli +
   git-cliff + gh), built by the separate jetson-docker CI-images project and
   pinned through `JETSON_DOCKER_SHA` in `.gitlab-ci.yml`. CI publishes to a
   private registry; build the image yourself if you run your own pipeline.
   Nothing to build in this repository.

## Cutting a release

```bash
# 1. Confirm NVMPI_VERSION in .gitlab-ci.yml is the libnvmpi release to bundle

# 2. Regenerate CHANGELOG.md
git-cliff --config cliff.toml --tag v1.2.0 -o CHANGELOG.md

# 3. Commit and push
git add CHANGELOG.md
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
| build | `nvmpi:fetch:jp6`, `ffmpeg:jp6` (matrix) | Fetch of the pinned jetson-nvmpi package + FFmpeg builds: the artifacts the release gate tests (real libnvmpi) |
| release-test | `release:test:ffmpeg-<ver>` (6.0, 6.1, 7.0, 7.1, 8.0, 8.1, 9.0) | **Release gate**: full hardware tier on the Orin, see below |
| dist | `dist:jp6` (matrix `FFVER` 6.0, 6.1, 7.0, 7.1, 8.0, 8.1, 9.0), `dist:jp5` (same matrix, L4T r35.4.1) | Plain arm64 container, **no Jetson hardware**: `scripts/fetch-nvmpi.sh` unpacks the released libnvmpi (`NVMPI_VERSION`, the same one the gate tested) into the prefix, builds that FFmpeg (`scripts/build.sh --nvmpi-prefix ... --ffmpeg`; FFmpeg only dlopens libnvmpi, no tegra libs needed), then `scripts/package.sh`. Both `need` all seven gate jobs. Artifact: `dist/jetson-ffmpeg_<ver>_ffmpeg<ff>_l4t<tag>_aarch64.tar.gz` (`l4tr36.4.0` from `dist:jp6`, `l4tr35.4.1` from `dist:jp5`), 14 archives per release |
| release | `release` | `scripts/release.sh`: git-cliff changelog → upload archives to the generic Package Registry → GitLab Release with asset links |
| release | `release:github` | Creates the GitHub release (title `v<ver>`) with the archives attached; no manual `gh release create` is needed |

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
tags, and the release stages only run on tags (`v<X.Y.Z>`). Gate and `dist:*` use the same released libnvmpi package
(`NVMPI_VERSION`), so what is tested is what ships.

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
| `scripts/release.sh` | Changelog + GitLab Release (CI) |
| `CHANGELOG.md` | Full project changelog (regenerated by git-cliff at release time) |
| `cliff.toml` | git-cliff changelog config (Conventional Commits) |
| `.gitlab-ci.yml` | `release-test`, `dist` and `release` stages, pinned builder images |
