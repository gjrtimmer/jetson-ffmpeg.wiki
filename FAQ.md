# FAQ & Known Limitations

Answers to the recurring questions that show up across the jocover and Keylost
trackers, plus what this fork fixes and adds. Each entry follows
**symptom → cause → resolution/workaround → references**, and cites the upstream
issues so searchers land here.

> Sourced from the 237-fork network sweep — see [Fork Network Overview](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Network-Overview), the [full report](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Analysis-Report), and the [cross-referenced results](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Analysis-Results).

## Sections

| Page | Covers |
|------|--------|
| [Hardware & Platform Limits](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Hardware-and-Platform) | 4K encode cap, Orin Nano has no NVENC, mod-16 alignment, VP8 availability |
| [Versions & Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Versions-and-Compatibility) | Supported FFmpeg 4.2→8.0 matrix, HEVC-over-RTMP needs ≥ 6.1 |
| [Build & Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Build-and-Install) | pkg-config "nvmpi not found", glibc ≥ 2.34 segfault, Ubuntu 22.04 |
| [Performance](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Performance) | `WITH_NVUTILS` CPU delta, max-perf-mode speedup, long-decode CPU rise, pool sizing |
| [Features & Fork Differences](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Features-and-Fork-Differences) | What this fork fixed vs jocover/Keylost, and the roadmap |

## Quick answers

- **"Which FFmpeg versions are supported?"** → 4.2, 4.4, 6.0, 6.1, 7.0, 7.1, 8.0. See [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility).
- **"Can the Orin Nano encode?"** → No NVENC silicon; decode-only. [Details](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Hardware-and-Platform#orin-nano-has-no-nvenc).
- **"Encode above 4K fails."** → NVENC hardware cap, not software-fixable. [Details](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Hardware-and-Platform#encoder-maximum-resolution-is-4k).
- **"pkg-config can't find nvmpi."** → `PKG_CONFIG_PATH` + `ldconfig`. [Details](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Build-and-Install#pkg-config-cannot-find-nvmpi).
- **"Segfault on Ubuntu 22.04 / glibc ≥ 2.34."** → fixed in this fork. [Details](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Build-and-Install#glibc--234-pthread_join-segfault).
