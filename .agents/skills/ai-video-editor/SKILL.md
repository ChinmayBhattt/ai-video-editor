---
name: ai-video-editor
description: >-
  End-to-end AI video editing workflow for this workspace using yt-dlp,
  faster-whisper, FFmpeg, and HyperFrames. Use when the user wants to edit a
  raw video from `Raw video/`, decode a creator's style from a reference video or
  URL in `References/`, remove silences and mistakes, add synced captions and
  motion graphics, or export a finished MP4 to `export/`.
---

# AI Video Editor

Turn raw talking-head or creator recordings in `Raw video/` into polished,
YouTube/Reels-ready MP4s in `export/` using local, free tools: `yt-dlp`,
`faster-whisper`, `ffmpeg`, and `hyperframes`.

## Workspace Structure

- `Raw video/` — Drop raw input recordings here.
- `References/` — Reference videos, style inspiration, and `Prompt.md` (for decoding a creator's captions, colors, themes, and effects).
- `Resources/` — Tool setup (`Install.md`) and reference workflow (`Skill.md`).
- `export/` — Final rendered MP4 outputs (`<name>_final.mp4`).
- `work/<name>/` — Intermediate files per project (audio, `transcript.json`, `edits.json`, `cut.mp4`, HyperFrames project). Keep `Raw video/` and `export/` clean.

---

## 0. Environment Check

Verify the required tools before starting (see `Resources/Install.md`):

```bash
which ffmpeg yt-dlp hyperframes python3
python3 -c "import faster_whisper; print('faster-whisper ready')"
```

If `faster-whisper` or any CLI is missing, guide the user or install per `Resources/Install.md` (macOS: `brew install ffmpeg yt-dlp`, `pip install faster-whisper`, `npm install -g hyperframes`). Ask before installing system-wide packages.

---

## 1. Clarify Preferences First

Check `Raw video/` and `References/` first, then ask any unanswered preferences in one short message (offer defaults so the user can reply "defaults"):

1. **Input & Output**: Which file in `Raw video/`? Aspect ratio: `16:9` (YouTube) or `9:16` (Reels/Shorts) [`16:9`].
2. **Cut silences?** `yes` / `no` [`yes`]. Pace: `natural` (keep `0.3s` pauses) or `tight` (`0.15s`) [`natural`].
3. **Cut mistakes?** Retakes, false starts, "wait let me redo that": `yes` / `no` [`yes`]. Approve cut list before cutting? [`yes`].
4. **Style / Reference**: Decode a reference video/URL (via `References/Prompt.md`), or pick a style:
   - *Warm Editorial* (calm talking-head, serif captions, subtle cards)
   - *Creator Motion Graphics* (punchy kinetic type, high energy)
   - *Clean Tech* (light, crisp UI cards and callouts)
   - *Data Story* (dark charts, counters, numbers)
   - *Captions Only / No Graphics* (just clean cuts + optional captions)
5. **Language & Captions**: `English`, `Hindi`, or `Hinglish` [`auto-detect`]. Captions `yes` / `no` [`yes`]; for Hindi, Devanagari or Romanized (Hinglish)?
6. **Graphics density**: `light` (key moments, ~1 per 30–60s) or `medium` (~1 per 15–30s) [`light`].
7. **Check-ins**: Review mistake cuts, beat plan, and preview frames before final render? [`yes`].

---

## 2. Decode Reference Style (When a Reference Video or URL Is Given)

If the user provides a creator link or a file in `References/`:

1. **Download** (if URL):
   ```bash
   yt-dlp -f "bv*+ba/b" --merge-output-format mp4 -o "References/%(title)s.%(ext)s" "<URL>"
   ```
2. **Analyze** using `References/Prompt.md` as the lens:
   - Extract key frames with `ffmpeg` (or use the `reverse-any-video` skill if replicating motion).
   - Document in `work/<name>/style-spec.md`:
     - **Captions**: font style, weight, casing, active-word highlight color, box/shadow, position, animation (pop, slide, word-by-word).
     - **Color Palette & Theme**: background, primary text, accent colors, contrast.
     - **Effects & Pacing**: zoom/punch-ins, transitions, B-roll/card timing, sound effects.

---

## 3. Transcribe with Word-Level Timestamps (`faster-whisper`)

Extract 16 kHz mono WAV audio and transcribe with `faster-whisper` (`word_timestamps=True`):
- Use `small.en` for fast English CPU runs (`large-v3-turbo` for Hindi, Hinglish, or GPU).
- Output `work/<name>/transcript.json` (word list with `word`, `start`, `end`) and `work/<name>/transcript.txt` formatted as `[start-end] wA-wB: text` with `(pause Ns)` markers between gaps `>= 0.4s`.

---

## 4. Detect Mistakes & Silences, Then Cut (`ffmpeg`)

### 4.1 Mistake Detection (skip if user chose `no`)
Read `work/<name>/transcript.txt` and flag ranges in `work/<name>/edits.json`:
- **Retakes**: Same sentence or opening said multiple times — keep the **last** complete take; remove earlier attempts.
- **False starts**: Abandoned mid-thought phrases.
- **Explicit redo cues**: "let me say that again", "cut that", "one more time", "wait", "sorry".
- **Start/end filler**: Mic checks, trailing "um, yeah".
- Keep single natural fillers and Hindi/Hinglish discourse markers ("matlab", "toh", "na"). Never reorder sentences.

If check-ins are enabled, show the proposed cuts (timestamp, reason, removed words) and wait for approval.

### 4.2 Cut & Concatenate
- Compute keep-segments by excluding `edits.json` removals and trimming silences longer than the target pause (`0.3s` natural / `0.15s` tight).
- Use `ffmpeg` to trim and concatenate segments cleanly (frame-accurate re-encode to `1080p` H.264/AAC with short audio crossfades at joins to avoid clicks) into `work/<name>/cut.mp4`.
- Remap word timestamps into `work/<name>/transcript_edited.json` so captions and graphics align with `cut.mp4`.

---

## 5. Plan Visual Beats & Captions

Read `work/<name>/transcript_edited.json` and plan beats:
- Pick moments where visuals clarify the message: lists, numbers/stats, comparisons, named tools, key takeaways, before/after.
- Leave personal or emotional lines on plain footage.
- Match the decoded `style-spec.md` (if any) or the chosen style.
- If check-ins are enabled, present a short beat table (time, spoken line, visual on screen) and wait for approval.

---

## 6. Build & Verify Graphics (`hyperframes`)

When adding captions or motion graphics, read and follow the `hyperframes` and `hyperframes-cli` skills (and `hyperframes-registry` for pre-built components, `media-use` for audio/SFX/assets, `Tavily` / web search if external facts or logos are needed):

1. Scaffold or open the HyperFrames project in `work/<name>/hf/`.
2. Layer `work/<name>/cut.mp4` as the base video track.
3. Add synced captions from `transcript_edited.json` and HTML/CSS/JS motion-graphic beats matching the target style and aspect ratio (`16:9` or `9:16`).
4. Check frames and inspect stills visually (`hyperframes` check / frame capture) to verify:
   - No clipped, overlapping, or unreadable small text.
   - Graphics do not cover the speaker's face.
   - Colors, fonts, and pacing match the chosen style or reference.
   - Captions match spoken words (fix any misheard words in `transcript_edited.json`).

---

## 7. Render, Normalize & Export

1. Render the HyperFrames composition (or use `cut.mp4` directly if `no graphics` + `no captions`).
2. Normalize audio loudness to `-14 LUFS` (YouTube standard) using `ffmpeg`:
   ```bash
   ffmpeg -y -i "work/<name>/rendered.mp4" -af "loudnorm=I=-14:TP=-1.5:LRA=11" -c:v copy -c:a aac -b:a 192k "export/<name>_final.mp4"
   ```
3. Report to the user:
   - Final file path in `export/`
   - Original vs. edited duration (how much silence/mistakes were cut)
   - Summary of captions, style, and motion graphics added.
