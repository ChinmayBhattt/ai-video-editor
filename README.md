# AI Video Editor

An end-to-end **AI Video Editing** workspace and agent skill that turns raw talking-head or creator videos into polished, ready-to-publish MP4s using free, local tools: **faster-whisper**, **FFmpeg**, **HyperFrames**, and **yt-dlp**.

Designed for AI coding agents (like Antigravity) to automatically cut silences and retakes, decode creator styles from reference videos, add synced animated captions and motion graphics, and export YouTube/Reels-ready videos.

## Features

- **Smart Silence & Mistake Removal**: Uses `faster-whisper` word-level timestamps to detect retakes, false starts, and long pauses, then cuts them cleanly with `ffmpeg`.
- **Creator Style Decoding**: Drop a reference video or URL in `References/` (powered by `yt-dlp`) to extract caption styles, color palettes, themes, and visual effects.
- **Synced Captions & Motion Graphics**: Builds HTML-to-video overlays, kinetic typography, and visual cards using **HyperFrames**.
- **Multi-Language Support**: Supports English, Hindi, and Hinglish (Devanagari or Romanized captions).
- **YouTube-Ready Audio**: Automatically normalizes output loudness to `-14 LUFS`.

## Workspace Structure

```text
.
├── .agents/skills/ai-video-editor/
│   └── SKILL.md          # Main AI agent skill instructions
├── Raw video/            # Place your raw input videos here
├── References/           # Reference videos & style-decoding prompt (Prompt.md)
├── Resources/            # Tool installation guide (Install.md) & reference skill
└── export/               # Final rendered MP4 outputs
```

## Prerequisites

See [Resources/Install.md](Resources/Install.md) for full setup commands:

- **macOS**:
  ```bash
  brew install ffmpeg yt-dlp
  pip install faster-whisper
  npm install -g hyperframes
  ```
- **Windows**:
  ```powershell
  winget install Gyan.FFmpeg
  winget install yt-dlp
  pip install faster-whisper
  npm install -g hyperframes
  ```

## Usage

1. Place your raw recording inside `Raw video/`.
2. *(Optional)* Add a reference video or URL in `References/` if you want to match a creator's style.
3. Open this folder in your AI agent and ask it to edit your video — the `ai-video-editor` skill in `.agents/skills/ai-video-editor/SKILL.md` guides the entire pipeline from transcription to final render in `export/`.
