# Compatibility

Supported codecs, Jetson hardware, JetPack releases, and FFmpeg versions for
jetson-ffmpeg.

## Codec Support

| Codec        | Decoding | Encoding | FFmpeg codec name |
| ------------ | :------: | :------: | ----------------- |
| H.264 / AVC  |    ✅    |    ✅    | `h264_nvmpi`      |
| H.265 / HEVC |    ✅    |    ✅    | `hevc_nvmpi`      |
| MPEG-2       |    ✅    |    —     | `mpeg2_nvmpi`     |
| MPEG-4       |    ✅    |    —     | `mpeg4_nvmpi`     |
| VP8          |    ✅    |    —     | `vp8_nvmpi`       |
| VP9          |    ✅    |    —     | `vp9_nvmpi`       |
| MJPEG        |    ✅    |    ✅    | `mjpeg_nvmpi`     |
| AV1          |    ✅    |    —     | `av1_nvmpi`       |

AV1 is **decode only**, needs libnvmpi (jetson-nvmpi) >= 4.2.0 and works on
Orin-class modules with JetPack 6 only. On JetPack 5 and on Xavier and earlier
the decoder fails to initialise with a clean error. Use `-flags low_delay` so
FFmpeg drains the decoder blocking instead of non-blocking (otherwise short
clips can yield 0 frames).

Hardware-accelerated video scaling during decoding is also supported.

## FFmpeg Support

jetson-ffmpeg v3.0.0+ supports FFmpeg **6.0 through 8.1** (libavcodec 60–62); v4.0.0 adds FFmpeg **9.0**: FFmpeg 9.0 (libavcodec 63, libavutil 61, libavfilter 12; built from upstream `release/9.0`, latest tag n9.0.2) is supported from v4.0.0 (the first release with 9.0).

- Dedicated patches are provided and CI-tested for FFmpeg
  **6.0**, **6.1**, **7.0**, **7.1**, **8.0**, **8.1**, and **9.0** (patch `ffmpeg/patches/ffmpeg9.0_nvmpi.patch`, no per-version overlay, `ffpatch.sh` anchors unchanged, no libnvmpi change needed).
- `scripts/ffpatch.sh` auto-detects the version of the FFmpeg tree it patches.

### Retired FFmpeg versions

FFmpeg **4.2** and **4.4** (libavcodec 58) were supported in **v2.x releases**
but are retired as of v3.0.0. These versions used the legacy `AVCodec` interface
and the old `encode2` API, which have been removed to simplify the codebase.
Users on older Jetson hardware (Nano, TX1) that cannot run FFmpeg 6.0+ should
use the [v2.10.0 release](https://github.com/gjrtimmer/jetson-ffmpeg/releases/tag/v2.10.0).

## Jetson / JetPack Support

| Symbol | Meaning                                          |
| :----: | ------------------------------------------------ |
|   ✅   | Tested on real hardware (CI)                     |
|   🔵   | Untested — expected to work                      |
|   ➖   | No JetPack release available for this platform   |

Hardware testing in CI currently covers a single device: **Orin NX on
JetPack 6 (L4T r36.4)**. All other platform/JetPack combinations are
untested in this project, even where the underlying code paths are the
same. The matrix is split by JetPack generation; platforms without a
JetPack release in a generation are omitted from that table.

### JetPack 5.x – 6.x

| JetPack | AGX Xavier | Xavier NX | AGX Orin | Orin NX | Orin Nano |
| ------- | :--------: | :-------: | :------: | :-----: | :-------: |
| 6.2.x   |     ➖     |    ➖     |    🔵    |   🔵    |    🔵     |
| 6.1.x   |     ➖     |    ➖     |    🔵    |   ✅    |    🔵     |
| 6.0.x   |     ➖     |    ➖     |    🔵    |   🔵    |    🔵     |
| 5.1.x   |     🔵     |    🔵     |    🔵    |   🔵    |    🔵     |
| 5.0.x   |     🔵     |    🔵     |    🔵    |   ➖    |    ➖     |

### JetPack 4.x

JetPack 4.x uses the legacy `nvbuf_utils` buffer API (instead of
`NvBufSurface` on JetPack 5+). The code supports it, but this build path
is not currently exercised by CI.

| JetPack | TX1 | TX2 | TX2i | Nano | AGX Xavier | Xavier NX |
| ------- | :-: | :-: | :--: | :--: | :--------: | :-------: |
| 4.6.x   | 🔵  | 🔵  |  🔵  |  🔵  |     🔵     |    🔵     |
| 4.5.x   | 🔵  | 🔵  |  🔵  |  🔵  |     🔵     |    🔵     |
| 4.4.x   | 🔵  | 🔵  |  🔵  |  🔵  |     🔵     |    🔵     |
| 4.3.x   | 🔵  | 🔵  |  🔵  |  🔵  |     🔵     |    ➖     |
| 4.2.x   | 🔵  | 🔵  |  🔵  |  🔵  |     🔵     |    ➖     |
| 4.1.x   | ➖  | ➖  |  ➖  |  ➖  |     🔵     |    ➖     |

### JetPack 3.2 – 3.3 (legacy)

The Jetson Multimedia API that libnvmpi is built on (V4L2 codecs +
`nvbuf_utils`, shipped as `tegra_multimedia_api`) first appeared around
L4T r28 / JetPack 3.2. Earlier JetPack releases (1.x – 3.1, and the TK1
platform entirely) do not provide this API and **cannot** be supported.

| JetPack | TX1 | TX2 | TX2i |
| ------- | :-: | :-: | :--: |
| 3.3.x   | 🔵  | 🔵  |  🔵  |
| 3.2.x   | 🔵  | 🔵  |  🔵  |
