# FAQ — Versions & Compatibility

← Back to [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ)

## Which FFmpeg versions are supported?

**Answer.** As of v4.0.0, the integration patches cover **FFmpeg 6.0, 6.1, 7.0,
7.1, 8.0, 8.1, and 9.0** (libavcodec 60–63). **FFmpeg 9.0** (libavcodec 63) is supported from v4.0.0, the first release with 9.0.
[`scripts/ffpatch.sh`](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands#scriptsffpatchsh--patch-a-ffmpeg-tree)
auto-detects the version of a checked-out FFmpeg tree and applies the matching
patch, idempotently.

**Retired versions.** FFmpeg **4.2** and **4.4** (libavcodec 58) were supported
in v2.x releases but are retired as of v3.0.0. Users on Nano/TX1 hardware that
cannot run FFmpeg 6.0+ should use
[v2.10.0](https://github.com/gjrtimmer/jetson-ffmpeg/releases/tag/v2.10.0).

**Why it varies.** FFmpeg's codec API drifted across these releases
(`AVCodec`→`FFCodec` at v60, the `receive_packet` encode API, the
`FF_PROFILE_*`→`AV_PROFILE_*` rename at v62.11). With 4.x dropped, the remaining
version logic is minimal — only the `AV_PROFILE` rename at 62.11 needs a guard.
See the [Development Guide](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Development-Guide#version-compatibility-notes).

**References.** [Keylost#6](https://github.com/Keylost/jetson-ffmpeg/issues/6),
[Keylost#13](https://github.com/Keylost/jetson-ffmpeg/issues/13),
[Keylost#28](https://github.com/Keylost/jetson-ffmpeg/issues/28),
[Keylost PR#19](https://github.com/Keylost/jetson-ffmpeg/pull/19).
Full matrix: [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility).

## Can I use FFmpeg git master?

**Answer.** Yes, best effort. `scripts/ffpatch.sh` keys on the libavcodec major
version, and master reports 63, so it gets the 9.0 overlay and normally patches
and builds. CI validates released versions only (6.0 to 9.0). Master is the
development line after 9.0 (for example libavcodec 63.2 versus 63.1 in 9.0.x),
not "9.0.x plus", so an upstream API change can break the patch or the build
without notice.

**Workaround / how.** Patch and build your own checkout with
`scripts/build.sh --ffmpeg /path/to/ffmpeg`, and keep a release next to it to
compare when something fails. See
[Several FFmpeg versions side by side](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Build-and-Install#several-ffmpeg-versions-side-by-side).

## HEVC over RTMP

**Symptom.** Streaming HEVC (H.265) over RTMP fails or is rejected by the muxer
on older FFmpeg.

**Cause.** HEVC-in-RTMP requires the **Enhanced RTMP** specification, which
landed in **FFmpeg ≥ 6.1**. Earlier FFmpeg cannot carry HEVC over RTMP at all —
this is an FFmpeg/muxer capability, not an nvmpi limitation.

**Resolution.** Use one of the FFmpeg **6.1 / 7.x / 8.x** patches (or a matching
[release build](https://github.com/gjrtimmer/jetson-ffmpeg/releases)) and an
endpoint that speaks Enhanced RTMP.

**References.** [Keylost#35](https://github.com/Keylost/jetson-ffmpeg/issues/35).
