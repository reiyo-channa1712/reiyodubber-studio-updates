<img width="256" height="256" alt="icon" src=<p align="center">
  <img src=""https://github.com/user-attachments/assets/a0347306-5240-44ae-b4ec-0414cb67f438" alt="ReiyoDubber Studio Logo" width="140" />
</p> />


# ReiyoDubber Studio v1.4.1 PRO

**All-in-One Desktop AI Video Localization, Transcription, Khmer & Multilingual Voice Dubbing, Subtitle Design, and Hybrid CPU+GPU Cinema Rendering Studio for Windows.**

Translate. Transcribe. Dub. Style. Render.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
   - [Direct Gemini Web AI Pipeline, 5-Pass SRT QC v2.0 & Auto Sync End](#1-direct-gemini-web-ai-pipeline-5-pass-srt-qc-v20--auto-sync-end)
   - [Multi-Account Gemini Web Router Console (29 Stage Styles + 36 Themes + 36 Cores)](#2-multi-account-gemini-web-router-console-29-stage-styles--36-themes--36-cores)
   - [Khmer & Multilingual AI Voice Dubbing, Auto Fit & AI Auto LipSync](#3-khmer--multilingual-ai-voice-dubbing-auto-fit--ai-auto-lipsync)
   - [Subtitle Studio & 8-Track Professional Timeline Editor](#4-subtitle-studio--8-track-professional-timeline-editor)
   - [Online & Offline Final Export (Hybrid CPU + GPU)](#5-online--offline-final-export-hybrid-cpu--gpu)
   - [Ultra Key Greenscreen, Effects & Cinema Studio](#6-ultra-key-greenscreen-effects--cinema-studio)
   - [Multi-Page Batch Workflow (125+ Episodes) & Workspace Tools](#7-multi-page-batch-workflow-125-episodes--workspace-tools)
   - [Themes, Visual Personalization & Security](#8-themes-visual-personalization--security)
3. [Quick Start Workflow](#quick-start-workflow)
4. [Installation & Automatic Updates](#installation--automatic-updates)
5. [System Requirements](#system-requirements)
6. [Keyboard Shortcuts](#keyboard-shortcuts)
7. [Activation, Licensing & Support](#activation-licensing--support)
8. [Khmer Documentation (ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)](#khmer-documentation-ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)

---

## Overview

**ReiyoDubber Studio v1.4.1 PRO** is a native Windows desktop application crafted for movie recap creators, drama localizers, anime editors, documentary producers, and localization studios. It unifies direct Gemini Web multimodal transcription and translation, a built-in multi-account failover router, authentic Khmer neural voices (**Piseth** and **Sreymom**), custom voice cloning (**VoxCPM2**), broadcast audio mixing, Ultra Key greenscreen compositing, a CapCut/Premiere-grade 8-track timeline, and 1:1 Online & Offline Hybrid CPU+GPU FFmpeg rendering inside one fast desktop workspace.

---

## Key Features

### 1. Direct Gemini Web AI Pipeline, 5-Pass SRT QC v2.0 & Auto Sync End
- **1:1 Direct Gemini Web Master Pipeline**: Powers **Transcribe**, **Translate**, **Read Screen OCR**, **Run All**, and **Auto Dub** with zero-reencode MP4 upload, synchronized `HH:MM:SS,mmm` timestamps, audio-primary speaker gender detection (`Male` / `Female`), and resilient malformed/truncated JSON recovery with automatic retry.
- **Bundled 5-Pass Deterministic SRT QC v2.0 (`SKILL.md` + `validate_srt.py --dub-mode --fix`)**: Runs automatically using bundled Python (`resources/python/python.exe` with system fallback) and writes every repaired cue directly back into your timeline:
  1. Structure, non-empty cue validation, and automatic bracketed SFX/song stripping (`[music]`, `(laughs)`, `[applause]`)
  2. Monotonic timestamp ordering, dub-mode 1-speaker-per-cue enforcement, `>= 80ms` speaker-turn breathing gap, and readable duration bounds (`0.4s - 7.0s`)
  3. Markdown stripping, TTS-friendly number/punctuation formatting, and automatic detection + re-translation of leaked foreign scripts (CJK, Kana, Hangul, Thai, Lao, Vietnamese, Myanmar/Burmese, Cyrillic, Arabic, Devanagari)
  4. Unicode NFC normalization, zero-width space (`U+200B`) spam removal, and Khmer `coeng` (`U+17D2`) / vowel-before-coeng auto-repair
  5. Khmer Lip-Sync pacing limits (`<= 52` Khmer CPL, `<= 18-22` CPS), Cast & Register consistency, automatic collapse of 3+ hallucinated repetition-loop cues, and early-stop video coverage detection
- **Automatic Sync End Across All 5 Subtitle Flows**: **Transcribe**, **Read Screen**, **Import SRT**, **Run All**, and **Auto Dub** automatically synchronize subtitle cue endings with a clean `80ms` speaker-turn breath gap, eliminate duplicate-start overlaps, re-clamp overflowing cues once video duration finishes loading, and align cues, logos, text layers, and blur boxes via the manual **Sync End** tool.
- **Live QC Inspector Badge in Subtitle Studio**: Displays a live `QC PASS` or `QC Issues` pill directly above the cue table. Click to inspect flagged cues, jump directly to timestamps, or repair issues in one click with **Auto-Fix All**.
- **Read Screen Studio (OCR)**: Dedicated burned-in subtitle scanner synced with your uploaded video, featuring visual Subtitle Focus ROI cropping, preserved stereo audio, Auto Fit strength guidance, resilient retry recovery, and automatic burned-in subtitle blur covers across single or multiple pages.

### 2. Multi-Account Gemini Web Router Console (29 Stage Styles + 36 Themes + 36 Cores)
- **Executive Neural Command Console**: Built-in multi-account Gemini Web routing and automatic quota-failover engine — works with Free, Pro, and Ultra Google accounts with zero API key required.
- **29 Distinct Architectural Stage Styles (`Stage Styles (29)`)**: Not just color themes — transforms the actual shape, material, layout, and beam geometry of the **Gmail node cards**, the **middle `REIYO CORE` hub**, and the **connecting beams** across 5 formations (`Orbit`, `Wings`, `Bus`, `Diamond`, `Arc`) and 6 beam engines (curved dashed, glowing solid arcs, 90-degree orthogonal PCB traces with solder pads, crisp straight lasers, twin parallel speed rails, and S-curve plasma conduits). Includes `Classic Ceramic Orbit`, `Obsidian Command`, `Cyber HUD Chamfer`, `Circuit PCB Silicon`, `Hologram Prism`, `Royal 24K Gold Vault`, `Cinema Boarding Pass`, `Matrix CRT Terminal`, `Synthwave Neon 80s`, `Executive Bento Pro`, `Carbon GT Telemetry`, `Arctic Crystal Prism`, `Angkor Temple Relief`, `Crimson Sentinel`, `Sakura Silk Ribbon`, `Blueprint CAD Grid`, `Neo-Brutalist Pop`, `Quantum Hex Lab`, `Bio-Luminescent Pod`, `Rose Gold Atelier`, `Solar Corona Ring`, `Leica Monochrome`, `Retro Cyber Window`, `Starship Command Deck`, `Titanium Aero HUD`, `Sapphire Sovereign`, `Emerald Neural Nexus`, `Champagne Prestige`, and `Cosmic Nebula Pulse`.
- **36 Live Router Visual Themes & 36 Animated Middle Core Icons**: Mix and match **29 Stage Styles x 36 Themes x 36 Core Icons** with category filters and one-click **Shuffle**.
- **Live 4-Tile Telemetry & Per-Gmail Token/Credit Alerts**: Monitors **Engine Status**, **Pool Health**, combined **Credits Left**, average **Speed / Served Requests**, and per-Gmail daily quota progress bars with Near-Limit / Limit-Reached alerts.

### 3. Khmer & Multilingual AI Voice Dubbing, Auto Fit & AI Auto LipSync
- **Piseth & Sreymom Original Neural Voices**: Authentic Khmer male (`Piseth`) and female (`Sreymom`) studio voices preserving original vocal tone via single-pass pitch-preserving FFmpeg `atempo`.
- **34,177-Word Khmer Pronunciation Engine**: Built-in phonetic dictionary and custom pronunciation rule manager for accurate reading of complex Khmer clusters, Pali-Sanskrit terms, numbers, time expressions, and cinema dialogue.
- **Precision Auto Fit (`Weak` / `Medium` / `Strong`)**:
  - Natural Khmer speed caps (`Weak`: max `1.16x`, `Medium`: max `1.28x`, `Strong`: max `1.42x`) with smart silent-gap borrowing so Piseth and Sreymom breathe naturally into empty gaps before speeding up.
  - Zero mid-word WAV cutoffs (uses gentle collision-safe `atempo` instead of slicing off final words).
  - Cache-aware regeneration (switching `Weak` / `Medium` / `Strong` immediately regenerates fresh audio) and full respect for manual per-cue speed overrides.
- **Auto Dub + AI Auto LipSync**: One-click **Auto Dub** automatically runs **AI Auto LipSync** on fast lines before TTS synthesis, isolates original vocals at 50% BGM/SFX mix, synthesizes Piseth/Sreymom voices with zero pitch-shift double-speedup, resolves overlaps, and runs **Sync End**.
- **VoxCPM2 Voice Cloning**: Optional local CPU or remote GPU voice cloning with strict Male/Female profile routing integrated directly into Default Male and Default Female selectors.
- **Pro Studio Audio Mixer & Neural Vocal Isolation**: Dedicated bus volume controls (`V1`, `A1`, `BGM`), live VU metering, broadcast loudness normalization (`LUFS`), studio reverb presets, auto-ducking, and corrupt-AAC safe MDX/Demucs/DSP vocal removal (`Music+SFX`, `SFX Only`, `Music Only`, `Vocals Only`).

### 4. Subtitle Studio & 8-Track Professional Timeline Editor
- **8-Track Professional Timeline**:
  - `V1`: Main video and original audio (multi-clip split, trim, lossless turbo merge)
  - `T1`: Subtitle cue track
  - `A1`: AI dubbed audio clips and imported custom voice clips (real decoded PCM waveforms, emerald tint for imported voice clips)
  - `BGM`: Background music or isolated SFX/instrumental stem
  - `TXT`: Free-style text overlays and animated templates
  - `LGO`: Brand logos, imported images, and greenscreen sponsor overlays
  - `FX`: Color grading and video filters
  - `BLR`: Privacy blur and burned-in subtitle cover boxes
- **Modern Subtitle Studio**: Word-synced karaoke highlighting, smooth transitions, rich badge presets, Khmer & Latin fonts, per-word font/color styling, inline editing, timing nudge, overlap repair, ripple delete, loop audition, and `.srt` / `.vtt` / bilingual `.ass` export.
- **Timeline Precision Controls**: Zoom slider, snap-to-grid, razor/cut, delete, sync-end alignment, and track lock/visibility toggles.

### 5. Online & Offline Final Export (Hybrid CPU + GPU)
- **Works 100% Online AND Offline**: Export runs locally via bundled portable FFmpeg (`resources/bin/ffmpeg.exe`) with zero external network dependency — identical performance with internet or completely offline.
- **3-Way Compute Engine Selector**:
  - **Hybrid CPU + GPU (Default)**: Multi-core CPU filters and audio mixing running in parallel with hardware GPU encoding (`NVIDIA NVENC` / `Intel QSV` / `AMD AMF`) plus automatic safe CPU `x264` fallback.
  - **GPU Hardware** or **CPU Multi-Core** selectable anytime (also respected by Auto-Export in Run All / Auto Dub).
- **100+ Episode Batch Export Picker**: Built-in episode search, `All` / `First 20` / `Current` quick actions, and smooth scrollable boarding-pass tickets for huge multi-episode seasons.

### 6. Ultra Key Greenscreen, Effects & Cinema Studio
- **Upgraded Ultra Key Greenscreen**: Dual-stage green/blue hue dominance cutout with spill suppression, edge smoothness, shadow cleanup, live eyedropper, backdrop replacement (`Alpha`, `Solid Color`, `Blur BG`, `Photo`), instant paused first-frame rendering, and dedicated **`+ Upload Greenscreen Video / Image`** workflow.
- **16 Overlay Animations & Timed In/Out Controls**: `Static`, `Slide Up`, `Slide Down`, `Slide Left`, `Slide Right`, `Fade In`, `Pop In`, `Bounce In`, `Zoom In`, `Zoom Out`, `Swing`, `Pulse`, `Float`, `Shake`, `Glow Wave`, and `Spin` with exact `In / Out` second timing rendered 1:1 in preview and export.
- **Channel Brand Packs, Smart 16:9 to 9:16 Auto-Reframe & Recap Hook Builder**: Save/apply complete channel looks in one click, auto-reframe widescreen footage to vertical `9:16`, capture `5s`/`6s`/`8s` opening movie hooks directly from the playhead, and insert timed greenscreen sponsors.

### 7. Multi-Page Batch Workflow (125+ Episodes) & Workspace Tools
- **12-Tile Workspace Tools Deck**: `Load Media`, `Load BGM`, `Load Voice`, `Load Image`, `Upload Folder`, `Mute Voice`, `Isolate Voice`, `Import SRT`, `Export SRT`, `Intro & Outro`, `Transcribe`, and `Generate`.
- **Engineered for 125+ Episode Projects**:
  - Instant **Apply Style & Overlays Across Pages** deck with pre-hashed comparison, live search, status tabs (`All` / `Pending` / `Synced`), and independent scrollable panes.
  - Zero-stutter async IndexedDB auto-backup for large projects (never hits `localStorage` 5 MB limits).
  - Automatic stop of active dub audio on page switch, clean multi-page ref synchronization, and automatic cleanup of all backend child processes on close.
  - Scrollbar-free bottom ticket Pages taskbar (`< >`) plus unified glassmorphic premium scrollbars inside all modals and panels.

### 8. Themes, Visual Personalization & Security
- **Light Glass & Carbon Obsidian Dark Mode**: Paired with instant non-blocking offline startup and crisp 100% View Scale default.
- **21 Top Taskbar Live Animated Themes**: Includes **Christmas 25 Dec Cinema Celebration**, **New Year 2027 Fireworks Countdown**, **Chinese New Year 2027 (Feb 6)**, **Angkor Wat Anime Sunrise**, plus executive live themes (`Sapphire Aurora Wave`, `Emerald Matrix Pulse`, `Crimson Cinema Velvet`, `Solar Eclipse Gold`, `Violet Cosmic Nebula`, `Khmer Jade Naga`, `Rose Gold Atelier`, `Titanium Obsidian Pro`, and more).
- **24 Studio Accent Color Combos & 27 Brand Icons**: Synced live across Topbar, 3D Studio Visa Card, and RouterPool window.
- **Hardware-Bound Security & Lock Key**: Studio Visa Pass (`RYO1`), separate RouterPool license (`RYR1`), optional Studio Lock Password, and JSON settings backup/restore.

---

## Quick Start Workflow

1. **Load Video**: Click **Load Media** (or **Upload Folder**). Choose **Separate Pages** for multi-episode batches or **Merge** for a single continuous timeline.
2. **Transcribe & Translate**: Click **Transcribe** (or **Read Screen** for burned-in subtitles, or **Auto Dub** for full automation). 5-Pass SRT QC v2.0 + Auto Sync End run automatically.
3. **Isolate Vocals**: Click **Isolate Voice** to strip original dialogue while preserving movie SFX and background music cleanly.
4. **Dub AI Voices**: Pick **Auto Fit** (`Weak` / `Medium` / `Strong`), verify **Piseth** / **Sreymom** or **VoxCPM2**, and click **Generate**.
5. **Style & Composite**: Customize Khmer subtitle badges, add Logos / Images (**Load Image**), custom audio (**Load Voice**), **Ultra Key Greenscreen** sponsors with **Slide Up** & **In/Out** timing, **Channel Brand Packs**, and **Intro & Outro / Hook**.
6. **Final Render**: Click **Final Render** to export crisp 1:1 MP4/MOV/WebM video (works **Online & Offline** with **Hybrid CPU + GPU**).

---

## Installation & Automatic Updates

### New Installation
1. Download `ReiyoDubber Studio Setup 1.4.1.exe` (or `ReiyoDubber-Studio-v1.4.1-Setup.zip`) from the **GitHub Releases** page.
2. Run the installer and follow the on-screen setup wizard.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Updating an Existing Installation
1. Open **ReiyoDubber Studio**.
2. Go to **Settings -> About -> Check for Updates**.
3. Click **Download & Install Update** — the app downloads the latest release, installs cleanly, and restarts into `v1.4.1` automatically.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | 4-Core x64 Processor | 8-Core+ Intel / AMD Processor |
| **RAM** | 8 GB | 16 GB or higher |
| **GPU** | Integrated Graphics | NVIDIA NVENC / AMD AMF / Intel QSV GPU for Hybrid rendering |
| **Storage** | 2 GB free disk space | 10 GB+ SSD free space for media & exports |
| **Network** | Optional (required only for online Gemini Web AI & Edge TTS; startup, editing & Final Export work 100% offline) | Broadband connection for AI Transcribe/Dub |

---

## Keyboard Shortcuts

Press **`?`** anytime inside ReiyoDubber Studio to view or customize all shortcuts (**Settings -> Shortcuts**):

- **`Space`**: Play / Pause video preview
- **`Ctrl + S`**: Save `.reiyo` project bundle
- **`Ctrl + Z` / `Ctrl + Y`**: Undo / Redo edit history
- **`B`**: Toggle A/B Original Audio Compare
- **`Escape`**: Close active modal or inspector overlay

---

## Activation, Licensing & Support

- **Studio Activation (`RYO1`)**: Open **Settings -> Account**, copy your Machine Hardware Key (**HWID**), and activate your Studio Visa Pass.
- **RouterPool Activation (`RYR1`)**: Separate hardware-bound activation key for the built-in multi-account Gemini Web Router Console.
- **Direct Admin & Technical Support**:
  - Open **Settings -> Contact Admin / Support** to compose a diagnostic ticket with studio version and HWID attached automatically.
  - Telegram Admin / Lead Developer: **`@reiyoxx9698`**

---

## Khmer Documentation (ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)

### ទិដ្ឋភាពទូទៅ
**ReiyoDubber Studio v1.4.1 PRO** គឺជាកម្មវិធីស្ទូឌីយោដ៏ទំនើប និងគ្រប់ជ្រុងជ្រោយសម្រាប់កុំព្យូទ័រ Windows ដែលបង្កើតឡើងសម្រាប់អ្នកធ្វើវីដេអូសង្ខេបរឿង អ្នកបកប្រែរឿងភាគ Anime និងស្ទូឌីយោផលិតវីដេអូ ដើម្បី **បកប្រែ ដកស្រង់អក្សរ បញ្ចូលសំឡេង AI ខ្មែរ រចនាអក្សររត់ កាត់ផ្ទៃបៃតង និងបញ្ចេញវីដេអូ 1:1 ទាំង Online និង Offline** នៅក្នុងកម្មវិធីតែមួយ។

### មុខងារសំខាន់ៗទាំងអស់

1. **ប្រព័ន្ធ AI Transcribe, Translate, Read Screen & 5-Pass SRT QC v2.0 + Auto Sync End**
   - ភ្ជាប់ផ្ទាល់ 1:1 ជាមួយ Gemini Web សម្រាប់ **Transcribe**, **Translate**, **Read Screen OCR**, **Run All** និង **Auto Dub** ដោយកំណត់ម៉ោង (`HH:MM:SS,mmm`), បែងចែកសំឡេងប្រុស/ស្រី និងសាកល្បងឡើងវិញដោយស្វ័យប្រវត្តិពេលទិន្នន័យខ្វះ។
   - **5-Pass SRT QC v2.0 (`SKILL.md` + `validate_srt.py --dub-mode --fix`)**: ប្រើ Python ភ្ជាប់មកស្រាប់ក្នុងកម្មវិធី ជួសជុល Markdown, កាត់ SFX `[music]`, ការពារ និងបកប្រែឡើងវិញនូវអក្សរបរទេស (ចិន វៀតណាម មីយ៉ាន់ម៉ា ថៃ ឡាវ), លុបជួរ AI និយាយដដែលៗ និងជួសជុលជើងអក្សរខ្មែរ (`coeng`) បញ្ជូនត្រឡប់ចូល Timeline ដោយស្វ័យប្រវត្តិ។
   - **Auto Sync End ស្វ័យប្រវត្តិគ្រប់លំហូរទាំង 5**: រក្សាចន្លោះដកដង្ហើម `80ms` រវាងអ្នកនិយាយ ការពារការជាន់ម៉ោង និងតម្រឹមចុង Subtitle ត្រូវតាមរយៈពេលវីដេអូ 100%។

2. **Gemini Web Router Console (29 Stage Styles + 36 Themes + 36 Core Icons)**
   - បន្ថែម **29 ស្ទាយរចនាប័ទ្ម Stage ផ្សេងៗគ្នា** ដែលប្តូរទាំងរូបរាងកាត Gmail, រូបរាងស្នូលកណ្តាល `REIYO CORE`, ទីតាំងតម្រៀប 5 បែប (`Orbit`, `Wings`, `Bus`, `Diamond`, `Arc`) និងខ្សែថាមពល 6 បែប (រួមទាំងខ្សែ PCB 90°, Laser, Dual Rail, Wave Conduit)។
   - រួមបញ្ចូល **36 Themes ផ្ទៃក្រោយ**, **36 រូបស្នូលកណ្តាលមានចលនា**, ប៊ូតុង **Shuffle**, និងការជូនដំណឹងពេលគណនី Gmail ណាមួយជិតអស់កូតា Token/Credit។

3. **សំឡេង AI ខ្មែរ Piseth & Sreymom + Auto Fit ធម្មជាតិ + AI Auto LipSync + VoxCPM2**
   - សំឡេងប្រុស **ពិសិដ្ឋ (Piseth)** និងសំឡេងស្រី **ស្រីមុំ (Sreymom)** រក្សាទឹកដមដើម 100% ជាមួយឃ្លាំងពាក្យបញ្ចេញសំឡេងខ្មែរជាង **34,177 ពាក្យ**។
   - **Auto Fit ថ្មី (Weak `1.16x` / Medium `1.28x` / Strong `1.42x`)**: ខ្ចីចន្លោះស្ងាត់មុនជួរបន្ទាប់ដើម្បីកុំឱ្យសំឡេងនិយាយលឿនពេក មិនកាត់ពាក្យចុងប្រយោគ បង្កើតសំឡេងថ្មីភ្លាមពេលប្តូរ Weak/Medium/Strong និងគោរពល្បឿនដែលអ្នកកំណត់ដោយដៃ។
   - **Auto Dub + AI Auto LipSync**: បង្រួមប្រយោគខ្មែរដែលលឿនពេកមុនបង្កើតសំឡេង រួមជាមួយ **Pro Studio Audio Mixer** និង **Neural Vocal Isolation**។

4. **Final Export ទាំង Online & Offline (Hybrid CPU + GPU) & គាំទ្រ 125+ ទំព័ររលូន**
   - **Final Export (Hybrid CPU + GPU)**: ដំណើរការក្នុងម៉ាស៊ីន 100% ទាំងមាន និងគ្មានអ៊ីនធឺណិត ប្រើ CPU + NVIDIA/Intel/AMD GPU ព្រមគ្នា និងប្តូរទៅ CPU ស្វ័យប្រវត្តិពេល GPU មិនគាំទ្រ។
   - **គាំទ្រគម្រោងធំ 125+ ទំព័រគ្មាន Lag**: Apply Pages, Export Batch និង Transcribe Picker មានប្រអប់ស្វែងរក, Scrollbar ទំនើបស្អាត (មិនប៉ះពាល់ Bottom Pages Taskbar `< >`), និង Auto-Save តាម IndexedDB គ្មានទាក់។
   - **Ultra Key Greenscreen, Load Voice, Load Image, 16 ចលនា Overlay, Channel Brand Packs, Smart 9:16 & Hook Builder**: គ្រប់មុខងារកាត់តកម្រិតអាជីព។

5. **Themes មានចលនាលើ Topbar & ការអាប់ដេតស្វ័យប្រវត្តិ**
   - មាន **21 Topbar Live Animated Themes** (Christmas 25 Dec, New Year 2027, ចូលឆ្នាំចិន 2027, អង្គរវត្ត), **24 ពណ៌ Accent**, **27 ឡូហ្គោ** និងបើកកម្មវិធី Offline បានលឿនភ្លាមៗ។
   - អាប់ដេតក្នុងកម្មវិធីតាម **Settings -> About -> Check for Updates**។
   - ទំនាក់ទំនង Admin ដើម្បីសុំ Activation Key (`RYO1` / `RYR1`) ឬជំនួយបច្ចេកទេស៖ Telegram **`@reiyoxx9698`**។
