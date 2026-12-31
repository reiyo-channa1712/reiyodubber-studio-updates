# ReiyoDubber Studio v1.0.6 PRO

**All-in-One AI Movie Dubbing, Subtitle Authoring, Greenscreen Compositing & Cinema Production Suite for Windows** — engineered for high-speed **Khmer** and multilingual video localization with hardware-accelerated FFmpeg rendering, neural voice synthesis, voice cloning, and multi-episode batch production.

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.6%20PRO-6366F1?style=flat-square)
![Engine](https://img.shields.io/badge/Render%20Engine-FFmpeg%20Hardware%20CFR-10B981?style=flat-square)
![Runtime](https://img.shields.io/badge/Stack-Electron%20%2B%20React%2019%20%2B%20Node.js-F59E0B?style=flat-square)

---

## Key Features

### AI Transcription, Translation & Cast Management
- **Multi-Engine Speech Recognition & Translation:** Supports **Google Gemini** (multi-key auto-rotation), **ReiyoPool PRO** local bridge routing, **CodeCraft AI**, and offline **SenseVoice / QwenAudio** local neural models.
- **Speaker Diarization & Cast Casting (`S1`–`S9`):** Automatically detects character genders, pitch profiles, and speaking turns, assigning distinct male/female neural voice presets or cloned character voices per speaker.
- **Auto-Split & Auto-Optimize Timing:** Splits long Khmer lines cleanly while preserving speaker metadata and cross-talk, flags >22 CPS reading speed using Khmer grapheme clusters, and supports ±50ms precision audio nudging.

### Khmer Neural Voice, VoxCPM2 Voice Cloning & Pronunciation
- **Khmer & Multilingual Neural TTS:** Built-in high-clarity voices (`Piseth`, `Sreymom`, dramatic/narrator profiles) with per-cue speed sliders, emotion presets, and **Auto-Fit Lip-Sync** (Weak / Medium / Strong) that preserves soft Khmer final consonants.
- **VoxCPM2 Local/Remote Voice Bank:** Clone character voices directly from reference audio clips and reuse them across cues and episodes.
- **301-Rule Khmer Pronunciation Dictionary:** Built-in phonetic mapping for tricky Khmer words, Pali/Sanskrit loanwords, and foreign character names, with inline editing plus **JSON / CSV** import and export.

### Vocal Isolation, Audio Mixer & Broadcast Mastering
- **100% Movie Vocal Remover (MDX-Net ONNX):** Bundles `UVR-MDX-NET-Inst_HQ_3.onnx` to strip original character dialogue while retaining background music and movie SFX cleanly.
- **Studio Audio Mixer & DSP Bus:** Independent volume/mute controls for Original Audio (`V1`), AI Dubbing (`A1`), Background Music (`BGM`), and dedicated Cinematic SFX clips (6 built-in offline synthesized presets).
- **Auto Sidechain BGM Ducking & -14 LUFS Mastering:** Smooth 120ms automatic music ducking gated cleanly to active dubbed audio, paired with YouTube/TikTok `-14 LUFS` true-peak loudness normalization.

### Video Stage, Pro Text, Greenscreen & Cinema Effects
- **13 Slide-Out Stage Tools ("Swap Page"):** Aspect & Fit, Color & FX (35+ Pro Studio Look presets), Text Layers, Logos & Video Overlays, Greenscreen Ultra Key, Privacy Blur / Read Screen auto-subtitle-cover detection, Crop, Trim, and multi-page `Apply to Pages` sync.
- **Pro Text & 60fps Scroll Ticker Mode:** Separated Khmer & English visual font card grid, rich per-span formatting, background box & padding, and native FFmpeg RAM-looped **Scroll Ticker** (`RTL`, `LTR`, `Up`, `Down`) with optional breaking-news left badge.
- **Greenscreen Ultra Key:** Supports main-stage chroma keying (`Solid`, `Gradient`, `Image`, `Blur`, `Matte View`, `Invert Mask`) as well as native FFmpeg high-FPS **Greenscreen Video Overlays** with edge choke and green/blue spill suppression.
- **10 Workspace Themes (Light & Dark):** Synchronized across every workspace panel, modal, and inspector, with clean instant startup (no blocking boot splash).

### Smooth 24/30/60 FPS Hardware Export & Multi-Page Cinema Production
- **Frame-Exact Animated Subtitles & Karaoke:** Supports `Fade In`, `Pop In`, `Slide Up`, `Glow Pulse`, `Karaoke Gold`, `Karaoke Pill`, and `Karaoke Pop` quantized onto the exact integer export frame grid (`24`/`30`/`60fps`) with cubic-bezier/spring parity matching the live Workspace 1:1.
- **Hardware GPU Acceleration:** Auto-detects **NVIDIA NVENC** (`h264_nvenc` / `hevc_nvenc`), **Intel QuickSync** (`h264_qsv` / `hevc_qsv`), and **AMD AMF** (`h264_amf`) with fast multi-threaded `libx264` fallback and Hybrid/GPU/CPU compute selector.
- **Cinema Intro, Outro, Movie Hook & Sponsor Package:** Dedicated sequential Intro/Outro transitions (zero overlap over main movie dialogue), plus multi-page **Separate** (`EP01.mp4`–`EP99.mp4`, Intro on first video only, Outro on last video only) and **Merge** (single combined movie with Intro at start and Outro at end).
- **Multi-Format Output:** `.mp4` (H.264 / H.265 HEVC), `.mov`, `.mkv`, `.webm`, `.avi`, `.gif`, standalone `.wav`/`.mp3` audio, `.png` HD thumbnail snapshot, and `.srt` subtitles (including merged `.srt`).

---

## What's New & Fixed in v1.0.6

### Export Engine — Smooth 60 FPS Animated Subtitles & Greenscreen
- **Fixed Greenscreen Video Overlay Rejection (`HTTP 400`):** Added `'videologo'` to `/api/export/compose-part` so greenscreen video overlays stay on the native hardware FFmpeg pipeline instead of falling back to CPU browser recording.
- **Frame-Exact 24/30/60 FPS Subtitle Animations:** Removed the 30fps export cap, switched overlay slicing and `overlays.ffconcat` to exact integer frame counts (`(frames / fps).toFixed(6)`), locked `[vbase]`, `[bg_src]`, `[vl_*]`, and `[ov_cfr]` to an identical `1/fps` timebase, and deduplicated shared PNG uploads.
- **1:1 Workspace Easing & Karaoke Timing Fix:** Replaced linear animation curves with exact CSS `cubic-bezier` / spring overshoot curves matching the live stage, and switched Karaoke word bounce from normalized word fraction to real elapsed seconds (`220ms`/`260ms`) so slow words never stretch or freeze mid-pop.
- **Greenscreen Filtergraph Optimization:** Moved `fps` + `settb` + `trim` ahead of `scale`, `colorkey`, and `despill` on video overlays and Cinema Sponsor clips, added `chromaEdgeChoke` / `chromaInvertMask` / `chromaMatteView` parity, and resolved the FFmpeg `lutrgb` Invert Mask issue.
- **Multi-Page Intro & Outro Precision:** Separate batch export attaches Intro exclusively to the first episode and Outro exclusively to the last episode; Merge export places Intro once at the beginning and Outro once at the end.

### Video Stage, UI/UX & Pro Parity
- **Cloned Full Video Stage Slide-Out Tools & Pro Text Inspector:** Integrated all 13 quick & studio stage tools, single-video `Apply to Pages` guard, separated Khmer/English font grid, `Shadow` / `Max Width` / `BG Padding` controls, and 1:1 edge-to-edge **Scroll Ticker Mode**.
- **Complete Modern SVG & Theme Overhaul:** Circular elevated topbar action buttons, custom duotone SVG icons with optical shadows across all panels, crisp zero-curve video frame, stacked 3-tier Cinema Fullscreen deck (controls seated cleanly under the video), subtle-curve smooth toggles, and full 10-theme Light/Dark support across all modals.
- **Subtitle Studio & Timeline Polish:** Side-by-side Speed slider + borderless `1×` selector above a unified underline, equal-width `Default Male` / `Default Female` voice pills with widened dropdown popover, Ducking button gated cleanly until Generate Dub has audio, stable `480px` sidebar resize bounds, and instant app launch with the startup splash screen removed.

### VoxCPM2 Khmer Pronunciation & Crash-Safe Database
- **301 Unique Khmer Pronunciation Rules:** Deduplicated dictionary with inline rule editing, canonical Khmer Unicode ordering, SRT/ASS tag stripping, and gentle final-consonant preservation.
- **Atomic Database Persistence & Crash Recovery:** Dual-slot crash recovery snapshots (`.reiyo` project bundle support with file association) and serialized atomic `.tmp` → `.bak` writes inside `%APPDATA%\ReiyoDubber Studio`.

---

## Installation (Windows x64)

1. Download **`ReiyoDubber.Studio.Setup.1.0.6.exe`** from the [GitHub Releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest) page.
2. Run the NSIS installer *(if Windows SmartScreen prompts, click **More info → Run anyway**)*.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu shortcut.
4. *(Optional)* Double-click any saved **`.reiyo`** project file to open it directly in ReiyoDubber Studio.
5. *(Optional)* Run **[ReiyoPool PRO](https://github.com/reiyo-channa1712/reiyopool-pro-releases)** in the background for multi-account Gemini Web & Google AI Studio API pool routing — Studio discovers it automatically.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | 4-Core Intel / AMD x64 | 6+ Core Intel / AMD x64 |
| **RAM** | 8 GB | 16 GB+ (recommended for 1080p/4K & VoxCPM2) |
| **GPU** | Intel HD / UHD Graphics (QuickSync) | NVIDIA GTX/RTX (NVENC), Intel QuickSync, or AMD AMF |
| **Storage** | 2 GB free (+ export scratch space) | SSD with 10 GB+ free |

---

## Development & Building from Source

```bash
# Install dependencies
npm install

# Run live frontend (http://localhost:5174) + local backend (http://127.0.0.1:3001)
npm run dev:full

# Run regression test suite (17 tests)
npx tsx --test tests/studio-regression.test.mjs

# Lint, type-check, and build production bundle
npm run lint && npm run build

# Build the Windows x64 NSIS Electron installer
npm run electron:build
```

---

## Privacy, Security & Clean Packaging

- **100% Local Processing:** Source videos, `.reiyo` project files, AI voice caches, pronunciation rules, and exported masters remain strictly on your local computer under `%APPDATA%\ReiyoDubber Studio` and your chosen export folder.
- **Zero-Secret Release Builds:** `electron-builder` explicitly excludes private keys, personal router accounts, saved local voices, license logs, and local runtime caches from every packaged installer.

---

## Installer Verification (v1.0.6)

- **Installer File:** `ReiyoDubber Studio Setup 1.0.6.exe` (`ReiyoDubber.Studio.Setup.1.0.6.exe`)
- **Size:** `396.07 MB` (`415,305,180 bytes`)
- **SHA-256:** `2E55D58BA9524B808EE1BDA30449CFB9668571EF94C281090E481CE9ACAD8136`

---

## License

Copyright © 2026 **ReiyoDubber Studio**. All rights reserved.
