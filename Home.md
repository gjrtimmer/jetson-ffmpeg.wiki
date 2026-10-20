# jetson-ffmpeg Wiki

Hardware-accelerated H.264/HEVC/MPEG-2/MPEG-4/VP8/VP9/AV1/MJPEG video **encode/decode on
NVIDIA Jetson**, fully integrated into FFmpeg.

Every Jetson module ships dedicated silicon (NVDEC/NVENC/VIC) for video, but a
stock FFmpeg build cannot use it. **jetson-ffmpeg** bridges that gap with two
components:

- **libnvmpi** ([jetson-nvmpi](https://github.com/gjrtimmer/jetson-nvmpi) repo) — a lightweight shared library wrapping NVIDIA's Jetson
  Multimedia API (V4L2/NvBuffer) behind a simple C interface.
- **FFmpeg patches** — register native `*_nvmpi` decoders and encoders that
  drive the hardware through libnvmpi.

```bash
ffmpeg -c:v h264_nvmpi -i input.mp4 -c:v hevc_nvmpi -b:v 4M output.mp4
```

## Documentation map

```mermaid
graph TD
    H["🏠 Home"]
    H --> U["📦 Usage & Runtime"]
    H --> F["❓ FAQ & Known Limitations"]
    H --> D["🛠 Development"]
    H --> C["⚙️ CI / Infrastructure"]
    H --> P["🔬 Project / Fork Analysis"]

    U --> U1["Build and Install"]
    U --> U2["Compatibility"]
    U --> U3["Scripts and Commands"]

    F --> F1["Hardware & Platform Limits"]
    F --> F2["Versions & Compatibility"]
    F --> F3["Build & Install"]
    F --> F4["Performance"]
    F --> F5["Features & Fork Differences"]

    D --> D1["Development Guide"]
    D --> D2["Architecture"]
    D --> D3["API Reference"]
    D --> D4["Thread Safety"]
    D --> D5["Dev Container"]
    D --> D6["Testing"]

    C --> C1["GitHub Actions / GitLab CI"]
    C --> C2["Runner setup (Manual / Kubernetes)"]
    C --> C3["Release Process"]

    P --> P1["Fork Network Overview"]
    P --> P2["Fork Analysis Report"]
    P --> P3["Fork Analysis Results"]
```

## Start here

| I want to… | Page |
|------------|------|
| **Install** libnvmpi (jetson-nvmpi release) and patch FFmpeg | [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install) |
| Check **codec / JetPack / FFmpeg** support | [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility) |
| Look up a **script, command, or alias** | [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands) |
| Solve a **common problem / limitation** | [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ) |
| **Contribute** code or add an FFmpeg version | [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide) |
| Understand the **C API** | [API Reference](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/API-Reference) |
| Set up **CI runners** | [GitHub Actions](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitHub-Actions) / [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI) |

## Performance

Hardware max-performance mode is enabled by default, lifting the NVDEC/NVENC
clock governor for maximum throughput:

| Workload | Without `max_perf` | With `max_perf` | Speedup |
|----------|-------------------|-----------------|---------|
| 720p H.264 decode | ~46 fps | ~290 fps | **~6×** |
| 4K HEVC decode | ~28 fps | ~64 fps | **~2.3×** |

Low-latency options: `disable_dpb` (decoder) skips picture-buffer reordering,
`poc_type=2` (encoder) removes reorder latency for H.264. More in the
[Performance FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Performance).

## Categories

- **📦 Usage & Runtime** — [Build and Install](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install) · [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility) · [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands)
- **❓ FAQ** — [Overview](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ) · [Hardware](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Hardware-and-Platform) · [Versions](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Versions-and-Compatibility) · [Build](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Build-and-Install) · [Performance](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Performance) · [Features](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ-Features-and-Fork-Differences)
- **🛠 Development** — [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide) · [Architecture](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Architecture) · [API Reference](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/API-Reference) · [Thread Safety](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Thread-Safety) · [Dev Container](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Dev-Container) · [Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing)
- **⚙️ CI / Infrastructure** — [GitHub Actions](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitHub-Actions) · [GitLab CI](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-CI) · [GitHub Runner Manual](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitHub-Runner-Manual) · [GitHub Runner Kubernetes](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitHub-Runner-Kubernetes) · [GitLab Runner Manual](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Manual) · [GitLab Runner Kubernetes](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/GitLab-Runner-Kubernetes) · [Release Process](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Release-Process)
- **🔬 Project / Fork Analysis** — [Fork Network Overview](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Network-Overview) · [Analysis Report](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Analysis-Report) · [Analysis Results](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Analysis-Results)

---

The [README](https://github.com/gjrtimmer/jetson-ffmpeg/blob/main/README.md) and
[CHANGELOG](https://github.com/gjrtimmer/jetson-ffmpeg/blob/main/CHANGELOG.md)
live in the repository; everything else is here in the wiki.
