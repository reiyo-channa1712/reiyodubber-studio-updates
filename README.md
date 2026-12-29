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
   - [Strict Online & 100% Offline Local AI Engines](#1-strict-online--100-offline-local-ai-engines)
   - [Read Screen Studio (Offline PP-OCRv4 & Cloud OCR)](#2-read-screen-studio-offline-pp-ocrv4--cloud-ocr)
   - [Khmer AI Voice Dubbing, Zero-Cutoff Tail Engine & VoxCPM2](#3-khmer-ai-voice-dubbing-zero-cutoff-tail-engine--voxcpm2)
   - [Subtitle Studio, Casting & Khmer Pronunciation Dictionary](#4-subtitle-studio-casting--khmer-pronunciation-dictionary)
   - [Pro Multi-Track Timeline, Audio Waveforms, SFX & VU Meters](#5-pro-multi-track-timeline-audio-waveforms-sfx--vu-meters)
   - [Video Stage Drawer, Greenscreen, Cinema Intro/Outro & Batch Export Presets](#6-video-stage-drawer-greenscreen-cinema-introoutro--batch-export-presets)
   - [Movie-Ticket Multi-Page Bar, Crash Recovery & 5 Themes](#7-movie-ticket-multi-page-bar-crash-recovery--5-themes)
4. [Quick Start Workflow](#quick-start-workflow)
5. [Installation & Automatic Updates](#installation--automatic-updates)
6. [System Requirements](#system-requirements)
7. [Keyboard Shortcuts](#keyboard-shortcuts)
8. [Activation & Support](#activation--support)
9. [Khmer Documentation (ឯកសារណែនាំជាភាសាខ្មែរ)](#khmer-documentation-ឯកសារណែនាំជាភាសាខ្មែរ)

---

## Overview

**ReiyoDubber Studio v1.0.5** is a native Windows desktop studio built for movie recap creators, Asian drama localizers, anime editors, and Khmer dubbing teams. It combines **Online Cloud AI** (Google Gemini up to **Gemini 4 Helium** & CodeCraft API) and **100% Offline Local AI** (`faster-whisper` INT8, `SenseVoice`, `NLLB-200`, `Ollama`, and `RapidOCR PP-OCRv4`) with authentic Khmer neural voices (**Piseth** & **Sreymom**), **VoxCPM2** voice cloning, broadcast audio mixing, offline **MDX-Net** vocal isolation, a multi-track waveform timeline, and fast Hybrid CPU+GPU batch export in one unified workspace.

---

## What's New in v1.0.5

- **Zero End-of-Voice Cut-Offs**: Redesigned PCM speech-edge trimming (`-44 dBFS` gate + `95ms` release tail + `45ms` digital silence guard), `70ms` WSOLA `atempo` tail padding, VoxCPM2 `105ms` release tail, and reverb-aware live preview & export mixing so soft Khmer final consonants are never clipped.
- **Per-Cue ±50ms Lip-Sync Fine-Tuner**: Instant `−50ms` / `+50ms` nudge buttons (hold `Shift` for `±10ms`) directly on selected `A1` dub clips for frame-accurate mouth alignment without shifting clip duration.
- **Batch Export Preset Profiles**: Built-in **TikTok / Reels 9:16 (`1080×1920`)**, **YouTube 16:9 (`1920×1080`)**, **Facebook Drama 4:5 (`1080×1350`)**, **4K UHD Master**, **Native Match**, and **Core i5 Turbo 720p** — plus **+ Save Profile** to persist your own custom series profiles automatically.
- **Khmer Pronunciation Dictionary Import & Export (`.JSON` / `.CSV`)**: Back up and share character names and custom Khmer phonetic readings across episodes or PCs (with Excel UTF-8 BOM `.csv` support).
- **Modern Waveforms & Timeline Precision**: Bold rounded `A1` clip waveforms with `V1` ghost waveform shadow, clean pixel-locked ruler, dedicated `SFX` (`S1`) track with 6 offline cinematic sound effects, and real L/R peak-hold VU meters with `0 dBFS` red `CLIP` indicator.
- **Strict Online vs. Offline Engine Routing + Gemini 4 Helium**: Added **Gemini 4 Helium**, verified one-click offline local packs (`faster-whisper` + `NLLB-200` + `RapidOCR` + `Ollama`), and fixed **Read Screen → Apply to T1** and **AutoFit** single-cap pacing (`Weak ≤ 1.12×`, `Medium ≤ 1.24×`, `Strong ≤ 1.38×`).
- **30-Second Atomic Crash Recovery & 1-Click All-Pages Dub/Export**: Automatic snapshot recovery (`Restore` / `Preview` / `Discard` + media relink) and multi-episode `EP01.mp4`–`EP20.mp4` export queue.

---

## Key Features

### 1. Strict Online & 100% Offline Local AI Engines
- **Online Cloud AI**: Direct multi-key **Google Gemini AI** (`Gemini 4 Helium`, `Gemini 4 Carbon`, `Gemini 4 Hydrogen`, `Gemini 4 Argon`, `Gemini 4 Neon`, `Gemini 3.5/2.5 Flash`) and **CodeCraft API**.
- **100% Offline Local AI (Zero Internet Required After Install)**:
  - **Option 1 — Fast CPU Pack**: `faster-whisper` INT8 + `NLLB-200 600M` INT8 Khmer Translator (recommended for Intel Core i5/i7 & 8–16 GB RAM).
  - **Option 2 — Cinema LLM Pack**: `faster-whisper` + local **Ollama** (`Gemma 3` / `Qwen 2.5`) for natural cinema dialogue.
  - **SenseVoice Local ASR**: Ultra-fast local speech recognition with emotion & event detection.
- **Live PC Hardware Scan & Performance Monitor**: Inspects CPU, RAM, GPU, and disk space in **Settings → Performance** and recommends the optimal engine for your machine.

### 2. Read Screen Studio (Offline PP-OCRv4 & Cloud OCR)
- Reads burned-in Chinese/English/multilingual movie subtitles directly inside a resizable **Subtitle Focus Lens** ROI box.
- Works **100% offline** via **RapidOCR PP-OCRv4** + local `faster-whisper` + `NLLB-200`, or online via Gemini AI.
- Detects male/female actors, auto-creates optional **Erase Sub** blur boxes, and transfers video + translated Khmer subtitles directly to `T1` in one click (**Apply to T1**).

### 3. Khmer AI Voice Dubbing, Zero-Cutoff Tail Engine & VoxCPM2
- **Piseth & Sreymom Pure Original Tone**: Authentic Khmer male (`Piseth`) and female (`Sreymom`) neural voices with zero unwanted EQ coloration and single-pass pitch-preserving `atempo`.
- **Single-Cap Natural AutoFit**: `Weak (≤ 1.12×)`, `Medium (≤ 1.24×)`, and `Strong (≤ 1.38×)` with silent-gap borrowing — never creates unnatural chipmunk speedups and never clips the last spoken Khmer syllable.
- **VoxCPM2 Voice Cloning**: Upload reference voice folders into clean 3×3 voice cards to clone custom character voices.
- **1-Click Generate Dub for All Pages**: Batch-synthesizes Khmer voices across an entire multi-episode season automatically.
- **MDX-Net AI Vocal Isolation**: Offline `UVR-MDX-NET-Inst_HQ_3` vocal remover + FFmpeg DSP to cleanly separate background music & SFX from original dialogue.

### 4. Subtitle Studio, Casting & Khmer Pronunciation Dictionary
- **Multi-Speaker Casting (`S1`–`S4+`) & Acting Emotions**: Automatic distinct voice assignment per character, clickable Cast dropdown, and per-cue emotions (`Normal`, `Angry`, `Sad`, `Whisper`, `Excited`, `Narrator`).
- **Khmer Auto Split & Reading-Speed Guard**: Splits overly long Khmer lines at natural clause/word boundaries without breaking combining marks (`coeng`), flags lines above `22 CPS` (grapheme-aware), and runs **Auto-Optimize Timing** automatically.
- **25,000+ Khmer Pronunciation Engine + JSON/CSV Backup**: Built-in phonetic rules for difficult Khmer words, Pali-Sanskrit, numbers, currency, time, and locations, plus custom rule editor with `.JSON` and Excel-ready UTF-8 `.CSV` import/export.

### 5. Pro Multi-Track Timeline, Audio Waveforms, SFX & VU Meters
- **Clean Default Tracks + Expandable Overlays**: Starts focused on `V1` (Video), `T1` (Subtitles), and `A1` (AI Dub), with expandable `SFX` (`S1`), `BGM`, `TXT`, `LGO`, `FX`, and `BLR` tracks.
- **Modern Waveforms & ±50ms Sync Nudge**: Always-visible white rounded waveforms on `A1` dub clips over a subtle monochrome `V1` ghost shadow, plus `−50ms` / `+50ms` (Shift: `±10ms`) micro-sync controls and per-clip Reverb presets.
- **Offline Cinematic SFX Library & L/R Peak-Hold VU Meters**: Built-in `Whoosh`, `Dramatic Hit`, `Suspense Rise`, `Heartbeat`, `Slap`, and `Ding` clips rendered cleanly in preview & export, monitored by independent L/R peak-hold meters with `0 dBFS` red `CLIP` detection.

### 6. Video Stage Drawer, Greenscreen, Cinema Intro/Outro & Batch Export Presets
- **560px Blur-Backdrop Video Stage Drawer**: Aspect Ratio, Safe Zone Guide (with Subtitle Safe-Zone Auto-Avoid), Zoom, Flip, Rotate, Speed, Crop, Manual Watermark, Snapshot, Logo, Text, Effects, Smooth Ultra Key Greenscreen, Blur Box, and lag-free Fullscreen preview.
- **Saved Batch Export Preset Profiles**: One-click **TikTok / Reels 9:16**, **YouTube 16:9 1080p**, **Facebook Drama 4:5**, **4K UHD**, **Native Match**, **Core i5 Turbo 720p**, plus **+ Save Profile** for recurring series.
- **Online & Offline Hybrid CPU+GPU Export**: Local portable FFmpeg with NVIDIA NVENC / Intel QSV / AMD AMF + safe CPU fallback, smooth Cinema Intro/Outro fading, and **Export All Pages (`EP01.mp4`–`EP20.mp4`)** with cancel/retry and overwrite protection.

### 7. Movie-Ticket Multi-Page Bar, Crash Recovery & 5 Themes
- **Movie-Ticket Bottom Pages Bar**: Reorderable multi-episode tabs with inline `+` add page, horizontal scroll, and **Apply Pages**.
- **30-Second Atomic Crash Recovery**: Dual-slot auto-backup with **Restore**, **Preview**, **Discard**, and missing-media relinking after any unexpected shutdown.
- **5 Full-Workspace Themes (Light & Dark) + Bilingual UI**: Full English and Khmer (`EN` / `KH`) interface across every panel, modal, and button.

---

## Quick Start Workflow

1. **Load Media**: Click **Load Media** (or **Upload Folder** for multi-episode batches — choose **Separate Pages** or **Merge**).
2. **Transcribe & Translate**: Pick **Online** (Gemini / CodeCraft) or **Offline Local** (`faster-whisper` + `NLLB-200` / `Ollama`) in **Settings → Transcribe**, then click **Transcribe** or open **Read Screen Studio** for burned-in subtitles.
3. **Isolate Original Vocals**: Click **Isolate Voice** (right-click to pick **MDX-Net AI** or fast DSP) to keep clean movie BGM & SFX.
4. **Generate Khmer Dub**: Choose **AutoFit** (`Weak` / `Medium` / `Strong`), verify actor voices (`S1`, `S2`, ...), and click **Generate** (or **Generate All Pages**). Use **±50ms** on any `A1` clip to micro-sync dramatic lines.
5. **Style & Add SFX**: Adjust subtitle style, blur boxes, logos, greenscreen, intro/outro, and drop cinematic SFX onto the `SFX` track.
6. **Export**: Open **Export**, pick a saved **Batch Export Preset Profile** (`TikTok 9:16`, `YouTube 16:9`, `Facebook 4:5`, or your custom profile), and render single or **All Pages (`EP01.mp4`–`EP20.mp4`)** 100% locally.

---

## Installation & Automatic Updates

### New Installation
1. Download `ReiyoDubber Studio Setup 1.0.5.exe` from the **GitHub Releases** page.
2. Run the Windows installer and follow the setup wizard.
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
- **`S`**: Split clip at playhead
- **`[` / `]`**: Nudge selected cue timing
- **`1`–`4`**: Switch speaker/actor quick presets
- **`Ctrl + S`**: Save `.reiyo` project file
- **`Ctrl + Z` / `Ctrl + Shift + Z`**: Undo / Redo
- **`Escape`**: Close active modal or drawer

---

## Activation & Support

- **Studio Activation (`RYO1`)**: Open **Settings → Account** to activate or manage your Studio Pass.
- **Lead Developer / Admin (Telegram)**: [`@reiyoxx9698`](https://t.me/reiyoxx9698)
- **Customer Service / Support (Telegram)**: [`@tokitoohororo`](https://t.me/tokitoohororo)

---

## Khmer Documentation (ឯកសារណែនាំជាភាសាខ្មែរ)

### ទិដ្ឋភាពទូទៅ
**ReiyoDubber Studio v1.0.5** គឺជាកម្មវិធីស្ទូឌីយោដ៏ទំនើបសម្រាប់កុំព្យូទ័រ Windows ដើម្បី **ដកស្រង់អក្សរ អានអក្សរលើអេក្រង់ (Read Screen OCR) បកប្រែ បញ្ចូលសំឡេង AI ភាសាខ្មែរ កាត់ត Timeline លាយសំឡេង SFX និងបញ្ចេញវីដេអូ 1:1 ទាំង Online និង Offline**។

### អ្វីថ្មីក្នុងជំនាន់ v1.0.5
- **លែងដាច់កន្ទុយសំឡេង AI ខ្មែរ**: កែសម្រួលប្រព័ន្ធកាត់សំឡេងស្ងាត់ (`-44 dBFS` + កន្ទុយធម្មជាតិ `95ms`) និងការពារកន្ទុយសំឡេងពេលប្រើ AutoFit, VoxCPM2, Live Playback និង Export 100%។
- **ប៊ូតុងរំកិលសំឡេង ±50ms លើ A1**: ផ្គូផ្គងសំឡេងបញ្ចូលឱ្យត្រូវមាត់តួអង្គយ៉ាងច្បាស់ក្នុងមួយចុច (ចុច `Shift` សម្រាប់ `±10ms`)។
- **Batch Export Preset Profiles**: មានគំរូរួចជាស្រេចសម្រាប់ **TikTok / Reels 9:16**, **YouTube 16:9 1080p**, **Facebook Drama 4:5** និងអាច **+ Save Profile** រក្សាទុកប្រើលើកក្រោយដោយស្វ័យប្រវត្តិ។
- **នាំចូល / នាំចេញវចនានុក្រមបញ្ចេញសំឡេងខ្មែរ (`.JSON` / `.CSV`)**: រក្សាទុកឈ្មោះតួអង្គ និងពាក្យខ្មែរពិសេស ដើម្បីចែករំលែកឆ្លងរឿង ឬកុំព្យូទ័រផ្សេងទៀត។
- **Offline Local AI 100% + Gemini 4 Helium**: គាំទ្រ **faster-whisper**, **SenseVoice**, **NLLB-200**, **Ollama**, និង **RapidOCR** ក្នុងម៉ាស៊ីនផ្ទាល់ និងគាំទ្រ **Gemini 4 Helium** សម្រាប់ Online។
- **ទំនាក់ទំនង Admin / Dev**: Telegram [`@reiyoxx9698`](https://t.me/reiyoxx9698) · **Support**: [`@tokitoohororo`](https://t.me/tokitoohororo)

