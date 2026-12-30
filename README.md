<p align="center">
  <img src="https://github.com/user-attachments/assets/a0347306-5240-44ae-b4ec-0414cb67f438" alt="ReiyoDubber Studio Logo" width="140" />
</p>

# ReiyoDubber Studio v1.0.5

**All-in-One Desktop AI Video Localization, Offline & Online Transcription, Khmer & Multilingual AI Voice Dubbing, Read Screen OCR, Multi-Track Timeline Editor, and Hybrid CPU+GPU Cinema Export Studio for Windows.**

Translate · Transcribe · Read Screen · Dub · Mix · Render

---

## Table of Contents

1. [Overview](#overview)
2. [What's New in v1.0.5](#whats-new-in-v105)
3. [Key Features](#key-features)
   - [Strict Online, ReiyoPool PRO Bridge & 100% Offline Local AI](#1-strict-online-reiyopool-pro-bridge--100-offline-local-ai)
   - [Read Screen Studio (Offline PP-OCRv4 & Cloud OCR)](#2-read-screen-studio-offline-pp-ocrv4--cloud-ocr)
   - [Khmer AI Voice Dubbing, Zero-Cutoff Tail Engine & VoxCPM2](#3-khmer-ai-voice-dubbing-zero-cutoff-tail-engine--voxcpm2)
   - [Subtitle Studio, Movie Cast & Khmer Pronunciation Dictionary](#4-subtitle-studio-movie-cast--khmer-pronunciation-dictionary)
   - [Pro Multi-Track Timeline, Audio Waveforms, SFX & VU Meters](#5-pro-multi-track-timeline-audio-waveforms-sfx--vu-meters)
   - [Video Stage Drawer, Greenscreen Ultra Key, Fullscreen & Batch Export](#6-video-stage-drawer-greenscreen-ultra-key-fullscreen--batch-export)
   - [Movie-Ticket Multi-Page Bar, Crash Recovery & 5 Studio Themes](#7-movie-ticket-multi-page-bar-crash-recovery--5-studio-themes)
4. [Quick Start Workflow](#quick-start-workflow)
5. [Installation & Automatic Updates](#installation--automatic-updates)
6. [System Requirements](#system-requirements)
7. [Keyboard Shortcuts](#keyboard-shortcuts)
8. [Activation & Support](#activation--support)
9. [Khmer Documentation (ឯកសារណែនាំជាភាសាខ្មែរ)](#khmer-documentation-ឯកសារណែនាំជាភាសាខ្មែរ)

---

## Overview

**ReiyoDubber Studio v1.0.5** is a native Windows desktop studio built for movie recap creators, Asian drama localizers, anime editors, and Khmer dubbing teams. It combines **Online Cloud AI** (Google Gemini up to **Gemini 4 Helium**, **ReiyoPool PRO** companion routing, & CodeCraft API) and **100% Offline Local AI** (`faster-whisper` INT8, `SenseVoice`, `NLLB-200`, `Ollama`, and `RapidOCR PP-OCRv4`) with authentic Khmer neural voices (**Piseth** & **Sreymom**), **VoxCPM2** voice cloning, broadcast `-14 LUFS` audio mixing, offline **MDX-Net** vocal isolation, a smooth multi-track waveform timeline, and fast Hybrid CPU+GPU batch export in one unified workspace.

---

## What's New in v1.0.5

- **Modern Studio UI & Fullscreen Theater Mode**:
  - Redesigned **Single Layout Card Video Control** deck with broadcast scrubber, timecodes, transport cluster, volume capsule, `DUB / ORIG` toggle, and centered edge-to-edge **Fullscreen Mode** with floating auto-hide HUD and Exit pill.
  - Upgraded **Greenscreen Chroma Key** inspector (`4×4` Overlay Animation grid, `2×2` Chroma Presets, `Blur BG` support for live video, Eyedropper, and Sponsor Timing bar) plus continuous **Playback Speed** (`0.25x–2.5x`) and **Zoom** sliders in the Video Stage drawer.
  - Refined **Topbar** duotone squircle buttons with synchronized logo/title shine, unified `32px` **Subtitle Studio** header buttons, compact `22px` **Timeline Track badges**, modern **Workspace Tools** duotone SVG icons, redesigned **Reset Workspace** dialog, and centered **Generate AI Dubbing Queue** modal.
- **Zero-Lag PC Performance Engine**:
  - Halved playback reconciliation overhead (~30fps playhead sync), converted L/R VU meters, equalizer bars, and queue animations to GPU-composited `transform`/`opacity`, trimmed heavy scrolling `backdrop-filter` blurs, and fixed modal z-index layering across Dark and Light themes.
- **Instant ReiyoPool PRO Bridge & Full Gemini 4 Model Support**:
  - Parallel `650ms` loopback discovery (eliminates offline bridge delays), full Gemini 3.x/4.x slug alignment (`Gemini 4 Helium`, `Carbon`, `Neon`, `Hydrogen`, `Argon`, `Titanium`), and live token/credit/latency telemetry sync with **ReiyoPool PRO**.
- **Zero End-of-Voice Cut-Offs & Precision Timing**:
  - Upgraded PCM silence trimming (`-44 dBFS` gate + `95ms` release tail + `45ms` guard), WSOLA `atempo` tail padding, VoxCPM2 `105ms` release tail, and reverb-aware mixing so soft Khmer final syllables are never clipped.
  - Added **Per-Cue ±50ms Lip-Sync Nudge** (`Shift`: `±10ms`) on `A1` clips and **1ms-precision Khmer Auto-Split** (`22 CPS` grapheme-cluster guard + Auto-Optimize Timing).
- **Batch Export Presets, `-14 LUFS` Mastering & Pronunciation Backup**:
  - Saved **Batch Export Preset Profiles** (`TikTok / Reels 9:16`, `YouTube 16:9 1080p`, `Facebook Drama 4:5`, `4K UHD`, `Core i5 Turbo 720p`, + custom saved profiles), automatic **`-14 LUFS`** loudness mastering, and **Khmer Pronunciation Dictionary `.JSON` / `.CSV` Import & Export**.

---

## Key Features

### 1. Strict Online, ReiyoPool PRO Bridge & 100% Offline Local AI
- **Online Cloud AI**: Direct multi-key **Google Gemini AI** (`Gemini 4 Helium`, `Gemini 4 Carbon`, `Gemini 4 Hydrogen`, `Gemini 4 Argon`, `Gemini 4 Neon`, `Gemini 3.8/3.5/2.5 Flash`), seamless **ReiyoPool PRO** companion pool routing, and **CodeCraft API**.
- **100% Offline Local AI (Zero Internet Required After Install)**:
  - **Option 1 — Fast CPU Pack**: `faster-whisper` INT8 + `NLLB-200 600M` INT8 Khmer Translator (recommended for Intel Core i5/i7 & 8–16 GB RAM).
  - **Option 2 — Cinema LLM Pack**: `faster-whisper` + local **Ollama** (`Gemma 3` / `Qwen 2.5`) for natural cinema dialogue.
  - **SenseVoice Local ASR**: Ultra-fast local speech recognition with emotion & event detection.
- **Live PC Hardware Scan & Performance Monitor**: Inspects CPU, RAM, GPU, and disk space in **Settings → Performance** and recommends the optimal engine for your machine.

### 2. Read Screen Studio (Offline PP-OCRv4 & Cloud OCR)
- Reads burned-in Chinese/English/multilingual movie subtitles directly inside a resizable **Subtitle Focus Lens** ROI box.
- Works **100% offline** via **RapidOCR PP-OCRv4** + local `faster-whisper` + `NLLB-200`, or online via Gemini / ReiyoPool PRO.
- Detects male/female actors, auto-creates optional **Erase Sub** blur boxes, and transfers video + translated Khmer subtitles directly to `T1` in one click (**Apply to T1**).

### 3. Khmer AI Voice Dubbing, Zero-Cutoff Tail Engine & VoxCPM2
- **Piseth & Sreymom Pure Original Tone**: Authentic Khmer male (`Piseth`) and female (`Sreymom`) neural voices with zero unwanted EQ coloration and single-pass pitch-preserving `atempo`.
- **Single-Cap Natural AutoFit**: `Weak (≤ 1.12×)`, `Medium (≤ 1.24×)`, and `Strong (≤ 1.38×)` with silent-gap borrowing — preserves natural speech without clipping the last Khmer syllable.
- **VoxCPM2 Voice Cloning**: Upload reference voice folders into clean 3×3 voice cards to clone custom character voices.
- **Multi-Episode Generate AI Dubbing Queue**: Batch-synthesizes Khmer voices across selected pages (`EP01`–`EP20`) sequentially with live status badges.
- **MDX-Net AI Vocal Isolation**: Offline `UVR-MDX-NET-Inst_HQ_3` vocal remover + FFmpeg DSP to cleanly separate background music & SFX from original dialogue.

### 4. Subtitle Studio, Movie Cast & Khmer Pronunciation Dictionary
- **Movie Cast & Vocal Scanner (`S1`–`S4+`)**: Automatic speaker detection, distinct voice presets per character, clickable Cast dropdown, and uniform `32px` studio header controls.
- **Khmer Auto Split & Reading-Speed Guard**: Splits overly long Khmer sentences at natural clause/word boundaries without breaking combining marks (`coeng`), flags lines above `22 CPS` (grapheme-aware), and runs **Auto-Optimize Timing** automatically.
- **25,000+ Khmer Pronunciation Engine + JSON/CSV Backup**: Built-in phonetic rules for difficult Khmer words, Pali-Sanskrit, numbers, currency, time, and locations, plus custom rule editor with `.JSON` and Excel-ready UTF-8 `.CSV` import/export.

### 5. Pro Multi-Track Timeline, Audio Waveforms, SFX & VU Meters
- **Clean Default Tracks + Expandable Overlays**: Starts focused on `V1` (Video), `T1` (Subtitles), and `A1` (AI Dub) with sleek compact `22px` track badges and expandable `SFX` (`S1`), `BGM`, `TXT`, `LGO`, `FX`, and `BLR` tracks.
- **Retina Waveforms & ±50ms Sync Nudge**: Dual-layer `A1` clip waveforms over a subtle monochrome `V1` ghost shadow, plus `−50ms` / `+50ms` (`Shift`: `±10ms`) lip-sync micro-nudge and per-clip Reverb presets.
- **Offline Cinematic SFX Library & GPU L/R Peak-Hold VU Meters**: Built-in `Whoosh`, `Dramatic Hit`, `Suspense Rise`, `Heartbeat`, `Slap`, and `Ding` clips monitored by zero-reflow stereo peak-hold meters with `0 dBFS` red `CLIP` detection.

### 6. Video Stage Drawer, Greenscreen Ultra Key, Fullscreen & Batch Export
- **560px Blur-Backdrop Video Stage Drawer**: Aspect Ratio, Safe Zone Guide (with Subtitle Safe-Zone Auto-Avoid), continuous Zoom & Speed sliders, Flip, Rotate, Interactive Crop, Manual Watermark, Snapshot, Logo, Text, Effects, real-time GPU **Greenscreen Ultra Key** (with Video `Blur BG` & 16 animations), Blur Box, and edge-to-edge **Fullscreen Theater Mode**.
- **Saved Batch Export Preset Profiles & `-14 LUFS` Mastering**: One-click **TikTok / Reels 9:16**, **YouTube 16:9 1080p**, **Facebook Drama 4:5**, **4K UHD**, **Native Match**, **Core i5 Turbo 720p**, plus **+ Save Profile** for recurring series.
- **Hybrid CPU+GPU Export**: Local portable FFmpeg with NVIDIA NVENC / Intel QSV / AMD AMF + safe CPU fallback, smooth Cinema Intro/Outro fading, and **Export All Pages (`EP01.mp4`–`EP20.mp4`)** with cancel/retry and overwrite protection.

### 7. Movie-Ticket Multi-Page Bar, Crash Recovery & 5 Studio Themes
- **Movie-Ticket Bottom Pages Bar**: Reorderable multi-episode tabs with inline `+` add page, horizontal scroll, and **Apply Pages**.
- **30-Second Atomic Crash Recovery**: Dual-slot auto-backup with **Restore**, **Preview**, **Discard**, and missing-media relinking after any unexpected shutdown.
- **5 Full-Workspace Themes (Light & Dark) + Bilingual UI**: Full English and Khmer (`EN` / `KH`) interface with verified Dark/Light contrast parity across every panel, modal, and button.

---

## Quick Start Workflow

1. **Load Media**: Click **Load Media** (or **Upload Folder** for multi-episode batches — choose **Separate Pages** or **Merge**).
2. **Transcribe & Translate**: Pick **Online** (Gemini / ReiyoPool PRO / CodeCraft) or **Offline Local** (`faster-whisper` + `NLLB-200` / `Ollama`) in **Settings → Transcribe**, then click **Transcribe** or open **Read Screen Studio** for burned-in subtitles.
3. **Isolate Original Vocals**: Click **Isolate Voice** (right-click to pick **MDX-Net AI** or fast DSP) to keep clean movie BGM & SFX.
4. **Generate Khmer Dub**: Choose **AutoFit** (`Weak` / `Medium` / `Strong`), verify actor voices (`S1`, `S2`, ...), and click **Generate** (current page or multi-episode queue). Use **±50ms** on any `A1` clip to micro-sync dramatic lines.
5. **Style & Add SFX**: Adjust subtitle style, blur boxes, logos, greenscreen, intro/outro, and drop cinematic SFX onto the `SFX` track.
6. **Export**: Open **Export**, pick a saved **Batch Export Preset Profile** (`TikTok 9:16`, `YouTube 16:9`, `Facebook 4:5`, or your custom profile), and render single or **All Pages (`EP01.mp4`–`EP20.mp4`)** 100% locally.

---

## Installation & Automatic Updates

### New Installation
1. Download **`ReiyoDubber Studio Setup 1.0.5.exe`** from the **GitHub Releases** page.
2. Close any running ReiyoDubber Studio window, run the installer, and follow the setup wizard.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Updating an Existing Installation
1. Open **ReiyoDubber Studio** and go to **Settings → About → Check for Updates**.
2. Click **Download & Install Update** to upgrade smoothly while preserving your license, custom export presets, and pronunciation dictionary.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | 4-Core x64 Processor (Intel Core i5 / Ryzen 5) | 8-Core+ Intel / AMD Processor |
| **RAM** | 8 GB | 16 GB or higher |
| **GPU** | Integrated Graphics | NVIDIA NVENC / Intel QSV / AMD AMF GPU |
| **Storage** | 2 GB free space | 10 GB+ SSD free space (for offline AI packs & exports) |
| **Network** | Optional (required only for online Gemini/Edge TTS & initial offline pack download) | Broadband for Cloud AI |

---

## Keyboard Shortcuts

Press **`?`** anytime inside ReiyoDubber Studio (**Settings → Shortcuts**):

- **`Space`**: Play / Pause preview
- **`B`**: A/B Compare Original vs. AI Dub audio
- **`S`**: Split clip at playhead
- **`[` / `]`**: Nudge selected cue timing
- **`1`–`4`**: Switch speaker/actor quick presets
- **`Ctrl + S`**: Save `.reiyo` project file
- **`Ctrl + Z` / `Ctrl + Shift + Z`**: Undo / Redo
- **`Escape`**: Close active modal or drawer

---

## Activation & Support

- **Studio Activation (`RYO1`)**: Open **Settings → Account** to activate or manage your Studio Pass.
- **ReiyoPool PRO Companion**: Open **Settings → ReiyoPool PRO** to connect your Gemini Web & API Key router.
- **Lead Developer / Admin (Telegram)**: [`@reiyoxx9698`](https://t.me/reiyoxx9698)
- **Customer Service / Support (Telegram)**: [`@tokitoohororo`](https://t.me/tokitoohororo)

---

## Khmer Documentation (ឯកសារណែនាំជាភាសាខ្មែរ)

### ទិដ្ឋភាពទូទៅ
**ReiyoDubber Studio v1.0.5** គឺជាកម្មវិធីស្ទូឌីយោដ៏ទំនើបសម្រាប់កុំព្យូទ័រ Windows ដើម្បី **ដកស្រង់អក្សរ អានអក្សរលើអេក្រង់ (Read Screen OCR) បកប្រែ បញ្ចូលសំឡេង AI ភាសាខ្មែរ កាត់ត Timeline លាយសំឡេង SFX និងបញ្ចេញវីដេអូ 1:1 ទាំង Online និង Offline**។

### អ្វីថ្មីក្នុងជំនាន់ v1.0.5
- **រូបរាងថ្មីទំនើប និង Fullscreen ពេញអេក្រង់គ្មានទាក់**: កែលម្អ Single Card Video Control, Greenscreen Chroma Key (4×4 Animation + Video Blur BG), ប៊ូតុង Topbar / Subtitle Studio / Workspace Tools និងផ្ទាំង Generate AI Dubbing Queue។
- **រត់រលូនខ្លាំងលើគ្រប់កុំព្យូទ័រ**: កាត់បន្ថយបន្ទុក CPU/GPU ពេលចាក់វីដេអូ អូស Timeline និងប្រើ VU Meter / Equalizer។
- **ភ្ជាប់ ReiyoPool PRO លឿនទាន់ចិត្ត + Gemini 4 Helium**: ស្វែងរក ReiyoPool PRO ក្នុង `650ms` និងគាំទ្រគ្រប់ម៉ូដែល Gemini 3.x / 4.x។
- **លែងដាច់កន្ទុយសំឡេង AI ខ្មែរ + ប៊ូតុង ±50ms**: ការពារកន្ទុយសំឡេងធម្មជាតិ 100% និងអាចរំកិលសំឡេងឱ្យត្រូវមាត់តួអង្គយ៉ាងច្បាស់ក្នុងមួយចុច។
- **Batch Export Preset Profiles + `-14 LUFS` + Backup វចនានុក្រម (`.JSON` / `.CSV`)**: មានគំរូ TikTok 9:16, YouTube 16:9, Facebook 4:5 និងអាចរក្សាទុកពាក្យបញ្ចេញសំឡេងខ្មែរបានយ៉ាងងាយស្រួល។
- **ទំនាក់ទំនង Admin / Dev**: Telegram [`@reiyoxx9698`](https://t.me/reiyoxx9698) · **Support**: [`@tokitoohororo`](https://t.me/tokitoohororo)
