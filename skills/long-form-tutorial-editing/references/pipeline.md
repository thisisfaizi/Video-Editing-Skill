# Pipeline: scripts, numbers and patterns

One project folder per episode (a HyperFrames project): `assets/{source,body,music,brand,brand-video,fonts,sfx}`,
`work/` (scripts), `renders/`, `youtube/`. Python with numpy/scipy/soundfile/PIL; ffmpeg; whisper.cpp; node for
HyperFrames. Re-running after any cut change:

```
python3 edl.py && python3 conform.py && python3 cursor.py body && python3 cursor.py cold \
  && python3 subs_src.py && python3 build.py && python3 music_mix.py && python3 srt.py
```

## sources.py: one source clock

- Per Cap segment: `display.mp4` -> screen (fps=60, CRF 15, GOP 60), `camera.mp4` offset by its `start_time` -> 30 fps,
  `system_audio.ogg` -> game/app audio. Per part: the voice export trimmed/padded to the part's length.
- Concatenate into `assets/source/{screen.mp4, camera.mp4, voice-enhanced.wav, game-audio.wav}` + `sources.json`
  (`clock: [{part, segment, start, duration}, ..., {part, part_start, part_end}]`).
- **Dubbed part:** the voiceover was recorded against Cap's *edited* timeline. If that timeline has crossfades between
  segments, the export clock is shorter than the raw segments: trim each segment's tail by the crossfade so the screen
  sits on the export clock (find the offset with thumbnail matching on motion windows, not on static screens).
- Delete per-segment temp files after the concat; the disk is usually the bottleneck.

## Voice for a dubbed part

`highpass=80, arnndn=m=<rnnoise model>:mix=1`, then per-region gain to the part's level (measure each recording
session's LUFS; levels drift when the mic or distance changed), `afftdn=nr=8:nf=-50`, `alimiter=0.89`. Target the
same LUFS as the enhanced parts, noise floor under -46 dB.

## edl.py: the cut list

- `REGIONS = [(part, from, to, kind, why)]` on the part clock. `kind = "talk"` (real time with automatic silence
  handling) or an integer rate (the whole range is a time-lapse: typing a long prompt, a screenshot tour).
- Gaps between regions are cut. `CUTS = [(part, from, to)]` removes retakes, stumbles, wrong-then-corrected claims,
  and stretches with nothing to see (windows being dragged around).
- Inside talk: `silencedetect=noise=-38dB:d=0.6` on the voice; motion = share of changed pixels per 0.5 s on a
  160x100 grey copy (`moving` if >= 15% of samples change > 0.3% of pixels, or the mean >= 0.8%).
  - silent >= 5 s and moving -> lapse (0.15 s of real time kept at each edge), rate from the length.
  - otherwise still -> 0.3 s kept; moving -> up to 1.5 s kept.
- Snap every piece to the 1/60 s grid; drop real-time slivers < 0.4 s and lapses whose output is < 0.5 s; merge touching
  real-time pieces. Output `edl.json: {segments: [{src_in, src_out, dst_in, rate}], body_duration, cold_open}`.
- `to_edit(src_t)` maps a source instant into the edit (None if cut); everything else (callouts, cues, camera scenes)
  is authored on the part clock and mapped through it, so a cut change never needs re-authoring.

## conform.py

- Video: one ffmpeg graph, `trim=start_frame:end_frame` per piece; lapses `setpts=(PTS-STARTPTS)/rate, fps=60,
  tpad=stop_mode=clone, trim=end_frame=n` (exact frame count). Camera the same at 30 fps.
- Audio: `atrim` per piece with 8 ms fades at every join; lapse pieces muted (`volume=0`) at the exact sample length.
- Voice `loudnorm=I=-14:TP=-1.5:LRA=11`. Cold-open pieces cut separately (screen scaled for the cold-open card).
- The screen and camera cuts are independent of the audio: run them as parallel processes.
- **Frame counts from the cumulative edit time**, not per piece: give piece i `round(dst_end*fps) - round(dst_in*fps)`
  frames. Rounding each piece on its own drifted a 30 fps camera 0.7 s behind the voice over 80 time-lapses.
- Memory: never hold a whole film's audio as float64 in numpy (several GB); stream in blocks. macOS grows swap on the
  boot disk, and that once filled the disk mid-encode and killed two ffmpeg jobs.

## cursor.py: pointer + privacy pass

Decode the body screen as raw yuv420p, map every output frame back to the source clock (lapses included), then per frame:
1. `privacy()`: pixelate the boxes active at that source time (24 px blocks, all three planes).
2. draw the pointer sprite (Cap's cursor images, 40 px glyph) at the cursor.json position for that time.
Encode with the same BT.709 tags (tag the raw input too, or it shifts ~1.3 Y levels). Also run it on the cold open.

## build.py + template.html (HyperFrames)

- One paused GSAP timeline on `window.__timelines["main"]`; media are `class="clip"` with `data-start/duration`.
- Camera: one element morphs bubble <-> full frame; framing per mode as `{scale, x, y}` on an inner layer; a flip layer
  with `scaleX: -1` always; punch-ins 1.0/1.08 alternating at each cut inside a full-frame stretch; hidden for dubbed parts.
- Screen box 1600x1000 at (56, 40). Phone stage: when an emulator is detected (white side toolbar on a dark wallpaper),
  the screen box becomes the phone, 1000 px tall on the left; only stretches of 3 s+.
- Chapter slab: a yellow parallelogram sweeps across with number + title (2.3 s), never over the face (drops to the
  bottom third on full-frame camera; waits for the bubble to settle).
- Chips (label + one line) top-left; facts top-right; list cards whose lines pop in as they are said; stickers with the
  recording day/time at each part's start (an all-nighter is part of the story).
- Lapse badges: one per sped-up stretch (neighbours < 1.2 s apart share one; the fastest rate shows), min 1.4 s on screen.
- The game/app bed is carved under the voice (hyperframes-audio `carve.mjs`, strength 0.5).

## Music (music.py + music_mix.py)

Original, synthesised (no samples, no licences): soft lo-fi, a key the series has not used yet, 80-90 BPM, two 32-bar
arrangements tiled. Shape it to the edit: LUFS envelope from the timeline (lapses -21, speech -40, cold open -34,
intro/outro 0) with 0.8 s ramps, low-pass 6.5 kHz, -6 dB at 1-3 kHz. One stem from 0 to TOTAL.

## Rendering

4K60 needs ~1 GB of frame cache per minute: split into N pieces on hard cuts inside trimmed pauses (not in lapses or
chapter cards), each piece the same composition with media clipped and the timeline played from T0 to T1; render one
at a time and delete the cache between pieces; join with the concat demuxer (`-c:v copy`, AAC 320k). Check: duration,
3840x2160, 60 fps, integrated loudness around -14 LUFS, and stills at the joins.

## Subtitles

Delegate translation per part to parallel agents: transcript lines + the kept regions + format
`part start end | text`, 1.2-7 s, <= 80 characters, no overlaps, "?" for guesses, `[email]` for spoken personal data,
report wrong claims. Then check guesses against the screen. `subs_src.py` -> `subtitles-en.json`; `srt.py` maps cues
through the cut list into film time (with reading-time minimums) and writes the .srt.
