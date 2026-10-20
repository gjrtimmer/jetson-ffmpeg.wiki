# FAQ — Hardware & Platform Limits

These are silicon constraints, not software bugs. No patch to this project can
change them; the answer is to design around them.

← Back to [FAQ](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/FAQ)

## Encoder maximum resolution is 4K

**Symptom.** Encoding above 3840×2160 fails, produces garbage, or the encoder
refuses to initialize.

**Cause.** The Jetson NVENC engine has a hardware maximum resolution. This is a
property of the silicon, exposed through the V4L2 encoder — it cannot be lifted
in software.

**Resolution.** Keep encode resolution within the module's NVENC limit. For
larger frames, downscale first (the decoder's hardware `-resize` via VIC can
help — see [Scripts and Commands](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Scripts-and-Commands)) or use a software encoder for the oversized leg.

**References.** [Keylost#3](https://github.com/Keylost/jetson-ffmpeg/issues/3),
[Keylost#44](https://github.com/Keylost/jetson-ffmpeg/issues/44),
NVIDIA forum [t/298688](https://forums.developer.nvidia.com/t/298688).

## Orin Nano has no NVENC

**Symptom.** `h264_nvmpi` / `hevc_nvmpi` encoders are missing or fail on an
Orin Nano, while decoding works.

**Cause.** The Orin Nano module ships **without an NVENC encode engine** — it is
decode-only. NVDEC (decode) and VIC (scaling) are present; NVENC is not.

**Resolution.** Use an Orin NX or AGX Orin for hardware encode, or fall back to
a software encoder (`libx264`/`libx265`) on the Nano. Decode + transcode-to-file
of pre-encoded streams still benefits from NVDEC.

**References.** [Keylost#43](https://github.com/Keylost/jetson-ffmpeg/issues/43).
See the per-module matrix in [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility).

## Width/height alignment (mod-16)

**Symptom.** Output has the wrong size, a green stripe along an edge, or padding
artifacts when the dimensions are not multiples of 16.

**Cause.** The hardware codec works on macroblock/CTU-aligned surfaces. Widths
and heights that are not aligned (commonly to 16) get padded by the hardware,
which surfaces as the green line or an off-by-a-few output size.

**Resolution.** Use dimensions that are multiples of 16, or explicitly `pad`/
`crop` in the filter graph so the encoded surface is aligned and the displayed
area is exact.

**References.** [jocover#8](https://github.com/jocover/jetson-ffmpeg/issues/8),
[jocover#101](https://github.com/jocover/jetson-ffmpeg/issues/101),
[jocover#51](https://github.com/jocover/jetson-ffmpeg/issues/51).

## VP8 availability

**Symptom.** Older reports of a "missing definition" for VP8; VP8 decode not
available on some modules.

**Cause.** VP8 hardware decode support varies by silicon generation and has been
**removed on newer Jetson modules**. The jocover-era reports predate the current
codec-type mapping.

**Resolution.** Check your module's decode capabilities. Where VP8 hardware is
absent, decode VP8 in software. The hardware decode suite skips VP8/VP9 when the
codec is unavailable rather than failing.

**References.** [jocover#71](https://github.com/jocover/jetson-ffmpeg/issues/71),
[jocover#72](https://github.com/jocover/jetson-ffmpeg/issues/72).
Codec matrix: [Compatibility](https://github.com/gjrtimmer/jetson-ffmpeg/wiki/Compatibility).

---

## AV1 is decode only and Orin plus JetPack 6 only

**Symptom.** `av1_nvmpi` fails to initialise, or decodes 0 frames from a short clip.

**Cause.** AV1 hardware decode needs the Orin NVDEC and JetPack 6. There is no
AV1 encoder in `av1_nvmpi`. On JetPack 5 and on Xavier and earlier, libnvmpi
cannot create the decoder and init fails cleanly. libnvmpi older than 4.2.0 has
no AV1 support. Without `-flags low_delay` FFmpeg drains the decoder
non-blocking, so short clips can return 0 frames.

**Resolution.** Install jetson-nvmpi >= 4.2.0 on an Orin module with JetPack 6
and decode with `-flags low_delay -c:v av1_nvmpi`. Elsewhere decode AV1 in software.
