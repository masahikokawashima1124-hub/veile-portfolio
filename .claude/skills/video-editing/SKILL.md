---
name: video-editing
description: >
  Edit video files locally using ffmpeg — trimming/cutting, concatenating clips,
  resizing/cropping for social aspect ratios (9:16, 1:1, 16:9), burning in text
  or subtitles, mixing/replacing background music, adjusting volume and fades,
  color correction, format conversion and compression, extracting thumbnails,
  and changing playback speed. Use this skill whenever the user asks to edit,
  trim, cut, crop, resize, convert, compress, speed up/slow down a video, add
  text/captions/subtitles/music/BGM to a video, extract a frame or thumbnail,
  or otherwise manipulate a local video file (.mp4, .mov, .mkv, .webm, etc.) —
  even if they just say "この動画を編集して" or paste a file path without
  spelling out ffmpeg by name. All commands in this skill run locally via the
  `ffmpeg`/`ffprobe` CLIs.
---

# Video Editing (ffmpeg)

This skill turns natural-language editing requests into `ffmpeg` commands run
locally via Bash. It assumes ffmpeg does the heavy lifting — your job is to
pick the right filter/command pattern below, adapt it to the user's file and
parameters, run it, and confirm the result.

## 0. Setup check

Before running anything, verify ffmpeg is installed:

```bash
which ffmpeg && ffmpeg -version | head -1
```

If it's missing, tell the user to install it rather than trying to work around
it — there's no good pure-Python substitute for real video encoding:

- macOS: `brew install ffmpeg`
- Ubuntu/Debian: `sudo apt install ffmpeg`
- Windows: `choco install ffmpeg` (or download from ffmpeg.org and add to PATH)

## 1. Always probe first

Never guess a video's duration, resolution, framerate, or codec — read it:

```bash
ffprobe -v error -show_entries format=duration:stream=width,height,codec_name,r_frame_rate,codec_type -of default=noprint_wrappers=1 input.mp4
```

This matters because trim points, crop math, and speed-filter output all
depend on the source's real dimensions and duration, and because knowing the
codec tells you whether a stream-copy operation (fast, no quality loss) is
even possible.

## 2. Core principle: stream copy vs. re-encode

Every operation below is either:

- **Stream copy** (`-c copy`): near-instant, zero quality loss, but can only
  cut/join/remux — it **cannot** apply filters, and cuts snap to the nearest
  keyframe (so a `-ss 1 -to 3 -c copy` trim might actually start at 0.8s or
  1.2s, not exactly 1.0s).
- **Re-encode** (`-c:v libx264 -c:a aac`, etc.): slower, but frame-accurate
  and required for any filter (crop, text, color, speed, resize...).

Default to re-encoding with `-c:v libx264 -crf 18 -preset medium -c:a aac
-b:a 192k` unless the user explicitly wants speed over precision (e.g. a
rough trim of a long file) or is just remuxing containers. `-crf 18` is
visually near-lossless; use `-crf 23` (the libx264 default) for smaller,
still-good-quality files, and lower CRF (e.g. 16-18) when the source will be
re-edited again later and shouldn't lose more quality each pass.

## 3. Output file naming

Never overwrite the user's original file. Write to a new file with a suffix
describing the operation, e.g. `input.mp4` → `input_trimmed.mp4`,
`input_9x16.mp4`, `input_final.mp4`. If the user gives an output name, use it.

## 4. Operations

### Trim / cut

Precise (re-encode), for when the exact in/out point matters:

```bash
ffmpeg -i input.mp4 -ss 00:00:05 -to 00:00:12 -c:v libx264 -crf 18 -c:a aac output.mp4
```

Fast (stream copy), for rough cuts on long files where a fraction of a
second of slack is fine:

```bash
ffmpeg -ss 00:00:05 -to 00:00:12 -i input.mp4 -c copy output.mp4
```

Note `-ss` **before** `-i` seeks fast but snaps to keyframes; `-ss` **after**
`-i` (as in the precise example) is frame-accurate but slower to seek. Put
`-ss`/`-to` after `-i` whenever precision matters.

### Concatenate multiple clips

Only works directly (no re-encode) if all clips share the same codec,
resolution, and framerate — check with ffprobe first.

```bash
printf "file '%s'\n" clip1.mp4 clip2.mp4 clip3.mp4 > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```

If the clips differ (different codecs/resolutions/sources), re-encode
through `filter_complex concat` instead, normalizing resolution first:

```bash
ffmpeg -i clip1.mp4 -i clip2.mp4 -filter_complex \
  "[0:v]scale=1920:1080,setsar=1[v0];[1:v]scale=1920:1080,setsar=1[v1];[v0][0:a][v1][1:a]concat=n=2:v=1:a=1[v][a]" \
  -map "[v]" -map "[a]" -c:v libx264 -crf 18 -c:a aac output.mp4
```

`list.txt` paths are relative to where `list.txt` lives (or absolute) — use
`-safe 0` when paths aren't in ffmpeg's default-safe subset.

### Resize / crop for social aspect ratios

Crop-to-fill (no letterboxing, crops the sides/top-bottom) — most common for
Reels/Shorts/TikTok (9:16) or square feeds (1:1):

```bash
# 9:16 (e.g. 1080x1920) — crop width to match height's aspect, then scale
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy output_9x16.mp4

# 1:1 square
ffmpeg -i input.mp4 -vf "crop=ih:ih,scale=1080:1080" -c:a copy output_1x1.mp4

# 16:9 widescreen from a taller source
ffmpeg -i input.mp4 -vf "crop=iw:iw*9/16,scale=1920:1080" -c:a copy output_16x9.mp4
```

Fit-inside instead (letterbox/pillarbox, keeps the whole frame):

```bash
ffmpeg -i input.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:color=black" -c:a copy output.mp4
```

Ask the user which they want if it's ambiguous — crop loses content at the
edges, pad adds bars. `-c:a copy` is fine here since audio isn't touched by
video filters.

### Text / captions / subtitles

Burned-in text overlay (permanent, not a toggleable subtitle track):

```bash
ffmpeg -i input.mp4 -vf "drawtext=text='Your Text Here':fontcolor=white:fontsize=48:x=(w-text_w)/2:y=h-150:box=1:boxcolor=black@0.5:boxborderw=15" -c:a copy output.mp4
```

Key `drawtext` params: `x`/`y` position the text (the `(w-text_w)/2` idiom
centers it horizontally), `box=1` + `boxcolor` draws a readable background
plate, `fontfile=/path/to/font.ttf` picks a specific font if the default
looks wrong. Escape any literal `:` or `'` inside the text string with `\`.

Burning in an existing `.srt` subtitle file (accurate timing, styled):

```bash
ffmpeg -i input.mp4 -vf "subtitles=captions.srt:force_style='FontSize=24,PrimaryColour=&HFFFFFF&,Outline=1'" -c:a copy output.mp4
```

If the user hasn't given you an SRT and just wants a caption at a specific
time, `drawtext` with `enable='between(t,START,END)'` shows/hides text at a
given timestamp range:

```bash
ffmpeg -i input.mp4 -vf "drawtext=text='Intro':fontsize=48:fontcolor=white:x=(w-text_w)/2:y=100:enable='between(t,0,3)'" -c:a copy output.mp4
```

### Background music / audio mixing

Mix BGM under the existing audio (ducking the music so dialogue stays
audible — adjust `weights` to taste, e.g. `1 0.3` keeps original audio at
full volume and music quiet):

```bash
ffmpeg -i input.mp4 -i music.mp3 -filter_complex \
  "[0:a][1:a]amix=inputs=2:duration=shortest:weights=1 0.3[a]" \
  -map 0:v -map "[a]" -c:v copy -shortest output.mp4
```

Replace the audio entirely:

```bash
ffmpeg -i input.mp4 -i music.mp3 -map 0:v -map 1:a -c:v copy -shortest output.mp4
```

Volume adjustment (`2.0` = double, `0.5` = half) and fade in/out:

```bash
ffmpeg -i input.mp4 -af "volume=1.5,afade=t=in:st=0:d=1,afade=t=out:st=DURATION_MINUS_2:d=2" -c:v copy output.mp4
```

Get `DURATION_MINUS_2` from the ffprobe duration you already read in step 1
(fade-out start time = total duration − fade length).

### Color correction / filters

Basic brightness/contrast/saturation (`eq` filter, values are relative —
1.0 = unchanged for contrast/saturation, 0 = unchanged for brightness):

```bash
ffmpeg -i input.mp4 -vf "eq=brightness=0.05:contrast=1.1:saturation=1.2" -c:a copy output.mp4
```

Applying a `.cube` LUT for a cinematic grade:

```bash
ffmpeg -i input.mp4 -vf "lut3d=file=cinematic.cube" -c:a copy output.mp4
```

Common combo (slightly warmer, more contrast, less saturated — a common
"filmic" look) is just multiple `eq`/`colorbalance` filters chained with commas
in one `-vf`; see `references/filters-and-quality.md` for more filter
recipes (vignette, sharpen, denoise, black & white) if the user wants
something beyond basic eq/LUT adjustments.

### Format conversion / compression / export

Convert container/codec (e.g. .mov → .mp4 for web, or any format → H.264/AAC):

```bash
ffmpeg -i input.mov -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 192k output.mp4
```

Target a specific file size or bitrate (useful for "make this small enough to
email/upload" requests) — compute bitrate from target size and duration, or
just pick a CRF: higher CRF = smaller file, lower quality. `-crf 28` is
noticeably compressed but usually acceptable for quick shares; `-crf 18-20`
is close to visually lossless.

Downscale resolution to shrink file size further:

```bash
ffmpeg -i input.mp4 -vf "scale=1280:-2" -c:v libx264 -crf 23 -c:a aac output.mp4
```

(`-2` keeps height divisible by 2, which H.264 requires, while preserving
aspect ratio.)

See `references/filters-and-quality.md` for a fuller table of CRF/bitrate
tradeoffs and codec choices (H.264 vs H.265/HEVC vs VP9) if the user has
specific compatibility or size constraints.

### Thumbnail / frame extraction

Single frame at a specific timestamp:

```bash
ffmpeg -i input.mp4 -ss 00:00:05 -vframes 1 thumbnail.jpg
```

One frame every N seconds (e.g. for a contact sheet or preview grid):

```bash
ffmpeg -i input.mp4 -vf "fps=1/5" frame_%03d.jpg
```

### Playback speed

Speed up or slow down video **and** keep audio in sync — `setpts` handles
video, `atempo` handles audio, and they use inverse factors (2x speed = video
`setpts=0.5*PTS`, audio `atempo=2.0`):

```bash
ffmpeg -i input.mp4 -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" output_2x.mp4
```

For slow motion (0.5x), invert: `setpts=2.0*PTS` and `atempo=0.5`. Note
`atempo` only accepts 0.5–2.0 per instance — for more extreme speed changes,
chain it twice, e.g. 4x speed audio is `atempo=2.0,atempo=2.0`.

## 5. Combining multiple operations

Chain filters in one `-vf`/`-filter_complex` pass rather than running ffmpeg
multiple times — it's faster and avoids repeated quality loss from stacked
re-encodes. Filters separated by commas run in sequence:

```bash
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920,eq=contrast=1.1,drawtext=text='VEILE':fontsize=48:fontcolor=white:x=(w-text_w)/2:y=100" -c:a copy output.mp4
```

If the request mixes video filters with audio changes (e.g. crop + BGM),
combine the `-vf` filters for video with a separate `-af`/`amix` for audio in
the same command rather than doing two passes.

## 6. After running a command

- Confirm success by checking the output file exists and re-probing it
  (`ffprobe ... output.mp4`) to report back duration/resolution — don't just
  assume a zero exit code means the result is correct.
- If ffmpeg errors, read the actual error message (common ones: mismatched
  stream counts in `-map`, invalid filter syntax, incompatible codecs for
  `-c copy`) rather than guessing — ffmpeg's errors are usually specific
  enough to fix directly.
- Tell the user where the output file is and, briefly, what was done.
