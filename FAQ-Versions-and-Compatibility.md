# FAQ — Versions & Compatibility

← Back to [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ)

## Which FFmpeg versions are supported?

**Answer.** The integration patches cover **FFmpeg 4.2, 4.4, 6.0, 6.1, 7.0, 7.1,
and 8.0** (libavcodec 58 → 62). [`scripts/ffpatch.sh`](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands#scriptsffpatchsh--patch-a-ffmpeg-tree)
auto-detects the version of a checked-out FFmpeg tree and applies the matching
patch, idempotently.

**Why it varies.** FFmpeg's codec API drifted across these releases
(`AVCodec`→`FFCodec` at v60, the new `receive_packet` encode API, the
`FF_PROFILE_*`→`AV_PROFILE_*` rename at v62.11). Version logic is concentrated in
the shared codec sources with preprocessor guards rather than per-call `#ifdef`
sprawl — see the [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#version-compatibility-notes).

**References.** [Keylost#6](https://github.com/Keylost/jetson-ffmpeg/issues/6),
[Keylost#13](https://github.com/Keylost/jetson-ffmpeg/issues/13),
[Keylost#28](https://github.com/Keylost/jetson-ffmpeg/issues/28),
[Keylost PR#19](https://github.com/Keylost/jetson-ffmpeg/pull/19).
Full matrix: [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility).

## HEVC over RTMP

**Symptom.** Streaming HEVC (H.265) over RTMP fails or is rejected by the muxer
on older FFmpeg.

**Cause.** HEVC-in-RTMP requires the **Enhanced RTMP** specification, which
landed in **FFmpeg ≥ 6.1**. Earlier FFmpeg cannot carry HEVC over RTMP at all —
this is an FFmpeg/muxer capability, not an nvmpi limitation.

**Resolution.** Use one of the FFmpeg **6.1 / 7.x / 8.0** patches (or a matching
[release build](https://github.com/gjrtimmer/jetson-ffmpeg/releases)) and an
endpoint that speaks Enhanced RTMP.

**References.** [Keylost#35](https://github.com/Keylost/jetson-ffmpeg/issues/35).
