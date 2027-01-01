<p align="center">
  <img src="build/icon.png" alt="ReiyoDubber Studio Logo" width="128" height="128" />
</p>

<h1 align="center">ReiyoDubber Studio v1.0.6 PRO</h1>

<p align="center">
  <strong>All-in-One AI Movie Dubbing, Subtitle Authoring, Greenscreen Compositing &amp; Cinema Production Suite for Windows</strong><br />
  Engineered for high-speed <strong>Khmer</strong> &amp; multilingual localization with adaptive All-PC-Specs FFmpeg rendering, neural voice synthesis, voice cloning, and multi-episode cinema production.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square" alt="Platform Windows x64" />
  <img src="https://img.shields.io/badge/Version-1.0.6%20PRO-6366F1?style=flat-square" alt="Version 1.0.6 PRO" />
  <img src="https://img.shields.io/badge/Engine-FFmpeg%20All--PC%20Hardware%20%2B%20CPU-10B981?style=flat-square" alt="FFmpeg Engine" />
  <img src="https://img.shields.io/badge/Stack-Electron%20%2B%20React%2019%20%2B%20Node.js-F59E0B?style=flat-square" alt="Tech Stack" />
</p>

---

## Key Features

### AI Transcription, Translation & Cast Management
- **Multi-Engine Speech Recognition & Translation:** Supports **Google Gemini** (multi-key auto-rotation), **ReiyoPool PRO** local bridge routing, **CodeCraft AI**, and offline **SenseVoice / QwenAudio** local neural models with full emotion & source-language detection.
- **Speaker Diarization & Cast Casting (`S1`–`S9`):** Detects character genders, pitch profiles, and speaking turns, assigning distinct male/female neural voice presets or cloned character voices per speaker.
- **Auto-Split & Smart Timing:** Clean Khmer line splitting preserving speaker metadata, >22 CPS reading-speed alerts using Khmer grapheme clusters, and ±50ms precision audio nudging.

### Khmer Neural Voice, VoxCPM2 Voice Clone Studio & Pronunciation
- **Khmer & Multilingual Neural TTS:** High-clarity voices (`Piseth`, `Sreymom`, dramatic/narrator profiles) with per-cue speed sliders, emotion presets, and **Auto-Fit Lip-Sync** (Weak / Medium / Strong) preserving soft Khmer final consonants.
- **VoxCPM2 Voice Clone Studio (Built-in Web App):** Launch the dedicated local Voice Clone Studio directly from Settings to design voices by instruction/prompt, preview audio, rename, and save directly into your Studio voice bank.
- **301-Rule Khmer Pronunciation Dictionary:** Built-in phonetic mapping for Khmer words, Pali/Sanskrit loanwords, and character names, with inline editing plus **JSON / CSV** import and export.

### Vocal Isolation, Audio Mixer & Broadcast Mastering
- **100% Movie Vocal Remover (MDX-Net ONNX):** Bundles `UVR-MDX-NET-Inst_HQ_3.onnx` to strip original character dialogue while keeping background music and movie SFX cleanly.
- **Studio Audio Mixer & DSP Bus:** Independent volume/mute controls for Original Audio (`V1`), AI Dubbing (`A1`), Background Music (`BGM`), and dedicated SFX clips.
- **Auto Sidechain BGM Ducking & -14 LUFS Mastering:** Smooth 120ms automatic music ducking synced to active dubbed speech (including speed-scaled exports), paired with `-14 LUFS` true-peak loudness normalization.

### Video Stage, Pro Text, Greenscreen & Image Animations
- **13 Slide-Out Stage Tools:** Aspect & Fit, Color & FX (35+ Studio LUT presets), Pro Text Layers, Logos & Video Overlays, Greenscreen Ultra Key, Privacy Blur / Read Screen auto-subtitle-cover detection, Crop, Trim, and multi-page `Apply to Pages` sync.
- **Pro Text, Selected-Word Styling & 60fps Scroll Ticker:** Separated Khmer & English visual font cards, live Freestyle Selected-Word Color/Font/Bold/Italic styling, background boxes, and native FFmpeg **Scroll Ticker** (`RTL`, `LTR`, `Up`, `Down`) with optional left badge.
- **Greenscreen Ultra Key & Eyedropper:** Real-time WebGL + 2D chroma keying for both stage video and static/video overlays with localized halo despill, edge choke, `Solid` / `Gradient` / `Image` / `Blur` / `Alpha` backgrounds, and pixel-exact unkeyed eyedropper sampling.
- **Image & Logo Scroll Animations:** Full `Scroll Up`, `Scroll Down`, `Scroll Left`, and `Scroll Right` continuous animations with speed control across both live preview and exported video.

### Adaptive All-PC-Specs Hardware Export & Cinema Production
- **Auto-Tuned for Every PC Spec:** Automatically profiles CPU cores, RAM, and GPU (**NVIDIA NVENC**, **Intel QuickSync**, **AMD AMF**, or strict multi-threaded **CPU** `libx264`) for smooth 24/30/60 FPS exports from 4-core laptops up to RTX workstations.
- **Frame-Exact Animated Subtitles & Karaoke:** `Fade In`, `Pop In`, `Slide Up`, `Glow Pulse`, `Karaoke Gold`, `Karaoke Pill`, and `Karaoke Pop` quantized onto the exact export frame grid matching the live Workspace 1:1.
- **Cinema Intro, Outro, Movie Hook & Sponsor Package:** Smooth `dip-to-black` / `cross-dissolve` transitions, multi-page **Separate** (Intro on first episode only, Outro on last episode only) and **Merge** (single combined movie with Intro at start and Outro at end).
- **Multi-Format Output:** `.mp4` (H.264 / H.265 HEVC), `.mov`, `.mkv`, `.webm`, `.avi`, `.gif`, standalone `.wav`/`.mp3`, `.png` HD thumbnail snapshot, and speed-synced `.srt` subtitles.

---

## Installation (Windows x64)

1. Download **`ReiyoDubber.Studio.Setup.1.0.6.exe`** from the [GitHub Releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest) page.
2. Run the NSIS installer *(if Windows SmartScreen prompts, click **More info → Run anyway**)*.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu shortcut.
4. *(Optional)* Double-click any saved **`.reiyo`** project file to open it directly in Studio.
5. *(Optional)* Run **[ReiyoPool PRO](https://github.com/reiyo-channa1712/reiyopool-pro-releases)** in the background for multi-account Gemini API pool routing.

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

# Run regression test suite (27 tests)
npx tsx --test tests/studio-regression.test.mjs

# Lint, type-check, and build production bundle
npm run lint && npm run build

# Build the Windows x64 NSIS Electron installer
npm run electron:build
```

---

## Privacy, Security & Clean Packaging

- **100% Local Processing:** Source videos, `.reiyo` project files, AI voice caches, pronunciation rules, and exported masters stay strictly on your machine under `%APPDATA%\ReiyoDubber Studio`.
- **Zero-Secret Release Builds:** Packaged installers exclude private keys, router accounts, saved local voices, license files, and runtime caches.

---

## Installer Verification (v1.0.6)

- **Installer File:** `ReiyoDubber Studio Setup 1.0.6.exe`
- **Size:** `396.08 MB` (`415,324,141 bytes`)
- **SHA-256:** `A98ADFE6816EA4F05C38ED720BA62FFFA2DC68486E808DFD454A8E0CBB6A89B5`

---

## License

Copyright © 2026 **ReiyoDubber Studio**. All rights reserved.
