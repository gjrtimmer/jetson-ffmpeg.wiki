# Build Guide

Complete instructions for building and installing jetson-ffmpeg on NVIDIA Jetson platforms.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Step 1: Install libnvmpi](#step-1-install-libnvmpi)
- [Step 2: Patch and Build FFmpeg](#step-2-patch-and-build-ffmpeg)
- [Several FFmpeg versions side by side](#several-ffmpeg-versions-side-by-side)
- [Moved to jetson-nvmpi](#moved-to-jetson-nvmpi)
- [Verifying the Installation](#verifying-the-installation)

---

## Prerequisites

- NVIDIA Jetson device
- JetPack SDK installed (provides the tegra libraries libnvmpi loads)
- GCC with C99 support, make, nasm/yasm, pkg-config (FFmpeg build deps)
- Git

> **libnvmpi is no longer built from this repository.** It lives in
> [jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi) (GitLab
> `timmertech/jetson-nvmpi`) and is released separately. This repository is the
> FFmpeg integration only. Building FFmpeg needs no libnvmpi headers or
> libraries; running it needs an installed libnvmpi.

---

## Step 1: Install libnvmpi

Take a **released** jetson-nvmpi package that matches your JetPack (JetPack 6:
`l4tr36.4.0` / `jp6`, JetPack 5: `l4tr35.4.1` / `jp5`). Each release is public on
[GitHub](https://github.com/gjrtimmer/jetson-nvmpi/releases) (no login needed) and
also in the GitLab generic package registry (internal) with:

- `libnvmpi1_<ver>-1.jp6_arm64.deb` and `libnvmpi-dev_<ver>-1.jp6_arm64.deb` (and `jp5`);
  the GitLab registry names them `~jp6` / `~jp5`, GitHub cannot store `~`
- `jetson-nvmpi_<ver>_l4tr36.4.0_aarch64.tar.gz` (and `..._l4tr35.4.1_...`) holding
  `lib/libnvmpi.so*`, `include/nvmpi.h`, `lib/pkgconfig/nvmpi.pc`

**Minimum version:** jetson-ffmpeg v4.0.1 and later need **jetson-nvmpi 4.6.0
or newer** to decode into software frames (the default output). Older
libnvmpi releases copy decoded frames without a size check, so a stream that
switches to a larger resolution overflows the frame buffer (jetson-nvmpi#149,
jetson-ffmpeg#137). With an older libnvmpi, FFmpeg refuses software-frame
decoding at startup with a clear error; DRM_PRIME output still works.

**Deb (recommended):** the runtime package is enough for FFmpeg; `-dev` is only
for code that links libnvmpi directly.

```bash
sudo apt install ./libnvmpi1_<ver>-1.jp6_arm64.deb
```

FFmpeg dlopens `libnvmpi.so.1` first and falls back to the unversioned
`libnvmpi.so`.

**Tarball into a prefix** (no root, local development, CI):

```bash
# <ver> = a jetson-nvmpi release, see https://github.com/gjrtimmer/jetson-nvmpi/releases
scripts/fetch-nvmpi.sh --version <ver> --l4t r36.4.0 --dest ~/nvmpi   # JetPack 6
scripts/fetch-nvmpi.sh --version <ver> --l4t r35.4.1 --dest ~/nvmpi   # JetPack 5
export LD_LIBRARY_PATH=~/nvmpi/lib:$LD_LIBRARY_PATH
```

`fetch-nvmpi.sh` downloads the public GitHub release asset by default (no token)
and verifies it against the sha256 digest GitHub records for the asset, plus a
file-list check. `--source gitlab` uses the internal package registry instead
(`GITLAB_TOKEN` or `--token`); in CI the job token is used and GitLab is tried
first, with GitHub as the fallback. Or download the tarball from the release page
and unpack it with `tar --strip-components=1`.

**Version pin:** the version this repository's CI tests, and bundles into
release archives, is `NVMPI_VERSION` in `.gitlab-ci.yml`.

---

## Step 2: Patch and Build FFmpeg

Clone any supported FFmpeg version (6.0 through 9.0):

```bash
git clone git://source.ffmpeg.org/ffmpeg.git -b release/7.1 --depth=1
```

Patch FFmpeg with nvmpi support using the `scripts/ffpatch.sh` script:

```bash
cd jetson-ffmpeg
./scripts/ffpatch.sh ../ffmpeg
```

Build FFmpeg with nvmpi enabled:

```bash
cd ../ffmpeg
./configure --enable-nvmpi
make
sudo make install
```

> **Note:** The `scripts/ffpatch.sh` script auto-detects the FFmpeg version from its headers and applies the correct modifications. It works with FFmpeg 6.0 and later (libavcodec ≥ 60). FFmpeg 4.2 and 4.4 were supported in v2.x releases but are retired as of v3.0.0. Add your own `./configure` flags as needed (e.g., `--enable-gpl --enable-libx264`).
>
> **Optional test dependency — libx265:** hardware decode of 10-bit HEVC to `p010le` (decoder option `-output_format p010le`) needs only the NvUtils buffer API (JetPack 5+) at runtime — **not** libx265. `libx265` is used solely by the `test/hw-format-pixfmt.sh` suite to *generate* a 10-bit HEVC sample. `test/smoke-all.sh` enables `--enable-libx265` automatically when its dev headers are present and skips the P010 sample-generation case otherwise; the dev container ships `libx265-dev` so the full suite runs there.
>
> **Runtime loading of libnvmpi (v3.7.0+):** FFmpeg no longer links against `libnvmpi.so` at build time. Instead, `libnvmpi.so` is loaded at runtime via `dlopen` when the first nvmpi codec is initialized — the build system uses `add_extralibs -ldl` rather than `require_pkg_config nvmpi`. `libnvmpi.so` must still be installed on the target system for hardware acceleration to work, but FFmpeg will start and operate normally without it (software codecs remain available). If `libnvmpi.so` is missing at runtime and you attempt to use an nvmpi codec, FFmpeg prints a clear error message prompting you to install it.

---

## Several FFmpeg versions side by side

You do not have to replace the FFmpeg you already use. `scripts/build.sh`
builds a static FFmpeg by default (it passes no `--enable-shared`), so the
`ffmpeg` binary in the build tree runs without being installed.

**a) Keep your installed FFmpeg, build a release next to it.** Without
`--install` nothing is installed; the script prints
`FFmpeg built at <tree>/ffmpeg`. A release version is cloned into
`$HOME/ffmpeg-build/ffmpeg<VER>` (override with `--ffmpeg-dir` or
`$FFMPEG_SRC_DIR`). Put that tree first on `PATH` for one shell or one command:

```bash
scripts/build.sh --ffmpeg 9.0
PATH="$HOME/ffmpeg-build/ffmpeg9.0:$PATH" test/hw-all.sh   # one command
export PATH="$HOME/ffmpeg-build/ffmpeg9.0:$PATH"           # this shell only
```

`test/hw-all.sh` tests whatever `ffmpeg` is first on `PATH` (it prints
`ffmpeg under test: ...`).

**b) Install a release into its own prefix.** `--install` uses sudo and
installs into FFmpeg's default prefix (`/usr/local`) unless you pass
`--ffmpeg-prefix`:

```bash
scripts/build.sh --ffmpeg 9.0 --install --ffmpeg-prefix /opt/ffmpeg-9.0
export PATH="/opt/ffmpeg-9.0/bin:$PATH"
```

**c) Patch and build your own git-master checkout.** Pass a path instead of a
version and the tree is patched in place:

```bash
scripts/build.sh --ffmpeg /path/to/ffmpeg
# or by hand:
./scripts/ffpatch.sh /path/to/ffmpeg
cd /path/to/ffmpeg && ./configure --enable-nvmpi && make
```

Git master is best effort, see
[Can I use FFmpeg git master?](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Versions-and-Compatibility#can-i-use-ffmpeg-git-master)

**d) Always confirm which FFmpeg you are running:**

```bash
command -v ffmpeg
ffmpeg -hide_banner -encoders | grep nvmpi
```

**e) Master versus release when debugging.** Run the same failing suite on both
and report both results:

```bash
HW_SUITES="<suite>" PATH="$HOME/ffmpeg-build/ffmpeg9.0:$PATH" test/hw-all.sh
HW_SUITES="<suite>" test/hw-all.sh    # your installed master
```

---

## Moved to jetson-nvmpi

The in-repo libnvmpi build was retired when libnvmpi moved to
[jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi) (v4.0.0 is the first
release consumed from there; this repository's last in-tree libnvmpi is v3.10.0).
These topics now live in its README / wiki; `git checkout v3.10.0` here for the
old instructions:

| Retired topic | Where it is now |
|---------------|-----------------|
| CMake options (`WITH_STUBS`, `SYSROOT`, `JETSON_MULTIMEDIA_*`) | jetson-nvmpi `CMakeLists.txt` |
| Cross-building with stubs / sysroot, `cmake/toolchain-aarch64.cmake` | jetson-nvmpi |
| Debian package build (CPack) | jetson-nvmpi releases ship `libnvmpi1` / `libnvmpi-dev` debs |
| Vendored `NvV4l2ElementPlane.cpp` (`WITH_VENDORED_NVV4L2`) | jetson-nvmpi `vendor/` |
| libnvmpi unit tests (`BUILD_TESTING`, `test_bufpool`) and C API tests | jetson-nvmpi `test/` |

`scripts/build.sh` here now only patches and builds FFmpeg
(`--ffmpeg VER [--nvmpi-prefix DIR]`). For hardware tests see [Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing).

---

## Verifying the Installation

**Check libnvmpi is installed:**

```bash
ldconfig -p | grep nvmpi
# Expected: libnvmpi.so.1 (libc6,...) => /usr/lib/aarch64-linux-gnu/libnvmpi.so.1
# (tarball prefix: ls ~/nvmpi/lib/libnvmpi.so.1)
```

**Check FFmpeg has nvmpi codecs:**

```bash
ffmpeg -hide_banner -encoders 2>/dev/null | grep nvmpi
# Expected: V..... h264_nvmpi ...
# Expected: V..... hevc_nvmpi ...

ffmpeg -hide_banner -decoders 2>/dev/null | grep nvmpi
# Expected: V..... h264_nvmpi ...
# Expected: V..... hevc_nvmpi ...
# Expected: V..... mpeg2_nvmpi ...
# Expected: V..... mpeg4_nvmpi ...
# Expected: V..... vp8_nvmpi ...
# Expected: V..... vp9_nvmpi ...
# Expected: V..... mjpeg_nvmpi ...  (MJPEG decode, baseline DCT)
# Expected: V..... av1_nvmpi ...    (AV1 decode, Orin + JetPack 6, libnvmpi >= 4.2.0)

ffmpeg -hide_banner -encoders 2>/dev/null | grep nvmpi
# Expected: V..... h264_nvmpi ...
# Expected: V..... hevc_nvmpi ...
# Expected: V..... mjpeg_nvmpi ... (MJPEG encode, quality 1-100)
```

**Check FFmpeg build configuration:**

```bash
ffmpeg -buildconf 2>&1 | grep nvmpi
# Expected: --enable-nvmpi
```

---

## Usage Examples

**Decode H.264 video:**

```bash
ffmpeg -c:v h264_nvmpi -i input.mp4 -f null -
```

**Decode with hardware-accelerated scaling:**

```bash
ffmpeg -c:v h264_nvmpi -resize:v 1920x1080 -i input.mp4 -f null -
```

**Encode to H.264:**

```bash
ffmpeg -i input.mp4 -c:v h264_nvmpi output.mp4
```

**Transcode H.264 to H.265:**

```bash
ffmpeg -c:v h264_nvmpi -i input.mp4 -c:v hevc_nvmpi output.mp4
```

**Decode MJPEG (baseline only):**

```bash
ffmpeg -c:v mjpeg_nvmpi -i input.mjpeg -c:v libx264 output.mp4
```
