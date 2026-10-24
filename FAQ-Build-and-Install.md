# FAQ — Build & Install

← Back to [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ) · Full guide: [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install)

## pkg-config cannot find nvmpi

**Symptom.** FFmpeg's `./configure --enable-nvmpi` fails, or builds that depend
on `nvmpi` report `Package nvmpi was not found in the pkg-config search path`.

**Note.** Current FFmpeg builds do not use pkg-config for libnvmpi at all (it is
dlopened at runtime, `-ldl` only), so this error comes from an old patched tree:
re-run `scripts/ffpatch.sh` on a clean FFmpeg tree. libnvmpi itself is installed
from a jetson-nvmpi release (`libnvmpi1` deb).

**Cause (old trees).** After installing `libnvmpi`, the linker cache and the pkg-config
search path do not yet include the install prefix.

**Resolution.**

```bash
sudo ldconfig
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH
pkg-config --libs nvmpi   # expect: -lnvmpi
```

Persist `PKG_CONFIG_PATH` in your shell profile if you build FFmpeg often. See
the [verification steps](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install#verifying-the-installation).

**References.** [Keylost#22](https://github.com/Keylost/jetson-ffmpeg/issues/22),
[Keylost#36](https://github.com/Keylost/jetson-ffmpeg/issues/36).

## glibc ≥ 2.34 pthread_join segfault

**Symptom.** Segfault on teardown / `pthread_join` on newer toolchains, building
on Ubuntu 22.04-class systems or recent JetPack.

**Cause.** glibc 2.34 folded `libpthread` into `libc`, which broke the NVIDIA
sample-class `NvV4l2ElementPlane` thread join against the original prebuilt
objects.

**Resolution.** **Fixed in this fork** ([#6](https://github.com/gjrtimmer/jetson-ffmpeg/issues/6))
by vendoring a patched `NvV4l2ElementPlane`. Build normally with
[`scripts/build.sh`](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install)
on a current system — no manual workaround is needed.

**References.** [Keylost#21](https://github.com/Keylost/jetson-ffmpeg/issues/21),
[Keylost PR#48](https://github.com/Keylost/jetson-ffmpeg/pull/48), local [#6](https://github.com/gjrtimmer/jetson-ffmpeg/issues/6).

## Ubuntu 22.04 builds

**Symptom.** Build failures specific to Ubuntu 22.04 / newer host libraries.

**Cause.** Same root as the glibc ≥ 2.34 item above; historically people worked
around it with a `linux-libc-dev` downgrade.

**Resolution.** The `linux-libc-dev` workaround is **no longer required** — the
vendored fix from [#6](https://github.com/gjrtimmer/jetson-ffmpeg/issues/6) makes
22.04 builds work out of the box. See [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install).
(Cross-building libnvmpi with stubs moved to jetson-nvmpi.)

**References.** [Keylost#21](https://github.com/Keylost/jetson-ffmpeg/issues/21),
[Keylost PR#48](https://github.com/Keylost/jetson-ffmpeg/pull/48).

## Does FFmpeg need libnvmpi.so installed to run?

No. Since v3.7.0, FFmpeg loads `libnvmpi.so` at runtime via `dlopen` — it is no longer a link-time dependency. FFmpeg starts and runs normally without `libnvmpi.so` installed; software codecs are unaffected. The library is only needed when you actually use an nvmpi hardware codec.

If `libnvmpi.so` is missing at runtime and you try to use an nvmpi codec, FFmpeg prints a clear error message telling you to install it:

```
[h264_nvmpi @ ...] Failed to load libnvmpi.so. Install libnvmpi to use hardware acceleration.
```

Install libnvmpi from a jetson-nvmpi release: the `libnvmpi1` deb (see [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install#step-1-install-libnvmpi)).

## Every hw suite times out when I run hw-all.sh from a terminal

**Symptom.** Every suite reports `time out (hung; hard-killed)` when `test/hw-all.sh` is started from an interactive terminal.

**Cause.** ffmpeg runs under `timeout` with the terminal as stdin and receives SIGTTOU ([#136](https://github.com/gjrtimmer/jetson-ffmpeg/issues/136)).

**Fix.** Fixed after v4.0.2: suites read stdin from `/dev/null` and Ctrl-C stops everything cleanly. On v4.0.2 and older run `test/hw-all.sh </dev/null`. Details: [Testing, Running from a terminal](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing#running-from-a-terminal).
