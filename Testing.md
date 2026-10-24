> **This page mirrors [`test/README.md`](https://github.com/gjrtimmer/jetson-ffmpeg/blob/main/test/README.md) in the repository.** The suites live in [`test/`](https://github.com/gjrtimmer/jetson-ffmpeg/tree/main/test) and are referenced by the test auto-discovery, so the file stays in-tree; this page is the browsable copy. See also [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install) and [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands).

# Hardware test suites

Per-feature hardware tests for the nvmpi codecs. Everything in this directory
runs against the `ffmpeg` found in `PATH` and **requires a real Jetson** — the
nvmpi codecs have no software fallback, so a passing suite proves the hardware
engines (NVDEC/NVENC/VIC) actually engaged.

## Layout

| File | Kind | What it checks |
|------|------|----------------|
| `hw-all.sh` | runner | Runs every suite below (auto-discovered), `hw-smoke` first |
| `hw-smoke.sh` | suite | nvmpi codecs registered; h264→hevc and h264→h264 HW transcodes produce the expected codec |
| `hw-rtp-sdp.sh` | suite | RTP/SDP streams with out-of-band SPS/PPS decode frames (upstream [Keylost#14](https://github.com/Keylost/jetson-ffmpeg/issues/14) regression — extradata priming at decoder init) |
| `hw-decoder-blocking-wait.sh` | suite | Blocking wait (`low_delay`) in `get_frame`: frames arrive, EOS no hang, `wait_timeout` AVOption, HEVC blocking, 5 rapid open/close cycles; plus informational (non-gating) first-frame latency, CPU and fps, normal vs `low_delay` (absorbed from `hw-perf-blocking-wait`) |
| `hw-decoder-chunk.sh` | suite | `chunk_size` AVOption works; packets larger than the input buffers are rejected with a clean error, never a crash or silent truncation |
| `hw-decoder-codecs.sh` | suite | MPEG-2, MPEG-4, VP8, VP9 decode paths (codec-type mapping and V4L2 decode pipeline per codec); VP8/VP9 skip when libvpx absent |
| `hw-decoder-downscale.sh` | suite | `-resize WxH` hardware downscale (VIC) produces the requested output dimensions |
| `hw-decoder-flush.sh` | suite | Decoder flush/seek (`avcodec_flush_buffers`): pipeline drains cleanly, resumes decode correctly after flush |
| `hw-decoder-lifecycle.sh` | suite | Decoder lifecycle correctness: normal decode, flush+reuse (seek), short file EOS |
| `hw-decoder-mjpeg.sh` | suite | MJPEG hardware decode (baseline JPEG): frames decoded via NvJPEGDecoder, pixel output validated |
| `hw-decoder-mjpeg-drmprime.sh` | suite | MJPEG `drm_prime` zero-copy output (libnvmpi >= 4.1.0): MJPEG -> `scale_vic` -> `h264_nvmpi`, pixel correctness on unaligned sizes and 4:2:2/4:4:4, odd-size decode, early exit with queued frames, dup'd-fd leak check, full-range tag, forced 4.0.x fallback (`NVMPI_FORCE_NO_JPEG_FD=1`), unchanged default path. Hardware only |
| `hw-decoder-pool.sh` | suite | `frame_pool_size` AVOption boundary values (min=1, max=32); no deadlock or crash at extremes |
| `hw-encoder-modes.sh` | suite | Encoder wait modes: {blocking, `-nonblocking 1`} x {default, `low_delay`} for H.264, plus HEVC, 15 frames each, exact packet count, plus non-blocking with a small `packet_pool_size` (3) to guard back-pressure; custom `wait_timeout`; early termination (`-t 1`) exits cleanly with `low_delay` and non-blocking. Replaces `hw-encoder-blocking` and `hw-encoder-nonblock` |
| `hw-encoder-gop.sh` | suite | `AV_PKT_FLAG_KEY` only on IDR packets at the configured GOP cadence (upstream [Keylost#26](https://github.com/Keylost/jetson-ffmpeg/issues/26) all-keyframe bug guard) |
| `hw-encoder-header.sh` | suite | `-flags +global_header` yields non-empty extradata for h264_nvmpi **and** hevc_nvmpi (bounded NAL scan incl. the H.265 VPS/SPS/PPS branch) |
| `hw-encoder-jpeg.sh` | suite | MJPEG hardware encode (NvJPEGEncoder): encoded output is a valid JPEG, round-trip decode matches |
| `hw-encoder-level.sh` | suite | Bitstream-level SPS verification for H.264 and HEVC: `level` AVOption reflected in the encoded SPS header |
| `hw-lifecycle-stress.sh` | suite | Decoder and encoder open/close guards, ~10 iterations per variant (no rapid cycling): full open/close, close-during-decode, truncated-stream error path, `pthread_join` guard on unstarted DQ thread, close-mid-encode, short-input EOS, device health. Replaces `hw-encoder-lifecycle`, `hw-decoder-teardown` and `hw-pthread-guard` |
| `hw-encoder-pools.sh` | suite | `packet_pool_size` AVOption boundary values (min=1, max=32); no deadlock or crash at extremes |
| `hw-encoder-thread-safety.sh` | suite | Concurrent multi-stream encode: 4 parallel H.264 and HEVC encodes (3 rounds, 30 frames each) and a mixed-codec round run without data races, corruption, crash or timeout |
| `hw-format-pixfmt.sh` | suite | Pixel format features: YUVJ420P, NV12, P010 input handling; `insert_vui` AVOption; format negotiation correctness |
| `hw-perf-bench.sh` | suite | Performance benchmarks: encode/decode throughput (fps) and latency baselines across codecs |
| `hw-perf-mode.sh` | suite | Max-perf mode verification: `nvpmodel`/`jetson_clocks` engaged, throughput meets minimum threshold |
| `hw-soak-decode.sh` | suite | CPU regression guard (30 s): repeated decode iterations, CPU% measured per iteration (whole-run user+sys / wall); fails on average above `SOAK_CPU_MAX` or drift (late minus early quarter) above `SOAK_DRIFT_MAX`. Only suite excluded from the fast tier |
| `hw-tty-harness.sh` | suite | Terminal/Ctrl-C harness guard (`integration/`, runs in the mock stage, no hardware): suites run with stdin on `/dev/null`; Ctrl-C stops `hw-all.sh`, the running suite and its ffmpeg cleanly (exit 130) |
| `gen-samples.sh` | helpers | Input-sample paths + generators (sourced by suites, never executed) |
| `smoke-all.sh` | harness | Full cross-version matrix (needs an installed libnvmpi or `--nvmpi-prefix`): patch→configure→build→`hw-all.sh` for **every** supported FFmpeg version |
| _(moved)_ | libnvmpi unit tests (`test_bufpool`) and the C API test (`test_api`) now live in jetson-nvmpi (`test/unit`, `test/api`; last in-tree: v3.10.0) |

All codec and feature suites are shipped. Additional suites may be added for future features.

## Running

```bash
# everything, on the ffmpeg in PATH
JETSON_VARIANT=orin-nx test/hw-all.sh

# a subset of suites (names = filename minus the hw- prefix and .sh)
HW_SUITES="decoder-chunk encoder-gop" test/hw-all.sh

# one suite directly
test/hw-decoder-chunk.sh

# the full cross-version matrix (heaviest test in the repo)
test/smoke-all.sh                 # all versions
test/smoke-all.sh -v "6.1 8.0"    # subset
```

`JETSON_VARIANT` is a display label for logs/CI matrices — it does not change
behavior. See [Running from a terminal](#running-from-a-terminal). The dev container exposes the alias `hw-all` (there is deliberately
no `test` alias; it would shadow the shell builtin).

## Running from a terminal

Running `test/hw-all.sh` from an interactive terminal is supported. Suites run
with stdin on `/dev/null`, and Ctrl-C stops `hw-all.sh`, the running suite and
its ffmpeg processes cleanly (partial logs, exit 130, no orphaned ffmpeg).

On jetson-ffmpeg **v4.0.2 and older** every suite reports
`time out (hung; hard-killed)` when started from a terminal: ffmpeg runs under
`timeout` with the terminal as stdin and gets SIGTTOU ([#136](https://github.com/gjrtimmer/jetson-ffmpeg/issues/136)).
Workaround on those versions:

```bash
test/hw-all.sh </dev/null
```

## Testing against a released jetson-nvmpi

libnvmpi is built and released in [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi/releases).
To test a jetson-ffmpeg build against a release (for example before reporting a bug):

1. **Install the jetson-nvmpi release matching your JetPack.** Use the `jp5`
   assets on JetPack 5 and `jp6` on JetPack 6. Either install the debs:

   ```bash
   # JetPack 5 (use jp6 for JetPack 6)
   sudo apt install ./libnvmpi1_<ver>-1.jp5_arm64.deb
   ```

   Only the runtime deb is needed: FFmpeg dlopens libnvmpi and builds without its
   headers. `libnvmpi-dev` is for code written against the libnvmpi C API.

   or unpack the tarball into a prefix:

   ```bash
   scripts/fetch-nvmpi.sh --version <ver> --l4t r35.4.1 --dest ~/nvmpi   # JetPack 5
   scripts/fetch-nvmpi.sh --version <ver> --l4t r36.4.0 --dest ~/nvmpi   # JetPack 6
   export LD_LIBRARY_PATH=~/nvmpi/lib:$LD_LIBRARY_PATH
   ```

   `<ver>` is the release number, see the [releases page](https://github.com/gjrtimmer/jetson-nvmpi/releases).
2. **Make sure only one libnvmpi is found.** An old self-built copy (for example
   from `make install` into `/usr/local/lib`) can shadow the release:

   ```bash
   ldconfig -p | grep libnvmpi
   ```

   Remove stale copies, then `sudo ldconfig`. With a tarball prefix, only the
   `LD_LIBRARY_PATH` entry should provide it.
3. **Build a released FFmpeg (6.0 to 9.0).** Git master is not validated.
   To keep your installed master and run a release next to it, see
   [Several FFmpeg versions side by side](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install#several-ffmpeg-versions-side-by-side).

   ```bash
   scripts/build.sh --ffmpeg 7.1 [--nvmpi-prefix ~/nvmpi] [--install]
   ```

   `--nvmpi-prefix` is needed when libnvmpi comes from a tarball prefix;
   `--install` installs the result (and runs `ldconfig`).
4. **Check you are testing the build you just made.**

   ```bash
   which ffmpeg
   ffmpeg -hide_banner -encoders | grep nvmpi
   ```

   The first line must point at the new build (adjust `PATH` otherwise), and the
   second must list `h264_nvmpi` and `hevc_nvmpi`.
5. **Run the suites.**

   ```bash
   JETSON_VARIANT=<board> test/hw-all.sh
   HW_SUITES="decoder-chunk encoder-gop" test/hw-all.sh   # subset
   ```

   See [Running](#running) and [Running from a terminal](#running-from-a-terminal).

**For a bug report attach:** the final `suite results` table, the full output of
each failing suite, the JetPack/L4T version (`cat /etc/nv_tegra_release`), and
the jetson-ffmpeg and jetson-nvmpi versions.

## How the runner works

`hw-all.sh` globs `test/hw-*.sh` (excluding itself), always runs `hw-smoke`
first — when basic transcode is broken, nothing else is worth reading — then
the rest in alphabetical order. It prints the binary under test (`which
ffmpeg` + version line) so a CI log proves which build was exercised. Passing
suites are collapsed into GitLab CI log sections; a failing suite's full
output stays uncollapsed, followed by a one-suite rerun hint. The run ends
with a per-suite result block:

```
suite results (orin-nx):
  smoke              PASS
  decoder-chunk      PASS
  encoder-gop        FAIL
  encoder-header     PASS
  rtp-sdp            PASS
```

The runner exits non-zero if any suite failed. Adding a new suite requires no
runner changes: drop an executable `hw-{area}-{case}.sh` into this directory.

## Conventions

- **Suite naming**: `hw-{area}-{case}.sh` — area is the subsystem under test
  (`decoder`, `encoder`, `rtp`, later `jpeg`, `flush`, …), case is the feature
  or regression it guards. One concern per file, so a red CI job names the
  broken layer directly.
- **Suite header**: every file starts with a comment block explaining what it
  checks, why the behavior matters, and which upstream issue/fix it guards.
- **Samples**: generated inputs come from `gen-samples.sh`. Generators are
  named `gen-sample-{name-or-type}`; sample files use one specific path per
  case (`/tmp/nvmpi-sample-{type}.mp4`) — never reuse a generic name for a
  different kind of content. Add a new constant + generator next to the
  existing ones when a suite needs new input.
- **Failure style**: print `FAIL: <reason>` and exit non-zero; keep going only
  when later checks are independent. Negative tests must assert the *clean*
  failure mode (error message present, process not killed by a signal).
  **A FAIL must be fixable from the CI log alone**: include the observed
  values, the captured ffmpeg/tool output (last ~15 lines), and a pointer to
  the code under test. The runner prints failing suites uncollapsed and adds
  a one-suite rerun hint; passing suites are collapsed.
- **Suites ship with their feature**: a feature PR is not complete without the
  suite that guards it (tracked in [#27](https://github.com/gjrtimmer/jetson-ffmpeg/issues/27)).

## Common library (`test/lib/common.sh`)

Every suite sources `test/lib/common.sh` (which also loads `gen-samples.sh`):

| Helper | Purpose |
| ------ | ------- |
| `run_ff [-T secs] ARGS` | ffmpeg under a per-call `timeout -k` (default 60 s, `FF_TIMEOUT`), one retry on a signal-kill; output in `FF_OUT`, rc in `FF_RC` |
| `run_ff_must LABEL ARGS` | `run_ff` plus FAIL with the last 15 output lines on timeout, crash or error |
| `assert_frames MIN [label]` | frame counter in `FF_OUT` must reach MIN |
| `packet_count FILE` | demuxed video packets of a file |
| `has_codec enc\|dec NAME` | is the codec compiled in? |
| `device_health [label]` | known-good decode after a stress loop; FAIL if the V4L2 device is stuck |
| `ensure_sample VAR GEN [secs]` | generate a sample only when missing (standalone runs) |

`hw-all.sh` calls `gen-all` once per job, so suites never regenerate shared
samples. Suites must not open-code signal retries, `frame=` greps or codec
probes any more. `.shellcheckrc` enables `external-sources`, so all test
scripts are shellcheck-clean with plain `shellcheck`.

## Mock (stub) runs

`NVMPI_MOCK=1 test/hw-all.sh` runs the **mockable** suites against the
jetson-nvmpi behavioural mock instead of a Jetson (CI: `test:stub`, see
[GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI#stub-stage-teststub-vs-hardware)).
Additive only: every suite also runs on the Orin and the mock never gates
releases.

- Mockable (17): smoke, decoder-blocking-wait, decoder-chunk, decoder-codecs,
  decoder-downscale, decoder-flush, decoder-lifecycle, decoder-pool,
  encoder-gop, encoder-header, encoder-modes, encoder-pools,
  encoder-thread-safety, filter-scale-vic, format-pixfmt, lifecycle-stress,
  rtp-sdp.
- Not mockable: decoder-mjpeg, decoder-mjpeg-drmprime and encoder-jpeg (NvJPEG not
  mocked; the jetson-nvmpi 4.1.0 mock has no JPEG fd model),
  encoder-level (canned SPS level), soak-decode, perf-bench, perf-mode (timing
  needs the engines).
- Inside mockable suites `is_mock` / `mock_skip` guard assertions that need real
  hardware output: HEVC muxing (canned parameter sets), VUI timing, software
  decode of encoder output, perf numbers. The mock does not reproduce driver
  quirks (VIC deadlock, DevicePoll hang), so those guards stay hardware-only.

## Where these run

- **GitLab CI** (`.gitlab-ci.yml`): `test:hw-fast:ffmpeg-<ver>` and
  `test:hw-full:ffmpeg-<ver>` jobs, each executing `test/hw-all.sh` on the
  Jetson runner matrix (see [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI#test-stages-job-names-and-failure-behavior)).
- **GitLab CI stub stage**: `test:stub:ffmpeg-<ver>` (mock, no Jetson), above.
- **GitHub Actions** (`.github/workflows/ci.yml`): same shape, manual-only.
- **`smoke-all.sh`**: local pre-push gate — nothing gets pushed without a
  green cross-version matrix.
