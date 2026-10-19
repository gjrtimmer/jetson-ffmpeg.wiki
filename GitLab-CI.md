# GitLab CI

This project uses GitLab CI to build the nvmpi library, patch and compile ffmpeg across multiple versions, and run hardware encode/decode tests on NVIDIA Jetson hardware.

The canonical GitLab remote is `origin` at `https://gitlab.timmertech.nl/timmertech/jetson-ffmpeg.git`.

## Runner Tag Convention

| Tag | Purpose |
| --- | ------- |
| _(none)_ | Build stages have **no tags** — they run on any available runner. |
| `jetson` + `<variant>` | Hardware-specific (e.g. `orin-nx`, `agx`, `nano`). HW test jobs target specific Jetson hardware. |

This means:

- **Build** jobs run on **any available runner** (no GPU needed, stubs build).
- **HW test** jobs run once per variant listed in the CI matrix, targeting `jetson` + `<variant>`.
- Adding new hardware = request a token, register a project runner with `jetson, <variant>`, add a matrix entry.

## Pipeline Overview

| Stage | Job(s) | What it does | GPU required |
| ----- | ------ | ------------ | :----------: |
| **build** | `nvmpi:jp6`, `nvmpi:jp5` | Compile libnvmpi with stubs (`WITH_STUBS=ON`) | No |
| **build** | `ffmpeg:jp6` (matrix: 6.0–8.1), `ffmpeg:jp5` (matrix) | Clone FFmpeg, patch, configure and build with nvmpi | No |
| **build** | `nvmpi-mock:jp6` | Build the jetson-nvmpi behavioural mock libs from a pinned commit (`NVMPI_MOCK_REF`, public mirror) | No |
| **test:stub** | `test:stub:ffmpeg-<ver>` | Mockable hw suites against the mock on plain K3s runners (~2 min), never on tags | No |
| **test:hw-fast** | `test:hw-fast:ffmpeg-<ver>` | Hardware suites minus the soak suite, 10 min timeout | **Yes** |
| **test:hw-full** | `test:hw-full:ffmpeg-<ver>` | All hardware suites incl. soak, 30 min timeout | **Yes** |
| **release-test** | `release:test:ffmpeg-<ver>` | Release gate: all suites on every version, `HW_TIER=full` (tag pipelines only) | **Yes** |
| **dist** | `dist:jp6` (matrix), `dist:jp5` (matrix) | Build release archives with libnvmpi + FFmpeg (tag pipelines only) | No |
| **release** | `release` | Generate changelog, create GitLab + GitHub releases (tag pipelines only) | No |

Each test job reuses its version's build artifact, so the Jetson runner does not rebuild. Build jobs use `parallel:matrix` — a single job definition covers all FFmpeg versions, replacing the previous 7+ individual per-version jobs. Why one job per version (and why 6.0–7.1 compile identical wrapper code) is explained in the "Wrapper code paths by FFmpeg version" table in [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#wrapper-code-paths-by-ffmpeg-version).

## Stub stage (test:stub) vs hardware

`test:stub:ffmpeg-<ver>` (all six jp6 versions) runs `NVMPI_MOCK=1 test/hw-all.sh`
untagged on K3s: libnvmpi and FFmpeg load the mock `libnvv4l2`,
`libnvbufsurface` and `libnvbufsurftransform` (real sonames, first on
`LD_LIBRARY_PATH`; the job checks with `ldd`). It `needs:` its own
`ffmpeg:jp6` build plus `nvmpi-mock:jp6`, so it starts in parallel with the hw
jobs, and a stub failure cancels queued hw jobs through `auto_cancel`.

**Hard invariant: the stub stage is additive.** No hw suite is removed or
weakened, every MR still runs the full fast/full tier on the Orin for every
version, the stub stage never runs on tags (the release gate is real hardware
only), and a green stub run never substitutes for a hw run. The mockable list
(`MOCK_SUITES` in `test/hw-all.sh`) and the excluded suites with reasons are in
[Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing#mock-stub-runs).
To adopt mock changes, bump `NVMPI_MOCK_REF` in `.gitlab-ci.yml`.

## Test stages, job names and failure behavior

The hardware tests are split into two stages that show the tier in both the
stage and the job name:

| Stage | Jobs | Runs |
| ----- | ---- | ---- |
| `test:hw-fast` | `test:hw-fast:ffmpeg-6.0`, `-6.1`, `-7.0`, `-8.0` | every MR (`HW_TIER=tiered`) |
| `test:hw-full` | `test:hw-full:ffmpeg-7.1`, `-8.1` (always when `HW_TIER` is not `none`); `test:hw-full:ffmpeg-6.0`, `-6.1`, `-7.0`, `-8.0` (twins, `HW_TIER=full` only) | MRs (7.1/8.1), weekly schedule and manual full runs (all versions) |

- **`needs:` flow.** Every test job `needs:` exactly its own `ffmpeg:jp6` build
  (matrix entry), so it starts the moment that build finishes. The stages are
  only visual grouping and do not make jobs wait for each other.
- **Hardware invariant.** The fast tier excludes only `soak-decode`, a 30 s timed
  loop (`HW_SUITES_EXCLUDE` in `.gitlab-ci.yml`). The condensed stress suites
  (`lifecycle-stress`, `encoder-thread-safety`, `encoder-modes`,
  `decoder-blocking-wait`) run in the fast tier on every FFmpeg version. Every functional suite and every
  driver-quirk guard still runs on the Orin for every FFmpeg version in every
  MR pipeline. Mock tests are additive and never replace a hardware run.
- **`workflow: auto_cancel: on_job_failure: all`.** When any job fails, GitLab
  cancels the remaining pending and running jobs of that pipeline, so a broken
  build does not leave the shared Orin working through doomed hardware jobs.
  Needs GitLab 16.10 or newer (the instance runs 19.4).
- **Release gate.** On `v<X.Y.Z>` tags `nvmpi:jp6` and `ffmpeg:jp6` also run and
  the `release-test` stage runs `release:test:ffmpeg-<ver>` (extends the
  `test:hw-full` jobs, `HW_TIER=full`, no suite excluded, serialized by
  `resource_group: jetson`). `dist:*` and `release` need all of them. See
  [Release Process](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Release-Process#release-gate).
- **Weekly full run.** The schedule runs `HW_TIER=full` on `main` every Sunday
  02:00 (never nightly). To run a full-tier pipeline by hand: *Build > Pipelines
  > New pipeline*, set `HW_TIER=full`.
- **Suite runner (`test/hw-all.sh`).** Suites run in sorted order (smoke
  first). All shared input samples are generated once per job (`gen-all`).
  Each suite has a wall-clock budget (`HW_SUITE_TIMEOUT`, default 600 s) and is
  hard-killed with `timeout -k` when it hangs; processes left in D-state
  (driver-stuck) are listed right then and again at the end. The result block
  shows verdict and seconds per suite. See [Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing#common-library-testlibcommonsh).

## Adding a New Hardware Variant

### Step 1: Request a runner token

Open an issue using the **GitLab Runner Token Request** template. A maintainer will create a project runner with tags `jetson, <variant>` and share the `glrt-...` token with you.

### Step 2: Set up the runner

Follow the guide matching your environment:

| Environment | Guide |
| ----------- | ----- |
| Kubernetes (k3s / k8s) | [GITLAB_RUNNER_K8S.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Kubernetes) |
| Bare-metal Jetson OS | [GITLAB_RUNNER_MANUAL.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Manual) |

### Step 3: Add the variant to the CI matrix

In `.gitlab-ci.yml`, add your variant to the shared `.hw-test` parallel matrix
(the `test:hw-fast:*` and `test:hw-full:*` jobs all inherit it via `.hw-test`, so one
edit covers every version):

```yaml
.hw-test: &hw-test
  parallel:
    matrix:
      - JETSON_VARIANT: orin-nx
      - JETSON_VARIANT: agx        # <-- add your variant here
      # - JETSON_VARIANT: nano
```

Submit a merge request with this change. Once merged, every per-version HW test job runs on your hardware alongside existing variants. If no runner with matching tags is available, that matrix entry stays pending until one comes online.

## L4T Version

The pipeline tests both JetPack 6 (L4T r36.x, default) and JetPack 5 (L4T r35.x) via separate matrix definitions. The `jp6` jobs use `L4T_TAG: "r36.4.0"` by default; `jp5` jobs use the corresponding r35.x tag.

If your Jetson runs a different JetPack/L4T version, update the variable in `.gitlab-ci.yml`:

```yaml
variables:
  L4T_TAG: "r36.3.0"  # match your JetPack version
```

Check your installed version:

```bash
cat /etc/nv_tegra_release
# or
dpkg -l | grep nvidia-l4t-core
```

## Troubleshooting

### "No matching runner found"

- Verify runner is online in **Settings > CI/CD > Runners**
- Build jobs have no tags — any runner can pick them up
- HW test jobs need a runner tagged both `jetson` AND `<variant>` matching the matrix entry
- If your variant is commented out in the matrix, uncomment it

### Build fails with missing Jetson Multimedia API

The `l4t-jetpack` container image should include it. If not:

```bash
apt-get install -y nvidia-l4t-jetson-multimedia-api
```

The CI `before_script` already handles this fallback.

### HW test fails with "nvmpi encoders missing"

- The NVIDIA runtime is not injecting Tegra libraries
- See troubleshooting in [GITLAB_RUNNER_K8S.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Kubernetes#troubleshooting) or [GITLAB_RUNNER_MANUAL.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Manual#troubleshooting)

### Artifacts too large or jobs timing out

- Reduce the ffmpeg version matrix (remove older versions from `.gitlab-ci.yml`)
- Increase the runner pod/host resource limits
- Use a persistent volume or cache for build artifacts

## Docker Image Builds

CI images (builders, hardware runtime, release tools) are built by the separate
`timmertech/jetson-builder` project and pinned here as immutable tags
(`JETSON_BUILDER_SHA` in `.gitlab-ci.yml`). The old `BUILD_IMAGES` variable is
gone. See [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands#ci-builder-images-separate-repo).

## Scheduled pipelines

A weekly schedule (Sunday 02:00) runs the full hardware tier (`HW_TIER=full`) on `main`. There is no image-build schedule any more.

## File Reference

| File | Purpose |
| ---- | ------- |
| `.gitlab-ci.yml` | Pipeline definition with hardware variant matrix |
| `test/hw-all.sh` | Per-feature hardware test suites (auto-discovered) |
| `scripts/build.sh` | Build/install libnvmpi (auto-detects stubs vs Jetson) |
| `scripts/ffpatch.sh` | Patches ffmpeg source with nvmpi codec support |
| `ffmpeg/patches/` | Generated patch files for all supported FFmpeg versions |
| [GitLab Runner Kubernetes](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Kubernetes) | Runner setup guide for Kubernetes |
| [GitLab Runner Manual](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Manual) | Runner setup guide for bare-metal Jetson |
| `.gitlab/issue_templates/GitLab Runner Token Request.md` | Issue template for requesting a runner token |
