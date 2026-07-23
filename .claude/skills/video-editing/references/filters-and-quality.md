# Filter recipes and quality/codec reference

Pulled out of SKILL.md to keep it lean — read this when the user wants a
look beyond basic trim/crop/text/color, or has specific size/compatibility
requirements for the exported file.

## More video filters

Chain any of these into a `-vf` (comma-separated, applied in order):

**Vignette** (darkened edges, cinematic look):
```
-vf "vignette"
```

**Sharpen** (`unsharp=luma_x:luma_y:luma_amount`, larger amount = stronger):
```
-vf "unsharp=5:5:1.0"
```

**Grayscale / black & white** (`hue=s=0` desaturates without touching
brightness/contrast, unlike `eq=saturation=0` which behaves the same but is
less idiomatic):
```
-vf "hue=s=0"
```

**Denoise** (`hqdn3d`, useful for noisy/grainy low-light footage before other
filters — apply it first in the chain so later filters aren't sharpening
noise):
```
-vf "hqdn3d,eq=contrast=1.1"
```

**Vintage/filmic look** (slightly desaturated, warmer, more contrast — chain
eq + a subtle vignette):
```
-vf "eq=contrast=1.15:saturation=0.85:gamma_r=1.05,vignette"
```

## Codec choice for export

All three encoders below are available; pick based on what the user needs:

| Codec | Flag | Use when |
|---|---|---|
| H.264 | `-c:v libx264` | Default choice — universal compatibility (web, phones, editors). |
| H.265/HEVC | `-c:v libx265` | User wants smaller files at the same quality and confirms playback targets support it (recent phones/TVs, not all web browsers). Roughly 30-50% smaller than H.264 at equivalent quality. |
| VP9 | `-c:v libvpx-vp9 -c:a libopus`, `.webm` output | Web-first delivery (open format, no licensing), or the user explicitly wants `.webm`. |

For H.265, quality/size is still controlled by `-crf` but the useful range
shifts lower (roughly `-crf 24-28` looks similar to H.264's `-crf 18-23`):
```bash
ffmpeg -i input.mp4 -c:v libx265 -crf 26 -preset medium -c:a aac -b:a 192k output.mp4
```

For VP9/webm, use `-b:v 0` to enable pure CRF mode (otherwise ffmpeg targets
a bitrate instead):
```bash
ffmpeg -i input.mp4 -c:v libvpx-vp9 -crf 32 -b:v 0 -c:a libopus output.webm
```

## CRF cheat sheet (libx264)

| CRF | Result |
|---|---|
| 15-17 | Visually lossless, large files — use for intermediate edits that will be re-encoded again later. |
| 18-20 | High quality, reasonable size — good default for final delivery. |
| 21-24 | Noticeable but often acceptable compression — good for quick shares, previews. |
| 25-28 | Clearly compressed — use only when file size is the priority (email attachments, slow uploads). |

Lower CRF = higher quality = bigger file. There's no universal "best" value;
if the user gives a target file size instead of a quality preference, compute
an approximate bitrate (`target_size_bits / duration_seconds`) and use
`-b:v <bitrate> -maxrate <bitrate> -bufsize <2x bitrate>` instead of CRF, or
just try a CRF, check the resulting file size, and adjust.

## `-preset` speed/efficiency tradeoff (libx264/libx265)

`-preset` (ultrafast → veryslow) trades encode time for compression
efficiency at the same CRF — slower presets produce smaller files at
equivalent quality, but take longer. `medium` (the default) is a reasonable
default; use `fast` or `faster` for quick iterations while the user is still
deciding on parameters, and `slow`/`slower` for a final export where file
size matters and encode time doesn't.
