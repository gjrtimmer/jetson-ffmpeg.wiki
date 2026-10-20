# FAQ — Performance

← Back to [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ) · See also [Thread Safety Model](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Thread-Safety)

## `WITH_NVUTILS` CPU usage looks ~20% higher

**Symptom.** CPU usage measured with the newer `NvBufSurface`/NvUtils path
(`WITH_NVUTILS`, JetPack 5+) appears ~20% higher than the legacy `nvbuf_utils`
path.

**Cause.** This is largely a **measurement-methodology difference**, not a real
regression — different buffer APIs and accounting, different sampling. The delta
reported upstream is sensitive to how CPU is measured.

**Resolution.** Compare like-for-like: same clocks, same `tegrastats`/`top`
methodology, steady state. The build auto-selects the buffer API by probing for
`nvbufsurface.h`; you do not choose it manually. See the
[NvUtils vs nvbuf_utils](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#nvutils-vs-nvbuf_utils)
notes.

**References.** [Keylost#11](https://github.com/Keylost/jetson-ffmpeg/issues/11).

## Decode is slow — max performance mode

**Symptom.** Decode throughput is far below the hardware's capability.

**Cause.** Without max-clock/performance hints the engine and DPB defaults leave
performance on the table.

**Resolution.** This fork enables `setMaxPerfMode` and supports optional DPB
disable and `poc-type=2`, yielding **up to ~6× decode speedup**
([#9](https://github.com/gjrtimmer/jetson-ffmpeg/issues/9)). Also run the board
in its max clocks (`nvpmodel` / `jetson_clocks`) for benchmarking.

**References.** local [#9](https://github.com/gjrtimmer/jetson-ffmpeg/issues/9),
upstream perf discussion in the [fork analysis](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Fork-Analysis-Results#3-cross-fork-dependency-graph).

## CPU rises during long h264_nvmpi decode sessions

**Symptom.** During long-running H.264 decode, CPU usage climbs over time.

**Cause.** Under investigation — possible buffer-recycling or accounting growth
over a long session.

**Resolution.** Tracked in [#24](https://github.com/gjrtimmer/jetson-ffmpeg/issues/24)
(upstream [Keylost#41](https://github.com/Keylost/jetson-ffmpeg/issues/41)). If
you can reproduce with a minimal stream + duration, attach `tegrastats` over
time to that issue.

**References.** [#24](https://github.com/gjrtimmer/jetson-ffmpeg/issues/24),
[Keylost#41](https://github.com/Keylost/jetson-ffmpeg/issues/41).

## Tuning the buffer pools

**Symptom.** `EAGAIN` under load, or memory/latency you want to trade off.

**Cause.** The frame/packet pools and decoder input chunk size are fixed at
compile time upstream.

**Resolution.** This fork exposes `frame_pool_size`, `packet_pool_size`, and
`chunk_size` as AVOptions ([#11](https://github.com/gjrtimmer/jetson-ffmpeg/issues/11)).
Boundary behavior (min=1, max=32) is regression-guarded by the
`hw-decoder-pool` / `hw-encoder-pools` suites — see [Testing](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Testing).

**Non-blocking encode (`-nonblocking 1`).** With libnvmpi 4.0.7 or newer,
`send_frame` returns `EAGAIN` (back-pressure) instead of dropping an access
unit when the packet pool cannot hold every unit in flight, and the end-of-stream
marker is never refused. Use `packet_pool_size >= encoder delay + 1`; the default
(10) is fine. When the last send was refused, the wrapper waits (bounded by
`wait_timeout`) for a packet, so even tiny pools make progress
([#125](https://github.com/gjrtimmer/jetson-ffmpeg/issues/125)).

**References.** local [#11](https://github.com/gjrtimmer/jetson-ffmpeg/issues/11),
upstream [Keylost#38](https://github.com/Keylost/jetson-ffmpeg/issues/38).
