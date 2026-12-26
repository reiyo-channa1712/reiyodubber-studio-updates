<p align="center">
  <img src="https://github.com/user-attachments/assets/a0347306-5240-44ae-b4ec-0414cb67f438" alt="ReiyoDubber Studio Logo" width="140" />
</p>

# ReiyoDubber Studio v1.0.0

**All-in-One Desktop AI Video Localization, Transcription, Khmer & Multilingual Voice Dubbing, Subtitle Design, and Hybrid CPU+GPU Cinema Rendering Studio for Windows.**

Translate · Transcribe · Dub · Style · Render

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
   - [Direct Gemini Web AI Pipeline, Built-In 5-Pass SRT QC & Auto Sync End](#1-direct-gemini-web-ai-pipeline-built-in-5-pass-srt-qc--auto-sync-end)
   - [Built-In Multi-Account REIYO RouterPool Console](#2-built-in-multi-account-reiyo-routerpool-console)
   - [Khmer & Multilingual AI Voice Dubbing, Auto Fit & AI Auto LipSync](#3-khmer--multilingual-ai-voice-dubbing-auto-fit--ai-auto-lipsync)
   - [Subtitle Studio & 8-Track Professional Timeline Editor](#4-subtitle-studio--8-track-professional-timeline-editor)
   - [Online & Offline Final Export (Hybrid CPU + GPU)](#5-online--offline-final-export-hybrid-cpu--gpu)
   - [Ultra Key Greenscreen, Effects & Cinema Studio](#6-ultra-key-greenscreen-effects--cinema-studio)
   - [Multi-Page Batch Workflow (125+ Episodes) & Folder-Tab Pages Bar](#7-multi-page-batch-workflow-125-episodes--folder-tab-pages-bar)
   - [5 Full-Workspace Themes, Clean Topbar & Security](#8-5-full-workspace-themes-clean-topbar--security)
3. [Quick Start Workflow](#quick-start-workflow)
4. [Installation & Automatic Updates](#installation--automatic-updates)
5. [System Requirements](#system-requirements)
6. [Keyboard Shortcuts](#keyboard-shortcuts)
7. [Activation, Licensing & Support](#activation-licensing--support)
8. [Khmer Documentation (ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)](#khmer-documentation-ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)

---

## Overview

**ReiyoDubber Studio v1.0.0** is a native Windows desktop application crafted for movie recap creators, drama localizers, anime editors, documentary producers, and localization studios. It unifies direct Gemini Web multimodal transcription and translation, a clean multi-account failover router (**REIYO RouterPool**), authentic Khmer neural voices (**Piseth** and **Sreymom**), broadcast audio mixing, neural vocal isolation, Ultra Key greenscreen compositing, a CapCut/Premiere-grade 8-track timeline, and 1:1 Online & Offline Hybrid CPU+GPU FFmpeg rendering inside one sleek, modern workspace.

---

## Key Features

### 1. Direct Gemini Web AI Pipeline, Built-In 5-Pass SRT QC & Auto Sync End
- **Direct Gemini Web Multimodal AI Pipeline**: Powers **Transcribe**, **Translate**, **Read Screen OCR**, **Run All**, and **Auto Dub** via REIYO RouterPool with PTS-locked MP4 upload, speech onset/release `HH:MM:SS,mmm` timestamps (`+/-50ms`), duration-aware **Auto Fit** (`Weak` / `Medium` / `Strong`) synced with **Generate**, audio-primary speaker gender detection (`Male` / `Female`), and automatic retry recovery.
- **Built-In 5-Pass Deterministic SRT QC Engine**: Runs automatically inside the native Node backend with zero external scripts or dependencies required:
  1. Structure & non-empty cue validation plus automatic bracketed SFX/song stripping (`[music]`, `(laughs)`, `[applause]`)
  2. Monotonic timestamp ordering, 1-speaker-per-cue enforcement, overlap protection, and duration bounds
  3. Markdown stripping, TTS-friendly number/punctuation formatting, and automatic detection of leaked foreign scripts
  4. Unicode NFC normalization, zero-width space cleanup, and Khmer `coeng` (`U+17D2`) cluster repair
  5. Khmer pacing limits synced with Auto Fit (`Weak` / `Medium` / `Strong`) and automatic collapse of repetition-loop cues
- **Seamless Auto Sync End**: Automatically synchronizes subtitle cue endings with zero overlaps across **Transcribe**, **Read Screen**, **Import SRT**, **Run All**, and **Auto Dub**, plus manual **Sync END** alignment for cues, dubbed audio, logos, text layers, and blur covers.
- **Live QC Inspector Badge in Subtitle Studio**: Displays a live `QC PASS` or `QC Issues` pill directly above the cue table with one-click jump-to-cue and **Auto-Fix All**.
- **Read Screen Studio (OCR)**: Dedicated burned-in subtitle scanner synced with your video, featuring visual Subtitle Focus ROI cropping, Auto Fit strength guidance, resilient retry recovery, and automatic burned-in subtitle blur covers across single or multiple pages.

### 2. Built-In Multi-Account REIYO RouterPool Console
- **Clean Original Orbital Command Console**: Built-in multi-account Gemini Web routing and automatic quota-failover engine — works with Free, Pro, and Ultra Google accounts with zero API key required.
- **Live 4-Tile Telemetry & Per-Gmail Credit Alerts**: Monitors **Engine Status**, **Pool Health**, combined **Credits Left**, average **Speed / Served Requests**, and per-Gmail daily quota progress bars with Near-Limit / Limit-Reached alerts.
- **Instant Model Switching & Session Management**: Sign in multiple Google accounts, switch Gemini models live, re-verify cooled sessions in one click, and inspect real-time routing logs.

### 3. Khmer & Multilingual AI Voice Dubbing, Auto Fit & AI Auto LipSync
- **Piseth & Sreymom Original Neural Voices**: Authentic Khmer male (`Piseth`) and female (`Sreymom`) studio voices preserving original vocal tone via pitch-preserving FFmpeg `atempo`, running natively in Node with zero Python requirement.
- **34,000+ Word Khmer Pronunciation Engine**: Built-in phonetic dictionary and custom pronunciation rule manager for accurate reading of complex Khmer clusters, Pali-Sanskrit terms, numbers, time expressions, locations, and cinema dialogue.
- **Precision Auto Fit (`Weak` / `Medium` / `Strong`)**:
  - Natural Khmer speed caps (`Weak`: max `1.16x`, `Medium`: max `1.30x`, `Strong`: max `1.48x`) with smart silent-gap borrowing so voices breathe naturally before speeding up.
  - Zero mid-word WAV cutoffs and full respect for manual per-cue speed overrides.
- **One-Click Auto Dub**: Automatically transcribes, translates using your active Auto Fit profile, isolates original vocals cleanly, synthesizes Piseth/Sreymom voices, resolves overlaps, and runs **Sync End** (with **AI Auto LipSync Studio** available on demand).
- **Pro Studio Audio Mixer & Neural Vocal Isolation**: Dedicated bus volume controls (`V1`, `A1`, `BGM`), live VU metering, broadcast `-14 LUFS` loudness normalization, studio reverb presets, auto-ducking, and offline UVR-MDX-HQ3 / Demucs / DSP vocal removal (`Music+SFX`, `SFX Only`, `Music Only`, `Vocals Only`).

### 4. Subtitle Studio & 8-Track Professional Timeline Editor
- **8-Track Professional Timeline**:
  - `V1`: Main video and original audio (multi-clip split, trim, lossless turbo merge)
  - `T1`: Subtitle cue track
  - `A1`: AI dubbed audio clips and imported custom voice clips with decoded PCM waveforms
  - `BGM`: Background music or isolated SFX/instrumental stem
  - `TXT`: Free-style text overlays and animated templates
  - `LGO`: Brand logos, imported images, and greenscreen sponsor overlays
  - `FX`: Color grading and video filters
  - `BLR`: Privacy blur and burned-in subtitle cover boxes
- **Modern Subtitle Studio**: Word-synced karaoke highlighting, smooth transitions, rich badge presets, Khmer & Latin fonts, per-word styling, inline editing, timing nudge, overlap repair, ripple delete, loop audition, and `.srt` / `.vtt` / bilingual `.ass` export.

### 5. Online & Offline Final Export (Hybrid CPU + GPU)
- **Works 100% Online & Offline**: Export runs locally via bundled portable FFmpeg (`resources/bin/ffmpeg.exe`) with zero external network dependency.
- **3-Way Compute Engine Selector**:
  - **Hybrid CPU + GPU (Default)**: Multi-core CPU filters and audio mixing running in parallel with hardware GPU encoding (`NVIDIA NVENC` / `Intel QSV` / `AMD AMF`) plus automatic safe CPU `x264` fallback.
  - **GPU Hardware** or **CPU Multi-Core** selectable anytime.
- **100+ Episode Batch Export Picker**: Built-in episode search, `All` / `First 20` / `Current` quick actions, and smooth multi-episode export queue.

### 6. Ultra Key Greenscreen, Effects & Cinema Studio
- **Upgraded Ultra Key Greenscreen**: Dual-stage green/blue hue dominance cutout with spill suppression, edge smoothness, shadow cleanup, live eyedropper, backdrop replacement (`Alpha`, `Solid Color`, `Blur BG`, `Photo`), and dedicated greenscreen video/image upload.
- **16 Overlay Animations & Timed In/Out Controls**: `Static`, `Slide Up`, `Slide Down`, `Slide Left`, `Slide Right`, `Fade In`, `Pop In`, `Bounce In`, `Zoom In`, `Zoom Out`, `Swing`, `Pulse`, `Float`, `Shake`, `Glow Wave`, and `Spin` rendered 1:1 in preview and export.
- **Channel Brand Packs, Smart 16:9 to 9:16 Auto-Reframe & Recap Hook Builder**: Save/apply complete channel looks in one click, auto-reframe widescreen footage to vertical `9:16`, and capture opening movie hooks directly from the playhead.

### 7. Multi-Page Batch Workflow (125+ Episodes) & Folder-Tab Pages Bar
- **Wider Ergonomic Workspace Sidebar**: Expanded video stage & 12-tile Workspace Tools deck (`Load Media`, `Load BGM`, `Load Voice`, `Load Image`, `Upload Folder`, `Mute Voice`, `Isolate Voice`, `Import SRT`, `Export SRT`, `Intro & Outro`, `Transcribe`, and `Generate`).
- **Modern Folder-Tab Bottom Pages Bar**: Clean OS/IDE-style folder tabs along the bottom bar with folder icons, episode numbers, drag-to-reorder, double-click rename, status indicators, inline `+ Add Page`, smooth horizontal scroll controls (`< >`), and one-click **Apply Pages**.
- **Async IndexedDB Auto-Backup**: Zero-stutter project recovery for huge multi-episode seasons without hitting browser `localStorage` limits.

### 8. 5 Full-Workspace Themes, Clean Topbar & Security
- **5 Curated Full-Workspace Themes** (applied seamlessly across the entire app — surfaces, sidebar, topbar, video monitor, timeline, folder bar, modals, and RouterPool):
  1. **Studio Indigo** (Default)
  2. **Deep Ocean**
  3. **Emerald Mastering**
  4. **Cinema Gold**
  5. **Velvet Crimson**
- **Light & Dark Mode**: Instant smooth switching paired cleanly with all 5 workspace themes.
- **Clean Distraction-Free Topbar & Official Brand Logo**: Minimal executive glass header featuring the official ReiyoDubber Studio logo, quick Save/Open `.reiyo`, Undo/Redo, RouterPool, Studio Visa Pass, Language switcher (`EN` / `KH`), View Scale (`90%–115%`), Shortcuts, Theme toggle, and Settings.
- **Hardware-Bound Security & Lock Key**: Studio Visa Pass (`RYO1`), separate RouterPool license (`RYR1`), optional Studio Lock Password, and JSON settings backup/restore.

---

## Quick Start Workflow

1. **Load Video**: Click **Load Media** (or **Upload Folder**). Choose **Separate Pages** for multi-episode batches or **Merge** for a single continuous timeline.
2. **Transcribe & Translate**: Click **Transcribe** (or **Read Screen** for burned-in subtitles, or **Auto Dub** for full automation). Built-in 5-Pass SRT QC + Auto Fit + Seamless Sync END run automatically.
3. **Isolate Vocals**: Click **Isolate Voice** to strip original dialogue while preserving movie SFX and background music cleanly.
4. **Dub AI Voices**: Pick **Auto Fit** (`Weak` / `Medium` / `Strong`), verify **Piseth** / **Sreymom**, and click **Generate**.
5. **Style & Composite**: Customize Khmer subtitle badges, add Logos / Images (**Load Image**), custom audio (**Load Voice**), **Ultra Key Greenscreen** overlays, **Channel Brand Packs**, and **Intro & Outro / Hook**.
6. **Final Render**: Click **Final Render** to export crisp 1:1 MP4/MOV/WebM video (works **Online & Offline** with **Hybrid CPU + GPU**).

---

## Installation & Automatic Updates

### New Installation
1. Download `ReiyoDubber Studio Setup 1.0.0.exe` (or `ReiyoDubber-Studio-v1.0.0-Setup.zip`) from the **GitHub Releases** page.
2. Run the installer and follow the on-screen Hardware Readiness Scan wizard.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Updating an Existing Installation
1. Open **ReiyoDubber Studio**.
2. Go to **Settings -> About -> Check for Updates**.
3. Click **Download & Install Update** — the app downloads the latest release, verifies SHA-256, installs cleanly, and restarts automatically while preserving all keys and accounts.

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
- **`Ctrl + Z` / `Ctrl + Shift + Z`**: Undo / Redo edit history
- **`B`**: Toggle A/B Original Audio Compare
- **`C`**: Razor Split selected clip at playhead
- **`Escape`**: Close active modal or inspector overlay

---

## Activation, Licensing & Support

- **Studio Activation (`RYO1`)**: Open **Settings -> Account**, copy your Machine Hardware Key (**HWID**), and activate your Studio Visa Pass.
- **RouterPool Activation (`RYR1`)**: Separate hardware-bound activation key for the built-in multi-account Gemini Web Router Console.
- **Direct Admin & Technical Support**:
  - Open **Settings -> Contact & Support** to compose a diagnostic ticket with studio version and HWID attached automatically.
  - Telegram Admin / Lead Developer: **`@reiyoxx9698`**

---

## Khmer Documentation (ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)

### ទិដ្ឋភាពទូទៅ
**ReiyoDubber Studio v1.0.0** គឺជាកម្មវិធីស្ទូឌីយោដ៏ទំនើប និងគ្រប់ជ្រុងជ្រោយសម្រាប់កុំព្យូទ័រ Windows ដែលបង្កើតឡើងសម្រាប់អ្នកធ្វើវីដេអូសង្ខេបរឿង អ្នកបកប្រែរឿងភាគ Anime និងស្ទូឌីយោផលិតវីដេអូ ដើម្បី **បកប្រែ ដកស្រង់អក្សរ បញ្ចូលសំឡេង AI ខ្មែរ រចនាអក្សររត់ កាត់ផ្ទៃបៃតង និងបញ្ចេញវីដេអូ 1:1 ទាំង Online និង Offline** នៅក្នុងកម្មវិធីតែមួយ។

### មុខងារសំខាន់ៗទាំងអស់

1. **ប្រព័ន្ធ AI Transcribe, Translate, Read Screen & 5-Pass SRT QC + Auto Sync End**
   - ភ្ជាប់ផ្ទាល់ 1:1 ជាមួយ Gemini Web Router សម្រាប់ **Transcribe**, **Translate**, **Read Screen OCR**, **Run All** និង **Auto Dub** ដោយកំណត់ម៉ោងចាប់ផ្តើម/បញ្ចប់តាមសំឡេងពិត (`HH:MM:SS,mmm`), ប្រើ **Auto Fit** (`Weak / Medium / Strong`) និងបែងចែកសំឡេងប្រុស/ស្រីស្វ័យប្រវត្តិ។
   - **5-Pass SRT QC ភ្ជាប់ស្រាប់ក្នុងកម្មវិធី**: ផ្ទៀងផ្ទាត់អក្សររត់ ជួសជុល Markdown កាត់ SFX `[music]` ការពារអក្សរបរទេសលាយឡំ លុបជួរនិយាយដដែលៗ និងជួសជុលជើងអក្សរខ្មែរ (`coeng`) ដោយស្វ័យប្រវត្តិ មិនត្រូវការ Python ខាងក្រៅឡើយ។
   - **Auto Sync End ស្វ័យប្រវត្តិ**: តម្រឹមចុង Subtitle និងសំឡេងបញ្ចូលដោយរលូនគ្មានចន្លោះកាត់ដាច់ និងការពារការជាន់ម៉ោង 100%។

2. **REIYO RouterPool ភ្ជាប់ផ្ទាល់ក្នុងកម្មវិធី**
   - ប្រព័ន្ធបង្វិលគណនី Google Gemini Web ស្វ័យប្រវត្តិពេលជាប់ Quota (មិនត្រូវការ API Key) ជាមួយផ្ទាំងស្ទាយដើមស្អាត រហ័ស និងបង្ហាញស្ថានភាព Engine, Pool Health, Credits Left និងការជូនដំណឹងពេល Gmail ជិតអស់កូតា។

3. **សំឡេង AI ខ្មែរ Piseth & Sreymom + Auto Fit ធម្មជាតិ**
   - សំឡេងប្រុស **ពិសិដ្ឋ (Piseth)** និងសំឡេងស្រី **ស្រីមុំ (Sreymom)** រក្សាទឹកដមដើម 100% ជាមួយវចនានុក្រមពាក្យបញ្ចេញសំឡេងខ្មែរជាង **34,000+ ពាក្យ**។
   - **Auto Fit (`Weak` / `Medium` / `Strong`)**: ខ្ចីចន្លោះស្ងាត់មុនជួរបន្ទាប់ដើម្បីកុំឱ្យសំឡេងនិយាយលឿនពេក និងមិនកាត់ពាក្យចុងប្រយោគ។
   - **Isolate Voice**: ញែកសំឡេងដើមចេញដោយរក្សាភ្លេង និង SFX យ៉ាងច្បាស់ស្អាត (គាំទ្រ Offline UVR-MDX-HQ3, Demucs និង Fast DSP)។

4. **Final Export ទាំង Online & Offline (Hybrid CPU + GPU) & របារទំព័រ Folder ទំនើប**
   - **Final Export (Hybrid CPU + GPU)**: ដំណើរការក្នុងម៉ាស៊ីន 100% ទាំងមាន និងគ្មានអ៊ីនធឺណិត ប្រើ CPU + NVIDIA/Intel/AMD GPU ព្រមគ្នា និងប្តូរទៅ CPU ស្វ័យប្រវត្តិពេល GPU មិនគាំទ្រ។
   - **Sidebar ធំទូលាយ & របារទំព័រខាងក្រោមរាង Folder**: គាំទ្រគម្រោងធំ 125+ ទំព័រយ៉ាងរលូន អាចអូសតម្រៀប ចុចពីរដងប្តូរឈ្មោះ ចម្លងទំព័រ និង **Apply Pages** ក្នុងមួយចុច។

5. **5 Workspace Themes ទំនើប ឡូហ្គោដើមផ្លូវការ និងការអាប់ដេតស្វ័យប្រវត្តិ**
   - មាន **5 Theme ប្រណីត** (`Studio Indigo`, `Deep Ocean`, `Emerald Mastering`, `Cinema Gold`, `Velvet Crimson`) អនុវត្តទូទាំង Workspace ទាំង Light និង Dark Mode, Topbar ស្អាតវិជ្ជាជីវៈ និងរក្សាឡូហ្គោដើមផ្លូវការ។
   - អាប់ដេតក្នុងកម្មវិធីតាម **Settings -> About -> Check for Updates**។
   - ទំនាក់ទំនង Admin ដើម្បីសុំ Activation Key (`RYO1` / `RYR1`) ឬជំនួយបច្ចេកទេស៖ Telegram **`@reiyoxx9698`**។
