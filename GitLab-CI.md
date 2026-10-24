# GitLab CI

This project uses GitLab CI to build the nvmpi library, patch and compile ffmpeg across multiple versions, and run hardware encode/decode tests on NVIDIA Jetson hardware.

The canonical remote is `origin` on the project's self-hosted GitLab (CI and releases). GitHub is a read-only mirror; issues are tracked on GitHub.

## Runner Tag Convention

| Tag | Purpose |
| --- | ------- |
| _(none)_ | Build stages have **no tags** — they run on any available runner. |
| `jetson` + `<variant>` | Hardware-specific (e.g. `orin-nx`, `agx`, `nano`). HW test jobs target specific Jetson hardware. |

This means:

- **Build** jobs run on **any available runner** (no GPU needed).
- **HW test** jobs run once per variant listed in the CI matrix, targeting `jetson` + `<variant>`.
- Adding new hardware = request a token, register a project runner with `jetson, <variant>`, add a matrix entry.

## Pipeline Overview

Stage order: `build` -> `test:stub` | `test:hw-fast` | `test:hw-full` -> `release-test` -> `dist` -> `release`.
The three test stages are only visual grouping: every test job `needs:` its own
build job and starts the moment that build finishes (see [needs and parallelism](#needs-parallelism-and-failure-behavior)).

| Stage | Job(s) | What it does | GPU required |
| ----- | ------ | ------------ | :----------: |
| **build** | `nvmpi:fetch:jp6`, `nvmpi:fetch:jp5` | Download + verify the released jetson-nvmpi package pinned by `NVMPI_VERSION` (`scripts/fetch-nvmpi.sh`, job token) | No |
| **build** | `ffmpeg:jp6` (matrix: 6.0-9.0), `ffmpeg:jp5` (matrix: 6.0, 9.0, compile check) | Clone FFmpeg, patch, configure and build with nvmpi | No |
| **build** | `nvmpi-mock:jp6` | Build the jetson-nvmpi behavioural mock libs from git tag `v<NVMPI_VERSION>` (public mirror) | No |
| **build** | `ci:docs-only` | Placeholder job so a docs-only MR is not an empty pipeline | No |
| **test:stub** | `test:stub:ffmpeg-<ver>` | Mockable hw suites against the mock on plain K3s runners (~4 min), never on tags | No |
| **test:hw-fast** | `test:hw-fast:ffmpeg-<ver>` | Every hardware suite except `soak-decode`, 10 min timeout | **Yes** |
| **test:hw-full** | `test:hw-full:ffmpeg-<ver>` | All hardware suites incl. soak, 30 min timeout | **Yes** |
| **release-test** | `release:test:ffmpeg-<ver>` | Release gate: all suites on every version, `HW_TIER=full` (tag pipelines only) | **Yes** |
| **dist** | `dist:jp6` (matrix), `dist:jp5` (matrix) | Build FFmpeg per version, bundle the released libnvmpi (`NVMPI_VERSION`) and package it (tag pipelines only, plain container, no hardware) | No |
| **release** | `release` | Generate changelog, create GitLab + GitHub releases (tag pipelines only) | No |

Build jobs use `parallel:matrix` on `FFVER`, so one job definition covers all
FFmpeg versions. Why one job per version (and why 6.0-7.1 compile identical
wrapper code) is explained in the "Wrapper code paths by FFmpeg version" table in
[Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#wrapper-code-paths-by-ffmpeg-version).

## Pipeline sources and rules

The `workflow:rules` in `.gitlab-ci.yml` decide whether a pipeline exists and
which `HW_TIER` it gets. UI, schedule and trigger variables override the value
set by a rule.

| Source | Pipeline? | `HW_TIER` | Jobs that run |
| ------ | --------- | --------- | ------------- |
| Tag `v<X.Y.Z>` | Always | n/a (the gate jobs force `full`) | `nvmpi:fetch:jp6`, `ffmpeg:jp6`, `release:test:*`, `dist:*`, `release` |
| Merge request, code changed | Always | `tiered` | builds, `test:stub`, tiered hardware tests |
| Merge request, docs only | Always | `tiered` | `ci:docs-only` only |
| Push to `main`, code changed | Yes | `none` | builds + `test:stub` (no hardware) |
| Push to `main`, docs only | No pipeline | n/a | none |
| Push to a branch with an open MR | No (the MR pipeline covers it) | n/a | none |
| Push to another branch, code changed vs `main` | Yes | `none` | builds + `test:stub` |
| Scheduled | Yes | schedule variable (weekly schedule: `full`) | builds, `test:stub`, hardware per tier |
| Web / API | Yes | chosen in the UI (default `none`) | builds, `test:stub`, hardware per tier |
| Cross-project trigger (jetson-nvmpi `trigger:jetson-ffmpeg`, manual there) | Yes | `full` | builds, `test:stub`, every hardware suite |

"Code changed" means a change under the `.code-paths` anchor list at the top of
`.gitlab-ci.yml` (`ffmpeg/`, `scripts/`, `.gitlab-ci.yml`, and
`test/**/*.sh|c|cpp`; the libnvmpi directories moved to jetson-nvmpi). **A new top-level code directory must be added to that
list**, otherwise changes to it look like docs-only and skip CI.

## HW_TIER

| Value | Hardware jobs | When |
| ----- | ------------- | ---- |
| `none` | No hardware jobs. `test:stub` still runs. | main push, plain branches, web/API default |
| `tiered` | `test:hw-fast` on 6.0, 6.1, 7.0, 8.0, 8.1 and `test:hw-full` on 7.1 and 9.0 | every merge request |
| `full` | `test:hw-full` on every version (the `test:hw-full:ffmpeg-<ver>` twins plus 7.1/9.0); no fast jobs | weekly schedule, manual runs, cross-project trigger, release gate |

Since the stress suites were condensed, the fast tier excludes only
`soak-decode` (`HW_SUITES_EXCLUDE` in `.hw-fast`); everything else runs on every
version in every MR. A job's `timeout` cannot vary per rule, so a version that
runs fast **or** full has two jobs: `test:hw-fast:ffmpeg-<ver>` (10 min) and
`test:hw-full:ffmpeg-<ver>` (30 min). 7.1 (wrapper path A) and 9.0 (path B) only
have the full job because they run full in every tier above `none`.

## Hardware invariant

Mock (stub) tests are additive. No hardware suite is ever removed from the
Orin, a green stub run never replaces a hardware run, and the stub stage never
runs on tags. Every MR runs all functional suites and every driver-quirk guard
(`filter-scale-vic`, `decoder-flush`, `decoder-lifecycle`, `decoder-codecs`,
`encoder-gop`/`level`/`header`, `format-pixfmt`, `smoke`, `rtp-sdp`, jpeg/mjpeg,
`decoder-chunk`/`pool`, `encoder-pools`) on real hardware for every FFmpeg version.
Condensing a suite reduces iterations only, never the assertion it exists for.

## Weekly full tier, pre-tag gate and release gate

- **Weekly full tier.** Schedule 121 runs `HW_TIER=full` on `main` every Sunday
  02:00. Never nightly.
- **Pre-tag gate.** Before tagging, a full-tier pipeline must be green on the
  exact commit to be tagged (the latest weekly run, or a web run with
  `HW_TIER=full`). A green post-merge `main` pipeline is not enough: it covers
  builds only.
- **Release gate.** The tag pipeline enforces the full tier itself:
  `release:test:ffmpeg-<ver>` extends the matching `test:hw-full` job with
  `HW_TIER=full` and no excluded suite, and `dist:*` and `release` `need` all of
  them. One red hardware run means no package and no release. See
  [Release Process](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Release-Process#release-gate).

## Running a full-tier pipeline manually

1. *Build > Pipelines > New pipeline* (or `glab ci run`), branch `main` (or any branch).
2. Set the variable `HW_TIER` to `full` (the UI shows a dropdown with `none`,
   `tiered`, `full`).
3. Run. Use `main` at the commit you intend to tag to satisfy the pre-tag gate.

The Orin is a shared single device: check that no other job is running on it
first (see [shared runner caveat](#shared-orin-runner-caveat)).

## Merge flow and docs-only changes

- **Fast-forward merges.** The project uses `merge_method=ff`: an MR can only
  merge when its branch is based on the current `main`. **Any push to `main`,
  including a docs-only one, forces every open MR to rebase and rerun its
  pipeline.** Batch docs commits and push them only when no MR is mid-pipeline.
- **Docs-only skip.** A change that touches none of the `.code-paths` creates no
  `main` or branch pipeline. A docs-only MR still gets a pipeline (so the
  "pipeline must succeed" merge gate is satisfied) that contains only
  `ci:docs-only`. Do not put `[ci skip]` in commit messages; use
  `git push -o ci.skip` for docs-only pushes to `main`, and not on MR branches
  with auto-merge (it replaces the head pipeline and unsets auto-merge).
- **Auto-merge.** MRs are created and merged with `glab mr merge <nr> --auto-merge`
  once the MR pipeline is running; the project requires a successful pipeline.

## Builder images and ccache

- **Builder images.** CI images (`l4t-jetpack6` runtime, `jetson-ffmpeg-builder`,
  `jetson-ffmpeg-builder-jp5`, `jetson-ffmpeg-release-tools`) are built by the
  separate jetson-docker CI-images project and published to a private registry.
  This pipeline pins immutable tags `<tag>-<sha8>` through `JETSON_DOCKER_SHA`
  in `.gitlab-ci.yml`; bump it to adopt new images. The old `BUILD_IMAGES`
  variable and the in-repo image jobs are gone. See
  [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands#ci-builder-images-separate-repo).
- **ccache.** The compile jobs (`ffmpeg:*`) extend `.ccache`: cache key
  `ccache-<job slug>`, 500 MB, `CCACHE_COMPILERCHECK=content`, enabled through
  `--cc="ccache gcc"`. The cache is kept
  separately for protected branches, so the cache on `main` warms after its first
  pipeline. Builds take about 1.5 minutes.

## libnvmpi package (NVMPI_VERSION)

libnvmpi is not built here; it is the released jetson-nvmpi package
(`gjrtimmer/jetson-nvmpi`, published to the generic package registry) pinned once as
`NVMPI_VERSION` in `.gitlab-ci.yml`. `nvmpi:fetch:jp6/jp5` download it (this
project's job token is on the jetson-nvmpi allowlist), `ffmpeg:jp6` copies the
library next to the FFmpeg build, and the `test:hw-*` jobs therefore exercise the
**real released libnvmpi** on the Orin. `dist:*` bundle the same package. To bump:
see [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#consuming-libnvmpi-nvmpi_version).

## Stub stage (test:stub) vs hardware

`test:stub:ffmpeg-<ver>` (all seven jp6 versions) runs `NVMPI_MOCK=1 test/hw-all.sh`
untagged on K3s: libnvmpi and FFmpeg load the mock `libnvv4l2`,
`libnvbufsurface` and `libnvbufsurftransform` (real sonames, first on
`LD_LIBRARY_PATH`; the job checks with `ldd`). The mock is built by
`nvmpi-mock:jp6` from the public jetson-nvmpi mirror at the tag `v<NVMPI_VERSION>`
(bumping `NVMPI_VERSION` bumps mock and library together). Each stub job `needs:` its own
`ffmpeg:jp6` build plus `nvmpi-mock:jp6`, so it starts in parallel with the hw
jobs, and a stub failure cancels queued hw jobs through `auto_cancel`.

The mockable suites are `MOCK_SUITES` in `test/hw-all.sh`; hw-only assertions
inside them are guarded with `NVMPI_MOCK`. The list, the excluded suites with
reasons and the guards are in
[Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing#mock-stub-runs).
The stub stage is additive (see [Hardware invariant](#hardware-invariant)).

## Needs, parallelism and failure behavior

| Stage | Jobs | Runs |
| ----- | ---- | ---- |
| `test:hw-fast` | `test:hw-fast:ffmpeg-6.0`, `-6.1`, `-7.0`, `-8.0`, `-8.1` | every MR (`HW_TIER=tiered`) |
| `test:hw-full` | `test:hw-full:ffmpeg-7.1`, `-9.0` (whenever `HW_TIER` is not `none`); `-6.0`, `-6.1`, `-7.0`, `-8.0`, `-8.1` (twins, `HW_TIER=full` only) | MRs (7.1/9.0), weekly schedule and manual full runs (all versions) |

- **`needs:` flow.** Every test job `needs:` exactly its own `ffmpeg:jp6` build
  (matrix entry), so it starts the moment that build finishes. Stages do not
  make jobs wait for each other.
- **`workflow: auto_cancel: on_job_failure: all`.** When any job fails, GitLab
  cancels the remaining pending and running jobs of that pipeline, so a broken
  build or a bug the mock can see does not leave the shared Orin working through
  doomed hardware jobs. Needs GitLab 16.10 or newer (the instance runs 19.4).
- **Serialization.** All Orin jobs share `resource_group: jetson`, one job at a time.
- **Suite runner (`test/hw-all.sh`).** Suites run in sorted order (smoke
  first). All shared input samples are generated once per job (`gen-all`).
  Each suite has a wall-clock budget (`HW_SUITE_TIMEOUT`, default 600 s) and is
  hard-killed with `timeout -k` when it hangs; processes left in D-state
  (driver-stuck) are listed right then and again at the end. The result block
  shows verdict and seconds per suite. See [Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing#common-library-testlibcommonsh).

Typical durations: builds 80-96 s, `test:stub` about 4 min, `test:hw-fast` about
4 min, `test:hw-full` about 5 min, roughly 26 minutes of Orin time per MR
(it was about 107 before tiering).

## Shared Orin runner caveat

The Orin runner is shared with jetson-nvmpi. `resource_group` only serializes
jobs inside one GitLab project, so jetson-nvmpi `test:api` jobs and
jetson-ffmpeg hardware jobs can run on the Orin at the same time, and the Tegra
V4L2 driver then segfaults or hangs instead of returning `EBUSY`. The fix is
operator-side: `limit = 1` / `concurrent = 1` on the Orin runner (tracked in
[#120](https://github.com/gjrtimmer/jetson-ffmpeg/issues/120)). Until then, check
for other running Orin jobs before starting hardware work, and retry a hung job
only once the runner is idle.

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
.hw-test:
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

The `l4t-jetpack6` runtime / builder image (from the jetson-docker project) should include it. If not:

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

## File Reference

| File | Purpose |
| ---- | ------- |
| `.gitlab-ci.yml` | Pipeline definition (workflow rules, `HW_TIER`, stages, hardware variant matrix) |
| `test/hw-all.sh` | Per-feature hardware test suites (auto-discovered) |
| `scripts/build.sh` | Patch + build FFmpeg with nvmpi (libnvmpi from jetson-nvmpi) |
| `scripts/fetch-nvmpi.sh` | Fetch the pinned jetson-nvmpi package (CI + local) |
| `scripts/ffpatch.sh` | Patches ffmpeg source with nvmpi codec support |
| `ffmpeg/patches/` | Generated patch files for all supported FFmpeg versions |
| [GitLab Runner Kubernetes](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Kubernetes) | Runner setup guide for Kubernetes |
| [GitLab Runner Manual](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Manual) | Runner setup guide for bare-metal Jetson |
| `.gitlab/issue_templates/GitLab Runner Token Request.md` | Issue template for requesting a runner token |
