# Scripts, Commands & Aliases

Reference for every script in the repository, the commands they expose, and the
dev-container aliases that wrap them.

All scripts resolve the repository root from their own location (via
`BASH_SOURCE`), so they can be run from **any working directory** — there is no
need to `cd` anywhere first.

---

## Quick reference

| Alias (dev container) | Script | Purpose |
|-----------------------|--------|---------|
| `build` | `scripts/build.sh` | Patch and build a full FFmpeg with nvmpi (`--ffmpeg <ver>`); libnvmpi comes from jetson-nvmpi |
| _(util)_ | `scripts/fetch-nvmpi.sh` | Download + verify a released jetson-nvmpi package (libnvmpi) into a prefix |
| `ffpatch` | `scripts/ffpatch.sh` | Patch a vanilla FFmpeg source tree |
| `update-patch` | `ffmpeg/dev/update_patch.sh` | Regenerate the committed FFmpeg patches |
| `try-build` | `ffmpeg/dev/try_build.sh` | Build-validate every supported FFmpeg version |
| `hw-all` | `test/hw-all.sh` | Run **all** hardware test suites (one ffmpeg) |
| _(suite)_ | `test/hw-*.sh` | Per-feature hardware suites — see [test/README.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing) |
| _(dev only)_ | `ffmpeg/dev/copy_files.sh` | Copy overlays into cloned FFmpeg trees |
| _(util)_ | `scripts/clone-ffmpeg.sh` | Clone the supported FFmpeg release branches |
| _(test)_ | `test/smoke-all.sh` | Full build + hw-all across **all** versions |
| _(release)_ | `scripts/package.sh` | Stage a build prefix into a versioned archive + `install.sh` |
| _(release/CI)_ | `scripts/release.sh` | Changelog + GitLab Release + GitHub mirror (see [RELEASE.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Release-Process)) |

The aliases are defined in [`.devcontainer/bashrc`](../.devcontainer/bashrc),
which `postCreateCommand` concatenates into `~/.bashrc`, so they are present in
every freshly created dev container. They reference `JETSON_FFMPEG_ROOT`
(defaults to `/workspace`, the container's workspace mount).

---

## `scripts/build.sh` — patch and build FFmpeg

Patches an FFmpeg tree with `ffpatch.sh`, configures it with `--enable-nvmpi`
and builds it. This is the quick way to build a specific version end-to-end.

**libnvmpi is not built here.** It lives in
[jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi) (the in-repo CMake
build, `--stubs`, `--package`, `--prefix`, `--build-dir`, `--clean` options were
removed; last in-tree version: v3.10.0). FFmpeg dlopens libnvmpi, so the build
needs no libnvmpi headers or libraries; running it needs one, from:

- the `libnvmpi1` deb of a jetson-nvmpi release (`sudo apt install ./libnvmpi1_*.deb`), or
- a release tarball unpacked with [`fetch-nvmpi.sh`](#scriptsfetch-nvmpish--download-libnvmpi), passed via `--nvmpi-prefix`.

```bash
scripts/build.sh --ffmpeg VER|PATH [options]
```

| Option | Description |
|--------|-------------|
| `--ffmpeg VER\|PATH` | FFmpeg to build (required). `VER` (e.g. `7.1`) is cloned; a `PATH` to an existing tree is patched in place. |
| `--nvmpi-prefix DIR` | Prefix with an installed libnvmpi (`lib/`, optional `lib/pkgconfig`); put on `LD_LIBRARY_PATH` / `PKG_CONFIG_PATH`. Default: the system libnvmpi. |
| `--install` | `make install` FFmpeg (uses `sudo` if not root) + `ldconfig` |
| `--ffmpeg-dir DIR` | Where to clone FFmpeg (default: `$FFMPEG_SRC_DIR`, else `$HOME/ffmpeg-build`) |
| `--ffmpeg-prefix DIR` | FFmpeg `--prefix` used when `--install` is given |
| `--ffmpeg-args "ARGS"` | Extra `./configure` args appended to the FFmpeg defaults |
| `--no-libx264` | Drop the default FFmpeg `--enable-gpl --enable-libx264` |
| `--no-libx265` | Drop the default `--enable-libx265` (when present) from FFmpeg configure |
| `-j N` / `-jN` | Parallel build jobs (default: `nproc`) |
| `-h`, `--help` | Show usage |

Examples:

```bash
build --ffmpeg 7.1                                 # FFmpeg 7.1 with nvmpi, system libnvmpi
build --ffmpeg 7.1 --nvmpi-prefix ~/nvmpi          # libnvmpi from a fetched tarball
build --ffmpeg 8.0 --install                       # also 'make install' the ffmpeg
build --ffmpeg /path/to/ffmpeg                     # patch+build an existing checkout
```

> Default FFmpeg configure flags: `--enable-nvmpi --enable-gpl --enable-libx264
> --disable-doc`. For full control of the FFmpeg build (custom flags, multiple
> versions, hardware verification) use [`test/smoke-all.sh`](#testsmoke-allsh--full-cross-version-smoke-test)
> or run `ffpatch.sh` + `./configure` by hand.

---

## `scripts/fetch-nvmpi.sh` — download libnvmpi

Downloads a **released** jetson-nvmpi package tarball
(`jetson-nvmpi_<ver>_l4t<tag>_aarch64.tar.gz`) from the public GitHub release of
`gjrtimmer/jetson-nvmpi` or the GitLab generic package registry of
`timmertech/jetson-nvmpi`, verifies it (sha256 from the GitHub asset digest or the
registry record when readable, plus a check that the archive carries
`libnvmpi.so`, `libnvmpi.so.1` and `nvmpi.h`) and unpacks `lib/` and `include/`
into a prefix. CI uses it for the `nvmpi:fetch:*` jobs and the `dist` bundles.

```bash
scripts/fetch-nvmpi.sh --version 4.0.1 [--l4t r36.4.0|r35.4.1] --dest DIR [--source auto|github|gitlab] [--token TOKEN]
```

| Option | Description |
|--------|-------------|
| `--version VER` | jetson-nvmpi release (default: `$NVMPI_VERSION`) |
| `--l4t TAG` | `r36.4.0` (JetPack 6, default) or `r35.4.1` (JetPack 5) |
| `--dest DIR` | Prefix to unpack into |
| `--source SRC` | `auto` (default, or `$NVMPI_SOURCE`), `github` or `gitlab` |
| `--token TOKEN` | GitLab API token (default: `$CI_JOB_TOKEN` in CI, else `$GITLAB_TOKEN`); never printed, never sent to GitHub |

**Source selection (`auto`):** outside CI, GitHub first (public, no token), GitLab
only as fallback and only when a token exists. In CI (`CI_JOB_TOKEN` set), GitLab
first (allowlisted job token, same network as the runners), GitHub as fallback.
`--source github|gitlab` forces one source with no fallback.

Environment: `CI_API_V4_URL` (API base), `NVMPI_PROJECT_ID` (default `515`),
`NVMPI_GITHUB_REPO` (default `gjrtimmer/jetson-nvmpi`). Uses curl or wget (the CI
builder images ship wget only).

**Bumping the pinned libnvmpi:** set `NVMPI_VERSION` in `.gitlab-ci.yml` to the new
release (both tarballs must exist), open an MR. That value drives the fetch jobs
and the release bundles. The nvmpi mock is built from `NVMPI_MOCK_REF`, which
defaults to the `v<version>` tag; set it to a jetson-nvmpi commit SHA to take an
unreleased mock fix independent of the release pin.

---

## `scripts/ffpatch.sh` — patch a FFmpeg tree

The runtime patcher end users run against their own FFmpeg checkout. It
auto-detects the FFmpeg `libavcodec` version, inserts the nvmpi entries into
`configure`, `libavcodec/Makefile`, and `libavcodec/allcodecs.c` via `sed`
(idempotent), and copies the nvmpi codec sources from
`ffmpeg/dev/common/libavcodec/` into `libavcodec/`.

```bash
scripts/ffpatch.sh /path/to/ffmpeg
cd /path/to/ffmpeg && ./configure --enable-nvmpi && make
```

It works with any FFmpeg release from 6.0 onwards (4.x was retired in v3.0.0). See
[DEVELOPMENT.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#patch-system) for the patch system internals and
[the troubleshooting section](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#troubleshooting) when an anchor
fails.

---

## `ffmpeg/dev/update_patch.sh` — regenerate patches

Clones each supported FFmpeg release (shallow, into gitignored dirs under
`ffmpeg/dev/`), applies `scripts/ffpatch.sh`, and writes the resulting
`git diff` to `ffmpeg/patches/ffmpeg<ver>_nvmpi.patch`.

```bash
ffmpeg/dev/update_patch.sh        # alias: update-patch
```

The supported versions are listed once in the `VERSIONS` variable at the top of
the script (shared convention with `copy_files.sh` and `try_build.sh`). Existing
clones are reused rather than re-cloned.

> **Never hand-edit `ffmpeg/patches/*.patch`** — they are generated artifacts.
> Edit the sources under `ffmpeg/dev/` and regenerate.

---

## `ffmpeg/dev/try_build.sh` — build-validate all versions

Runs `update_patch.sh`, then `./configure --enable-nvmpi && make` in each cloned
FFmpeg tree. Exits non-zero on the first failure.

```bash
ffmpeg/dev/try_build.sh           # alias: try-build
```

---

## `ffmpeg/dev/copy_files.sh` — refresh a clone (dev helper)

Copies the per-version overlay (`ffmpeg/dev/<ver>/`) and the shared codec
sources (`ffmpeg/dev/common/`) into the matching cloned tree. Used during
iterative development to refresh a checkout without regenerating patches.

```bash
ffmpeg/dev/copy_files.sh
```

---

## `test/hw-all.sh` — run all hardware test suites

Auto-discovers and runs every per-feature suite (`test/hw-*.sh`), `hw-smoke`
first. Requires a real Jetson — there is no software fallback for nvmpi
codecs. Each suite gets a collapsible log section on GitLab CI, and the final
`suite matrix:` line names every suite PASS/FAIL.

Current suites (full descriptions, conventions, and how to add one:
[test/README.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing)):

| Suite | Checks |
|-------|--------|
| `hw-smoke.sh` | codec registration + h264→hevc / h264→h264 HW transcodes |
| `hw-rtp-sdp.sh` | out-of-band SPS/PPS over RTP/SDP |
| `hw-decoder-chunk.sh` | `chunk_size` option + oversized-packet rejection |
| `hw-decoder-codecs.sh` | MPEG-2, MPEG-4, VP8, VP9 decode paths |
| `hw-decoder-downscale.sh` | `-resize WxH` hardware downscale |
| `hw-decoder-pool.sh` | `frame_pool_size` AVOption boundary values |
| `hw-decoder-blocking-wait.sh` | blocking wait in `get_frame` + informational perf metrics |
| `hw-decoder-lifecycle.sh` | decoder lifecycle: normal, flush+reuse, short EOS |
| `hw-decoder-flush.sh` | decoder flush/seek |
| `hw-decoder-mjpeg.sh` | MJPEG hardware decode |
| `hw-encoder-header.sh` | `+global_header` extradata |
| `hw-encoder-gop.sh` | keyframe flag at GOP cadence |
| `hw-lifecycle-stress.sh` | decoder/encoder open-close and pthread guards (~10 iterations) |
| `hw-encoder-pools.sh` | `packet_pool_size` boundary values |
| `hw-encoder-modes.sh` | blocking/non-blocking x default/low_delay encoder modes |
| `hw-encoder-jpeg.sh` | MJPEG hardware encode |
| `hw-encoder-level.sh` | bitstream-level SPS verification |
| `hw-encoder-thread-safety.sh` | concurrent multi-stream encode |
| `hw-format-pixfmt.sh` | pixel format features |
| `hw-perf-bench.sh` | performance benchmarks |
| `hw-perf-mode.sh` | max-perf mode verification |
| `hw-soak-decode.sh` | CPU regression guard (30 s soak, per-iteration CPU) |

```bash
JETSON_VARIANT=orin-nano test/hw-all.sh            # alias: hw-all
HW_SUITES="decoder-chunk encoder-gop" test/hw-all.sh   # subset
```

`JETSON_VARIANT` is informational (used in CI to label the runner) and defaults
to `unknown`.

---

## `scripts/clone-ffmpeg.sh` — fetch FFmpeg sources

Shallow-clones the supported FFmpeg release branches into a scratch directory
(idempotent — existing trees are skipped). Used by `smoke-all.sh` and
`build.sh --ffmpeg`, but can be run standalone.

```bash
scripts/clone-ffmpeg.sh [-d DIR] [-o PATH] [-u URL] [-m URL] [VERSION ...]
```

Defaults: `DIR=$FFMPEG_SRC_DIR` (else `$HOME/ffmpeg-smoke`),
`URL=https://git.ffmpeg.org/ffmpeg.git`, and the full supported version set
when no versions are given. `-o PATH` clones exactly one version into `PATH`
(used by the CI build jobs and `ffmpeg/dev/update_patch.sh`).

Resilience: up to 4 attempts per version with 5/15/45s backoff
(`FFMPEG_CLONE_BACKOFF` overrides). Attempts 1-2 use the primary URL (HTTP/1.1
after an HTTP2 framing error), attempts 3-4 use the mirror `-m URL`
(default `https://github.com/FFmpeg/FFmpeg.git`, same `release/<ver>` branch).
The winning source and attempt are logged.

---

## `test/smoke-all.sh` — full cross-version smoke test

The heaviest test in the repo. For **every** supported FFmpeg version it:
ensures a clone (`scripts/clone-ffmpeg.sh`) →
resets it to pristine → patches it (`scripts/ffpatch.sh`) → `./configure
--enable-nvmpi --enable-gpl --enable-libx264` → builds → runs every hardware
suite via `test/hw-all.sh`. Prints a pass/fail matrix and exits non-zero on
any failure.

```bash
test/smoke-all.sh [-d DIR] [-j N] [-v "6.0 7.1 8.0"] [--nvmpi-prefix DIR]
```

Requires a real Jetson (the hw-test stages have no software fallback), an
installed libnvmpi (jetson-nvmpi `libnvmpi1` deb, or `--nvmpi-prefix`) and the
FFmpeg build dependencies incl. `libx264` (the dev container and CI install
these). Because it builds a full FFmpeg per version, expect it to
run for many minutes.

---

## CI builder images (separate repo)

The CI builder, hardware runtime and release-tools images are **not** built in
this repository any more (`scripts/build-images.sh` and `ci/` were removed).
They are built and published by the private GitLab project
`timmertech/jetson-builder`.

| Image | Purpose |
|-------|---------|
| `jetson-ffmpeg-builder:r36.4.0-<sha8>` | JP6 build image (all build deps, ccache) |
| `jetson-ffmpeg-builder-jp5:r35.4.1-<sha8>` | JP5 compile-check image (ccache) |
| `l4t-jetpack6:r36.4.0-<sha8>` | JP6 hardware-test runtime |
| `jetson-ffmpeg-release-tools:latest-<sha8>` | Release stage tooling (git-cliff, gh, release-cli) |

Tags are **immutable**: `<tag>-<sha8>` where `<sha8>` is the jetson-builder
commit that built them. `.gitlab-ci.yml` pins one `JETSON_BUILDER_SHA`
variable and pulls with `pull_policy: if-not-present`. To adopt new images,
merge the change in jetson-builder, wait for its pipeline, then bump
`JETSON_BUILDER_SHA` in an MR here. The pipeline as a whole (stages, `HW_TIER`, rules) is
described in [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI).

### ccache

Both builder images ship ccache. Build jobs set `CCACHE_DIR`
(`$CI_PROJECT_DIR/.ccache`), `CCACHE_BASEDIR`, `CCACHE_COMPILERCHECK=content`,
`CCACHE_MAXSIZE=500M` and `CCACHE_COMPRESS=1`, keep one cache per job
(`ccache-$CI_JOB_NAME_SLUG`), wrap FFmpeg's compiler (`--cc="ccache gcc"`), and print
`ccache -s` at the end. Caches are separated between protected and
unprotected branches, so the cache on `main` warms after its first pipeline.
