# Development Guide

This document covers the architecture, build process, and patch management workflow for **jetson-ffmpeg** — a library that enables hardware-accelerated video encoding/decoding on NVIDIA Jetson platforms via FFmpeg's codec interface.

The goal is to ensure that anyone can continue development, update patches for new FFmpeg versions, and maintain the project independently.

---

## Table of Contents

- [Dev Container](#dev-container)
- [Repository Structure](#repository-structure)
- [Architecture Overview](#architecture-overview)
- [The nvmpi Library (libnvmpi)](#the-nvmpi-library-libnvmpi)
- [FFmpeg Integration Layer](#ffmpeg-integration-layer)
- [Patch System](#patch-system)
- [Development Workflow](#development-workflow)
  - [Consuming libnvmpi (NVMPI_VERSION)](#consuming-libnvmpi-nvmpi_version)
  - [Updating FFmpeg Patches](#updating-ffmpeg-patches)
  - [Adding Support for a New FFmpeg Version](#adding-support-for-a-new-ffmpeg-version)
  - [Testing Patches Locally](#testing-patches-locally)
- [Cross-Building with Stubs (moved)](#cross-building-with-stubs-moved)
- [Codec Registration Reference](#codec-registration-reference)
- [Version Compatibility Notes](#version-compatibility-notes)
- [Troubleshooting](#troubleshooting)

---

## Dev Container

A containerized development environment is available for working directly on Jetson hardware via VS Code Remote SSH. The container uses NVIDIA's L4T JetPack base image with GPU access through the NVIDIA container runtime.

See [DEVCONTAINER.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Dev-Container) for setup instructions covering host prerequisites, VS Code configuration, and JetPack version selection.

---

## Repository Structure

```text
jetson-ffmpeg/
├── scripts/                    # Operator scripts (run from any directory)
│   ├── build.sh                # Patch + build FFmpeg with nvmpi (--ffmpeg VER [--nvmpi-prefix DIR])
│   ├── fetch-nvmpi.sh          # Download + verify a released jetson-nvmpi package
│   └── ffpatch.sh              # Patches a vanilla FFmpeg source tree with nvmpi support
├── ffmpeg/                     # FFmpeg integration layer
│   ├── dev/                    # Patch development environment
│   │   ├── common/             # FFmpeg codec source files (shared across versions)
│   │   │   └── libavcodec/
│   │   │       ├── nvmpi_dec.c # FFmpeg decoder codec (AVCodec/FFCodec wrapper)
│   │   │       └── nvmpi_enc.c # FFmpeg encoder codec (AVCodec/FFCodec wrapper)
│   │   ├── 6.0/                # Version-specific FFmpeg overlay files
│   │   │   ├── configure       # Patched configure (adds --enable-nvmpi)
│   │   │   ├── libavcodec/Makefile     # Patched Makefile (adds nvmpi_dec.o / nvmpi_enc.o)
│   │   │   └── libavcodec/allcodecs.c  # Patched codec registration
│   │   ├── .gitignore          # Ignores cloned ffmpeg dirs (ffmpeg4.2/, etc.)
│   │   ├── copy_files.sh       # Copies overlay files into cloned FFmpeg trees
│   │   ├── update_patch.sh     # Clones FFmpeg, patches, generates .patch files
│   │   └── try_build.sh        # Runs update_patch.sh then builds all versions
│   └── patches/                # Generated patch files (applied by users)
│       └── ffmpeg6.0_nvmpi.patch  # (one per supported version: 6.0–9.0)
├── test/
│   ├── hw-all.sh               # Auto-discovery runner for all hw-*.sh suites
│   ├── hw-*.sh                  # Per-feature hardware test suites
│   ├── smoke-all.sh             # Full cross-version matrix test
│   └── gen-samples.sh           # Input-sample generators (sourced by suites)
└── docs/                       # Documentation
```

---

## Architecture Overview

The project has two distinct layers, in two repositories: the FFmpeg integration
layer (this repo) and libnvmpi ([jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi)):

```text
┌─────────────────────────────────────────────────────┐
│                    FFmpeg Process                     │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │ FFmpeg Integration Layer (patched into FFmpeg)   │ │
│  │   nvmpi_enc.c  ←→  AVCodec / FFCodec interface  │ │
│  │   nvmpi_dec.c  ←→  AVCodec / FFCodec interface  │ │
│  └──────────────────────┬──────────────────────────┘ │
│                         │ calls libnvmpi C API        │
│  ┌──────────────────────▼──────────────────────────┐ │
│  │ libnvmpi (shared library, installed on system)  │ │
│  │   nvmpi_dec_*.cpp (V4L2 decoder, modular)       │ │
│  │   nvmpi_enc_*.cpp (V4L2 encoder, modular)       │ │
│  │   nvmpi_frame_buffer  (DMA buffer management)       │ │
│  └──────────────────────┬──────────────────────────┘ │
│                         │ V4L2 / NvBuffer API         │
│  ┌──────────────────────▼──────────────────────────┐ │
│  │ NVIDIA Jetson Multimedia API (system libraries)  │ │
│  │   libnvv4l2, libnvbufsurface, libnvjpeg, etc.   │ │
│  └─────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────┘
```

**Layer 1 — libnvmpi** (repository [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi); `src/`, `include/` and the CMake build moved there in v4.0.0): A standalone shared library that wraps NVIDIA's V4L2-based multimedia API into a simple C interface. This is what gets installed on the system (`libnvmpi.so`).

**Layer 2 — FFmpeg integration** (`ffmpeg/dev/common/`, patches): Source files that implement FFmpeg's codec interface (`AVCodec`/`FFCodec`) by calling libnvmpi. These get patched into FFmpeg source trees and compiled as part of FFmpeg.

---

## The nvmpi Library (libnvmpi)

> **Moved.** libnvmpi is developed, built, packaged and tested in
> [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi) (history and tags
> preserved). This section is a reference snapshot of its structure; the
> authoritative sources are in that repository (paths below are relative to it).
> Library issues and fixes go there; this repo consumes a released package.

### Public API (`include/nvmpi.h`)

The library exposes a pure C API:

**Decoder:**

- `nvmpi_create_decoder(nvDecParam*)` — Create decoder context
- `nvmpi_decoder_put_packet(ctx, nvPacket*)` — Feed compressed packet
- `nvmpi_decoder_get_frame(ctx, nvFrame*, wait)` — Retrieve decoded frame
- `nvmpi_decoder_flush(ctx)` — Reset pipeline for seek / stream restart
- `nvmpi_decoder_close(ctx)` — Destroy decoder

**Encoder:**

- `nvmpi_create_encoder(nvEncParam*)` — Create encoder context
- `nvmpi_encoder_put_frame(ctx, nvFrame*)` — Feed raw frame
- `nvmpi_encoder_get_packet(ctx, nvPacket**)` — Retrieve encoded packet
- `nvmpi_encoder_dqEmptyPacket(ctx, nvPacket**)` — Get empty packet buffer from pool
- `nvmpi_encoder_qEmptyPacket(ctx, nvPacket*)` — Return empty packet buffer to pool
- `nvmpi_encoder_force_idr(ctx)` — Force IDR frame on next input
- `nvmpi_encoder_set_bitrate(ctx, bitrate)` — Change bitrate mid-stream
- `nvmpi_encoder_flush(ctx)` — Mid-stream encoder reset (STREAMOFF/drain/STREAMON)
- `nvmpi_encoder_close(ctx)` — Destroy encoder

**JPEG Decoder:**

- `nvmpi_create_jpeg_decoder()` — Create JPEG decoder (NvJPEGDecoder, not V4L2)
- `nvmpi_jpeg_decoder_put_packet(ctx, packet)` — Decode one JPEG frame
- `nvmpi_jpeg_decoder_get_frame(ctx, frame, wait)` — Retrieve decoded frame
- `nvmpi_jpeg_decoder_close(ctx)` — Destroy JPEG decoder

**JPEG Encoder:**

- `nvmpi_create_jpeg_encoder(quality)` — Create JPEG encoder (quality 1-100)
- `nvmpi_jpeg_encoder_put_frame(ctx, frame)` — Encode one YUV420 frame
- `nvmpi_jpeg_encoder_get_packet(ctx, packet)` — Retrieve JPEG packet
- `nvmpi_jpeg_encoder_close(ctx)` — Destroy JPEG encoder

### Supported Codecs

| Operation | H.264 | H.265/HEVC | VP8 | VP9 | MPEG2 | MPEG4 | MJPEG |
|-----------|-------|------------|-----|-----|-------|-------|-------|
| Decode    | Yes   | Yes        | Yes | Yes | Yes   | Yes   | Yes   |
| Encode    | Yes   | Yes        | No  | No  | No    | No    | Yes   |

### MJPEG Decoder Architecture

The MJPEG decoder (`mjpeg_nvmpi`) uses a fundamentally different path from V4L2 video decoders. Instead of V4L2 M2M, it uses `NvJPEGDecoder::decodeToFd()` — synchronous per-frame decode through the Tegra NVJPG engine.

Key differences from V4L2 decoders:

- **No capture thread** — decode is synchronous in `put_packet`
- **No resolution events** — dimensions detected from each decoded frame
- **Separate context** — `nvmpictx_jpeg` (not `nvmpictx`) to avoid ODR collisions
- **VIC transform required** — `decodeToFd` produces block-linear output; VIC converts to pitch-linear YUV420

Implementation files: `src/nvmpi_jpegdec.cpp`, `src/nvmpi_jpegdec_internal.h`

**DRM_PRIME output (libnvmpi >= 4.1.0).** `nvmpi_dec_mjpeg_fd.h` uses `nvmpi_create_jpeg_decoder_fmt` and `nvmpi_jpeg_decoder_get_frame_fd`, loaded with `NVMPI_LOAD_SYM_OPT` (pointer stays NULL on 4.0.x; gate on `nvmpi_has_jpeg_fd()`). `nvmpi_fd_frame` and `NVMPI_ERR_INVAL` are copied byte for byte into `nvmpi_fd_frame.h` and pinned with `_Static_assert`. Fd ownership: `objects[0].fd = dup(original)` (keeps the dma-buf alive after the decoder closes), the original fd travels as the `NVMPI_DRM_MOD_ORIG_FD` modifier hint (valid only while the frame is referenced and the decoder is open), and the AVBuffer free callback runs `close(dup)`, then libnvmpi's release callback once, then frees. The descriptor/opaque/release code is shared with the V4L2 video path in `nvmpi_dec_drm.h`. Test hook: `NVMPI_FORCE_NO_JPEG_FD=1` simulates a 4.0.x library.

Progressive JPEG (SOF2) is detected via marker scan and rejected before the hardware call — the NVJPG engine supports baseline DCT (SOF0) only.

### MJPEG Encoder Architecture

The MJPEG encoder (`mjpeg_nvmpi`) mirrors the decoder's non-V4L2 approach, using `NvJPEGEncoder::encodeFromFd()` — synchronous per-frame encode through the Tegra NVJPG engine.

Key differences from V4L2 encoders:

- **No DQ thread** — encode is synchronous in `put_frame`
- **No rate control** — quality-based (libjpeg-style 1-100)
- **Separate context** — `nvmpictx_jpeg_enc` (not `nvmpictx`)
- **DMA buffer required** — input frame is copied to a DMA buffer, encoded via hardware

Implementation files: `src/nvmpi_enc_jpeg.cpp`, `src/nvmpi_enc_jpeg_internal.h`

On modules without NVJPG encode capability (e.g. Orin Nano), `createJPEGEncoder()` returns NULL — the FFmpeg wrapper reports a clear error suggesting `-c:v mjpeg` software fallback.

### Internal Components

- **`NVMPI_bufPool<T>`** (`include/NVMPI_bufPool.hpp`): Thread-safe producer/consumer buffer pool using mutex-guarded queues. Used for both frame buffers (decoder) and packet buffers (encoder).

- **`nvmpi_frame_buffer`** (`include/nvmpi_frame_buffer.hpp`, `src/nvmpi_frame_buffer.cpp`): Wraps DMA buffer allocation/destruction. Abstracts the difference between NvUtils API (JetPack 5+) and legacy nvbuf_utils API.

- **`nvUtils2NvBuf.h`** (`include/nvUtils2NvBuf.h`): Compile-time compatibility layer. When `WITH_NVUTILS` is defined, maps legacy `NvBuffer*` names to `NvBufSurf*` equivalents. This is what enables support across JetPack versions without `#ifdef` in every function.

### Modular File Structure

Source files follow `nvmpi_{codec}_{concern}.cpp` — see
[ARCHITECTURE.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Architecture) for the full convention, include
structure, and encoder migration path.

Decoder files:

| File | Concern |
|------|---------|
| `src/nvmpi_dec_api.cpp` | Public API (`create`, `put_packet`, `get_frame`, `flush`, `close`) |
| `src/nvmpi_dec_capture.cpp` | Capture thread loop, resolution-change handler |
| `src/nvmpi_dec_planes.cpp` | V4L2 CAPTURE-plane alloc/teardown, color format selection |
| `src/nvmpi_dec_internal.h` | Context struct, macros, forward declarations |
| `src/nvmpi_jpegdec.cpp` | JPEG decoder (NvJPEGDecoder-backed, synchronous) |
| `src/nvmpi_jpegdec_internal.h` | JPEG decoder context struct |

Encoder files:

| File | Concern |
|------|---------|
| `src/nvmpi_enc_api.cpp` | Public API (`create`, `put_frame`, `get_packet`, `close`, packet pool ops) |
| `src/nvmpi_enc_output.cpp` | DQ-thread callback, output-plane DMA buffer setup |
| `src/nvmpi_enc_internal.h` | Context struct, macros (`TEST_ERROR`, `MAX_BUFFERS`, `OUTPLANE_MEMTYPE_*`) |
| `src/nvmpi_enc_jpeg.cpp` | JPEG encoder API (NvJPEGEncoder-backed, synchronous) |
| `src/nvmpi_enc_jpeg_internal.h` | JPEG encoder context struct |

When adding a new feature:

1. Identify which concern it touches (API? capture/output loop? planes?).
2. Edit only that file. If it doesn't fit any existing concern, create a new
   `nvmpi_{codec}_{concern}.cpp` and add it to `CMakeLists.txt`.
3. Never put new public API signatures outside `include/nvmpi.h`.

### NvUtils vs nvbuf_utils

The codebase supports two NVIDIA buffer management APIs:

| Feature | nvbuf_utils (legacy) | NvUtils / NvBufSurface (JetPack 5+) |
|---------|---------------------|--------------------------------------|
| Header  | `nvbuf_utils.h`     | `nvbufsurface.h`, `NvBufSurface.h`   |
| Detection | No `nvbufsurface.h` | `nvbufsurface.h` exists              |
| CMake flag | (default)        | `-DWITH_NVUTILS` (auto-detected)     |

CMakeLists.txt auto-detects this: if `nvbufsurface.h` exists in the Jetson Multimedia API headers, it enables `WITH_NVUTILS` and links the corresponding libraries.

### Consuming libnvmpi (NVMPI_VERSION)

This repository does not build libnvmpi. Every pipeline fetches the released
jetson-nvmpi package pinned by **`NVMPI_VERSION`** in `.gitlab-ci.yml`:

| Where | What uses the pin |
|-------|-------------------|
| `nvmpi:fetch:jp6` / `nvmpi:fetch:jp5` | `scripts/fetch-nvmpi.sh` downloads and verifies `jetson-nvmpi_<ver>_l4t<tag>_aarch64.tar.gz` into `_nvmpi/` |
| `ffmpeg:jp6` | copies `libnvmpi*` next to the built FFmpeg, so the `test:hw-*` jobs run against the **real released libnvmpi** |
| `nvmpi-mock:jp6` | builds the mock from git tag `v<NVMPI_VERSION>` of the jetson-nvmpi mirror, so mock and library match; `test:stub` also uses the tag's `libnvjpeg` stub |
| `dist:jp6` / `dist:jp5` | fetch the same tarball into the install prefix, so `package.sh` bundles the library the release gate tested |

**Bump procedure:** a new jetson-nvmpi release must publish both tarballs (JP6 and
JP5); set `NVMPI_VERSION` to it, open an MR, and the pipeline (hw + stub jobs)
validates the combination. CI's job token is on jetson-nvmpi's allowlist.

**Local development:** install the `libnvmpi1` deb of the release, or
`scripts/fetch-nvmpi.sh --version <ver> --dest ~/nvmpi` and
`scripts/build.sh --ffmpeg 7.1 --nvmpi-prefix ~/nvmpi`.

---

## FFmpeg Integration Layer

### How FFmpeg finds nvmpi

FFmpeg's build system needs three modifications to recognize nvmpi as a hardware acceleration library:

1. **`configure`** — Register `nvmpi` in `HWACCEL_LIBRARY_LIST`, add `--enable-nvmpi` flag, define codec dependencies (e.g., `h264_nvmpi_encoder_deps="nvmpi"`)
2. **`libavcodec/Makefile`** — Add object file rules (e.g., `OBJS-$(CONFIG_H264_NVMPI_ENCODER) += nvmpi_enc.o`)
3. **`libavcodec/allcodecs.c`** — Register codec symbols (e.g., `extern FFCodec ff_h264_nvmpi_decoder;`)

### FFmpeg codec source files

Located in `ffmpeg/dev/common/libavcodec/`:

- **`nvmpi_enc.c`** (602 lines): Implements FFmpeg encoder codecs for H.264 and HEVC. Handles profile/level mapping, rate control, packet pool management. Contains version-aware macros for FFmpeg API changes across versions.

- **`nvmpi_dec.c`** (258 lines): Implements FFmpeg decoder codecs for H.264, HEVC, VP8, VP9, MPEG2, MPEG4. Handles frame allocation, DRM prime output, resize options.

As of v3.0.0 (FFmpeg 6.0+ only), the wrapper code uses `FFCodec` and
`receive_packet` unconditionally. The only remaining version guard is the
`FF_PROFILE_*` → `AV_PROFILE_*` rename at libavcodec 62.11 (FFmpeg 8.0+):

```c
// FF_PROFILE renamed to AV_PROFILE (FFmpeg 8.0+)
#if (LIBAVCODEC_VERSION_MAJOR >= 62 && LIBAVCODEC_VERSION_MINOR >= 11)
#define FF_PROFILE_H264_INTRA AV_PROFILE_H264_INTRA
#endif
```

### Runtime loading of libnvmpi (dynlink_nvmpi.h)

Since v3.7.0 the FFmpeg wrappers load `libnvmpi.so` at runtime instead of linking against it at build time. The mechanism is a self-contained header:

**`ffmpeg/dev/common/libavcodec/dynlink_nvmpi.h`** — duplicates the types and function signatures from `nvmpi.h`, declares `static` function pointer variables for each symbol, and provides a `nvmpi_dynlink_load()` helper that calls `dlopen`/`dlsym` to populate them. Because the pointers are `static`, each translation unit gets its own copy — no extra `.o` file is needed.

Key design points:

- `nvmpi_dynlink_load()` is called once at codec `init` time in each wrapper (`nvmpi_dec.c`, `nvmpi_enc.c`, `nvmpi_enc_jpeg.c`). If the library is not found, `init` fails with a clear `av_log` error.
- `RTLD_LAZY` is used so symbol resolution is deferred until first call.
- There is no `dlclose` call — `libnvmpi.so` stays loaded for the lifetime of the process.
- The FFmpeg `configure` script uses `add_extralibs -ldl` (the `dl` loader library) instead of `require_pkg_config nvmpi`, so FFmpeg builds without `libnvmpi.so` present.

### Version-specific overlay files

Each supported FFmpeg version has its own directory under `ffmpeg/dev/`:

```text
ffmpeg/dev/6.0/    → configure, libavcodec/Makefile, libavcodec/allcodecs.c
```

As of v3.0.0, all supported versions (6.0+) use the `FFCodec` interface, so the
overlays differ only in minor `configure`/`Makefile` text. FFmpeg 4.2 and 4.4
overlays were retired in v3.0.0 — they used the legacy `AVCodec` / `encode2`
interface.

---

## Patch System

### Overview

The patch system converts the overlay files + common codec sources into standard `git diff` patches that end users apply to vanilla FFmpeg source trees.

### How it works

**`scripts/ffpatch.sh`**: The runtime patching script. Takes a path to an FFmpeg source directory and:

1. Detects `libavcodec` version from headers (`version.h` or `version_major.h`)
2. Creates backup copies of `configure`, `Makefile`, `allcodecs.c`
3. Uses `sed` to insert nvmpi entries into each file:
   - Adds `--enable-nvmpi` to configure help
   - Adds `nvmpi` to `HWACCEL_LIBRARY_LIST`
   - Adds dependency declarations for each codec
   - Adds object file rules to Makefile
   - Adds `extern` declarations to allcodecs.c
4. Copies `nvmpi_dec.c` and `nvmpi_enc.c` into `libavcodec/`
5. Each insertion is idempotent (checks `grep` before `sed`)

**`ffmpeg/dev/update_patch.sh`**: The patch generation script:

1. Shallow-clones FFmpeg release branches (4.2, 4.4, 6.0)
2. Runs `scripts/ffpatch.sh` on each clone
3. Copies overlay files from `ffmpeg/dev/{version}/` and `ffmpeg/dev/common/`
4. Generates patches via `git add -A && git diff --cached`
5. Writes patches to `ffmpeg/patches/`

**`ffmpeg/dev/copy_files.sh`**: Copies overlay + common files into cloned trees (used during development iteration).

**`ffmpeg/dev/try_build.sh`**: Runs `update_patch.sh` then attempts `./configure --enable-nvmpi && make` for each version. Build validation.

### Patch file content

Each patch in `ffmpeg/patches/` is a complete `git diff` that modifies:

- `configure` (nvmpi registration)
- `libavcodec/Makefile` (build rules)
- `libavcodec/allcodecs.c` (codec symbol registration)
- `libavcodec/nvmpi_dec.c` (new file — decoder implementation)
- `libavcodec/nvmpi_enc.c` (new file — encoder implementation)
- `libavcodec/nvmpi_enc_jpeg.c` (new file — MJPEG encoder implementation)

---

## Development Workflow

### Updating FFmpeg Patches

When you need to modify the FFmpeg codec implementation or fix a bug in the integration layer:

**1. Edit the source files:**

For changes common to all FFmpeg versions:

```bash
# Edit the shared codec files
vim ffmpeg/dev/common/libavcodec/nvmpi_enc.c
vim ffmpeg/dev/common/libavcodec/nvmpi_dec.c
```

For version-specific changes (configure, Makefile, allcodecs.c):

```bash
vim ffmpeg/dev/4.2/configure
vim ffmpeg/dev/4.4/configure
vim ffmpeg/dev/6.0/configure
# (same for Makefile and allcodecs.c)
```

**2. Regenerate patches:**

```bash
cd ffmpeg/dev
./update_patch.sh
```

This will:

- Clone fresh FFmpeg source trees (shallow, into gitignored dirs)
- Apply `scripts/ffpatch.sh` to each
- Copy your edited overlay/common files
- Generate new patch files in `ffmpeg/patches/`

**3. Verify the patches build:**

```bash
cd ffmpeg/dev
./try_build.sh
```

**4. Commit both the source changes and regenerated patches.**

### Adding Support for a New FFmpeg Version

Example: adding FFmpeg 9.0. The ordered checklist also lives in the repository
at `.claude/skills/add-ffmpeg-version/SKILL.md`; keep the two in sync. Follow the
issue, branch and MR flow from the repository contributor guidelines (GitHub issue first, `feat/{NR}-ffmpeg-9.0`, MR with auto-merge).

**1. Register the version in the scripts.** Each of these holds its own version
list; add `9.0` to every one:

| File | Variable |
| ---- | -------- |
| `scripts/clone-ffmpeg.sh` | `DEFAULT_VERSIONS` |
| `ffmpeg/dev/update_patch.sh` | `VERSIONS` |
| `ffmpeg/dev/try_build.sh` | `VERSIONS` |
| `test/smoke-all.sh` | `VERSIONS` |

(`ffmpeg/dev/copy_files.sh` only refreshes the 6.0 development overlay and is
left alone.)

**2. Clone and inspect the new release.**

```bash
scripts/clone-ffmpeg.sh 9.0          # clones release/9.0 into $FFMPEG_SRC_DIR
```

**3. Check the `scripts/ffpatch.sh` anchors.** `ffpatch.sh` is the single source
of truth for patching (`update_patch.sh` generates the committed patches from
it). It reads `libavcodec/version.h` / `version_major.h`, then uses `sed` against
anchor strings in `configure`, `libavcodec/Makefile`, `libavcodec/allcodecs.c`,
`libavutil/` hwcontext files and `libavfilter/` (`allfilters.c`, FFFilter from
libavfilter 11). Run it on the fresh tree; a failure names the file whose anchor
moved. Fix the `sed` expression, and keep it working for every older version too.

**4. Update the common codec sources if the API changed.** Edit
`ffmpeg/dev/common/libavcodec/` (`nvmpi_enc.c`, `nvmpi_dec.c`, ...) and
`common/libavfilter/`. Prefer feature detection (`#ifndef SYMBOL`) over
`MAJOR/MINOR` arithmetic: MINOR resets to 0 on a MAJOR bump, so
`>=62 && >=11` breaks at 63.0. Comment every guard with the FFmpeg version it
handles. Only if a configure/Makefile/allcodecs difference cannot be expressed in
`ffpatch.sh` is a per-version overlay (`ffmpeg/dev/<ver>/`, today only `6.0`) needed.

**5. Regenerate and build-validate the patches.**

```bash
./ffmpeg/dev/update_patch.sh   # writes ffmpeg/patches/ffmpeg9.0_nvmpi.patch (never hand-edit)
./ffmpeg/dev/try_build.sh      # ./configure --enable-nvmpi && make for every version
```

Commit the source edits and the regenerated patches together.

**6. Update `.gitlab-ci.yml`** (see the comment "To add a new FFmpeg version" in the file):

- `ffmpeg:jp6` and `dist:jp6`, `dist:jp5` `FFVER` matrices get `"9.0"`
  (`ffmpeg:jp5` is a compile check on the oldest and newest version only: move
  its newest entry to `9.0` if the newest version changes).
- New jobs `test:stub:ffmpeg-9.0` (extends `.stub-test`, `needs` the matching
  `ffmpeg:jp6` entry plus `nvmpi-mock:jp6`), `test:hw-fast:ffmpeg-9.0` (extends
  `.hw-fast`) and `test:hw-full:ffmpeg-9.0` (extends `.hw-full-twin`), each with
  a `needs:` on its own build. If 9.0 becomes the full-tier carrier of its
  wrapper path (replacing 8.1), give it `.hw-full` and demote 8.1 to a
  fast job plus `.hw-full-twin` twin.
- `release:test:ffmpeg-9.0` (extends `test:hw-full:ffmpeg-9.0` and
  `.release-gate-job`), and add it to `.release-gate` and to the `release` job's
  `needs`.
- `HW_SUITES_EXCLUDE` and `MOCK_SUITES` do not change.
- Lint with `glab ci lint`.

**7. Validate.** `./test/smoke-all.sh -v "9.0"` for the new version, then
`HW_SUITES="..." ./test/hw-all.sh` for one suite while iterating. See
[Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing). The MR
pipeline validates the whole matrix, see
[GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI).

**8. Documentation.** README and wiki: [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility)
(FFmpeg Support), the wrapper-paths table below, FAQ-Versions-and-Compatibility,
Build-and-Install if it lists versions, and the `Supported FFmpeg versions` line
in the contributor guidelines. `CHANGELOG.md` is regenerated at release time only; never edit it by hand.

**Dropping a version?** Mark it **retired** (do not delete the text): keep a
"Retired FFmpeg versions" entry in Compatibility with a pointer to the last
release that contained it, and remove it from the version lists and CI jobs above.

### Testing Patches Locally

To test a patch against a specific FFmpeg version without the dev scripts:

```bash
# Clone FFmpeg
git clone git://source.ffmpeg.org/ffmpeg.git -b release/6.0 --depth=1 ffmpeg-test
cd ffmpeg-test

# Apply patch
git apply /path/to/jetson-ffmpeg/ffmpeg/patches/ffmpeg6.0_nvmpi.patch

# Build (on Jetson)
./configure --enable-nvmpi
make -j$(nproc)

# Verify codecs registered
./ffmpeg -hide_banner -encoders 2>/dev/null | grep nvmpi
./ffmpeg -hide_banner -decoders 2>/dev/null | grep nvmpi
```

### Hardware Test Suites

Hardware testing uses `test/hw-all.sh`, which auto-discovers and runs every per-feature suite (`test/hw-*.sh`), `hw-smoke` first. Each suite is self-contained and tests one specific behavior or regression guard.

```bash
JETSON_VARIANT=orin-nano ./test/hw-all.sh
HW_SUITES="decoder-chunk encoder-gop" ./test/hw-all.sh   # subset
```

How these suites are tiered and scheduled in CI (`HW_TIER`, `test:stub`, `test:hw-fast`, `test:hw-full`, weekly full run, release gate) is described on the [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI) page.

The full cross-version matrix (patch + build + hw-all for every supported FFmpeg version, against an installed libnvmpi) is run via `test/smoke-all.sh`. See [test/README.md](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing) for the authoritative suite list, conventions, and how to add a new suite.

---

## Cross-Building with Stubs (moved)

The linker stubs (`stubs/libnvv4l2.so`, `libnvjpeg.so`, `libnvbufsurface.so`, ...),
the CMake `WITH_STUBS` option and the sysroot / toolchain support belong to the
libnvmpi build and moved to [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi)
(retired here; the last in-tree copy is v3.10.0). The FFmpeg layer needs no stubs:
it links only `-ldl`. Off-Jetson tests run against the nvmpi mock (`test:stub`
CI job, `NVMPI_MOCK=1 test/hw-all.sh`).

---

## Codec Registration Reference

Each nvmpi codec requires entries in three FFmpeg files. This table shows what each codec needs:

### configure entries

| Codec | Dependency line | Bitstream filter select |
|-------|----------------|------------------------|
| `h264_nvmpi` encoder | `h264_nvmpi_encoder_deps="nvmpi"` | — |
| `h264_nvmpi` decoder | `h264_nvmpi_decoder_deps="nvmpi"` | `h264_nvmpi_decoder_select="h264_mp4toannexb_bsf"` |
| `hevc_nvmpi` encoder | `hevc_nvmpi_encoder_deps="nvmpi"` | — |
| `hevc_nvmpi` decoder | `hevc_nvmpi_decoder_deps="nvmpi"` | `hevc_nvmpi_decoder_select="hevc_mp4toannexb_bsf"` |
| `mpeg2_nvmpi` decoder | `mpeg2_nvmpi_decoder_deps="nvmpi"` | — |
| `mpeg4_nvmpi` decoder | `mpeg4_nvmpi_decoder_deps="nvmpi"` | — |
| `vp8_nvmpi` decoder | `vp8_nvmpi_decoder_deps="nvmpi"` | — |
| `vp9_nvmpi` decoder | `vp9_nvmpi_decoder_deps="nvmpi"` | — |

### Makefile entries

Each codec adds one object file rule:

```makefile
OBJS-$(CONFIG_H264_NVMPI_ENCODER)      += nvmpi_enc.o
OBJS-$(CONFIG_H264_NVMPI_DECODER)      += nvmpi_dec.o
# ... etc for each codec
```

### allcodecs.c entries

All supported versions (6.0+) use `FFCodec`:

```c
extern const FFCodec ff_h264_nvmpi_decoder;
extern const FFCodec ff_h264_nvmpi_encoder;
```

> **Note:** v2.x also supported FFmpeg < 60 (4.2, 4.4) which used `extern AVCodec`
> (non-const, non-FFCodec). This path was retired in v3.0.0.

---

## Version Compatibility Notes

### FFmpeg API breakpoints handled in the codebase

| Change | Version | Where handled |
|--------|---------|---------------|
| `FF_PROFILE_*` → `AV_PROFILE_*` | libavcodec 62.11+ | `nvmpi_enc.c` |
| `nvbuf_utils` → `NvBufSurface` API | JetPack 5+ | `nvUtils2NvBuf.h`, `WITH_NVUTILS` define |

> **Retired guards (v2.x only):** `ff_alloc_packet2` → `ff_get_encode_buffer`
> (libavcodec 60), `AVCodec` → `FFCodec` (libavcodec 60), old `encode2` API →
> `receive_packet` (`NVMPI_FF_NEW_API`). All removed in v3.0.0 — these are now
> the only path.

### Wrapper code paths by FFmpeg version

As of v3.0.0, all supported versions use `FFCodec` and `receive_packet`
unconditionally. The only remaining compile-time fork is the `AV_PROFILE`
rename at libavcodec 62.11. libavcodec >= 63 (FFmpeg 9.0) also takes the
`FFCodec.pix_fmts` branch (guards in `nvmpi_dec.c`, `nvmpi_dec_mjpeg.c`,
`nvmpi_enc.c`, `nvmpi_enc_jpeg.c`).

| FFmpeg | libavcodec | `AV_PROFILE` | Path |
|--------|-----------|:---:|:---:|
| 6.0 | 60.3   | ✗ | **A** |
| 6.1 | 60.31  | ✗ | A |
| 7.0 | 61.3   | ✗ | A |
| 7.1 | 61.19  | ✗ | A |
| 8.0 | 62.11  | ✓ | **B** |
| 8.1 | 62.xx  | ✓ | B |
| 9.0 | 63.xx  | ✓ | B (+ lavc >= 63 `pix_fmts`) |

CI builds and hw-tests all seven versions (see [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI)). The path column documents *why*
6.0–7.1 compile wrapper-identical code — useful when triaging a failure (a
path-B-only regression points at the `AV_PROFILE` guard).

> **Retired paths (v2.x):** FFmpeg 4.2 (path A-legacy: no `FFCodec`, no
> `receive_packet`) and 4.4 (path B-legacy: `receive_packet` but no `FFCodec`)
> were removed in v3.0.0.

### Adding support for future FFmpeg API changes

When FFmpeg deprecates or renames an API:

1. Check the new version's `libavcodec/version.h` or `version_major.h` for the major/minor version
2. Add a preprocessor guard in the common codec files (`ffmpeg/dev/common/libavcodec/`)
3. Test with both old and new versions to ensure the guards work
4. Regenerate patches

---

## Troubleshooting

### `scripts/ffpatch.sh` fails with "Patching ... failed!"

The `sed` commands in `scripts/ffpatch.sh` use anchor strings from FFmpeg source files. If FFmpeg reorganized the file, the anchor may no longer exist. Check which function failed (configure, Makefile, or allcodecs.c) and find the new location of the anchor text in the new FFmpeg version.

### Build fails with undefined reference to `nvmpi_*`

FFmpeg itself no longer links libnvmpi (it dlopens it), so this points at a stale build: re-run `scripts/ffpatch.sh` on a clean tree and make sure `configure` printed `--enable-nvmpi`. For a runtime load failure see the next item.

### Codec not found at runtime

1. Verify FFmpeg was configured with `--enable-nvmpi`: `ffmpeg -buildconf | grep nvmpi`
2. Verify libnvmpi is installed (`libnvmpi1` deb from a jetson-nvmpi release) and on the library path: `ldconfig -p | grep nvmpi`
3. Verify on actual Jetson hardware

### NvBufSurface errors on JetPack 5+

This is decided when libnvmpi is built (jetson-nvmpi detects `WITH_NVUTILS`). Install the libnvmpi package that matches your JetPack (`~jp5` / `~jp6`); a mismatched package or a stubs-linked build fails on the NvBufSurface calls.

### Encoder runs slowly without max performance mode

The encoder defaults to `max_perf = true`. If you see slow encoding, check that the Jetson power mode is set appropriately: `sudo nvpmodel -m 0` (MAXN).
