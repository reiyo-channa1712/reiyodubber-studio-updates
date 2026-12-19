# ReiyoDubber Studio v1.4.0 PRO

**All-in-One Desktop AI Video Localization, Transcription, Khmer & Multilingual Voice Dubbing, Subtitle Design, and Cinema Rendering Studio for Windows.**

Translate. Transcribe. Dub. Style. Render.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
   - [Direct Gemini Web AI Pipeline & 5-Pass SRT QC](#1-direct-gemini-web-ai-pipeline--5-pass-srt-qc)
   - [Multi-Account Gemini Web Router Console](#2-multi-account-gemini-web-router-console)
   - [Khmer & Multilingual AI Voice Dubbing](#3-khmer--multilingual-ai-voice-dubbing)
   - [Subtitle Studio & Multi-Track Timeline Editor](#4-subtitle-studio--multi-track-timeline-editor)
   - [Ultra Key Greenscreen, Effects & Cinema Studio](#5-ultra-key-greenscreen-effects--cinema-studio)
   - [Multi-Page Batch Workflow & Workspace Tools](#6-multi-page-batch-workflow--workspace-tools)
   - [Themes, Visual Personalization & Security](#7-themes-visual-personalization--security)
3. [Quick Start Workflow](#quick-start-workflow)
4. [Installation & Automatic Updates](#installation--automatic-updates)
5. [System Requirements](#system-requirements)
6. [Keyboard Shortcuts](#keyboard-shortcuts)
7. [Activation, Licensing & Support](#activation-licensing--support)
8. [Khmer Documentation (ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)](#khmer-documentation-ឯកសារណែនាំពេញលេញជាភាសាខ្មែរ)

---

## Overview

**ReiyoDubber Studio** is a native Windows desktop application built for movie recap creators, drama localizers, anime editors, documentary producers, and content studios. It combines direct Gemini Web multimodal transcription and translation, a built-in multi-account failover router, authentic Khmer neural voices (**Piseth** and **Sreymom**), custom voice cloning (**VoxCPM2**), broadcast audio mixing, Ultra Key greenscreen compositing, a CapCut/Premiere-grade multi-track timeline, and 1:1 hardware-accelerated FFmpeg rendering inside one unified workspace.

---

## Key Features

### 1. Direct Gemini Web AI Pipeline & 5-Pass SRT QC
- **1:1 Direct Gemini Web Master Pipeline**: Powers **Transcribe**, **Translate**, **Read Screen OCR**, **Run All**, and **Auto Dub** with zero-reencode MP4 upload, synchronized `HH:MM:SS,mmm` timestamps, and audio-primary speaker gender detection (`Male` / `Female`).
- **Bundled 5-Pass Deterministic SRT QC v2.0 (`SKILL.md` + `validate_srt.py --dub-mode --fix`)**: Every transcription, translation, and Read Screen output passes upgraded 5-Pass + Dubbing quality control with automatic repair:
  1. Structure, non-empty cue validation, and automatic bracketed SFX/song stripping (`[music]`, `(laughs)`, `[applause]`)
  2. Monotonic timestamp ordering, dub-mode 1-speaker-per-cue enforcement, `>= 80ms` speaker-turn gap checks, overlap cleanup, and readable duration bounds (`0.4s - 7.0s`)
  3. Markdown stripping, TTS-friendly punctuation/number rules, and prohibited untranslated foreign-script leak detection (CJK, Kana, Hangul, Thai, Lao, Vietnamese, Myanmar/Burmese, Cyrillic, Arabic, Devanagari)
  4. Unicode NFC normalization, zero-width space (`U+200B`) spam removal, and Khmer `coeng` (`U+17D2`) / vowel-before-coeng integrity auto-repair
  5. Khmer Lip-Sync pacing guardrails (`<= 52` Khmer chars/line, `<= 18-22` CPS), Cast & Register consistency, anti-hallucination repetition-loop detection, and early-stop video coverage verification
- **Automatic Sync End Across All 5 Subtitle Flows**: **Transcribe**, **Read Screen**, **Import SRT**, **Run All**, and **Auto Dub** automatically synchronize subtitle cue endings to adjacent cue boundaries and loaded video duration — plus one-click manual **Sync End** on the timeline to align cues, logos, text layers, and blur boxes cleanly.
- **Live QC Inspector Badge in Subtitle Studio**: Displays a live `QC PASS` or `QC Issues` pill directly above the cue table. Click to inspect every flagged cue, jump directly to its timestamp, or resolve issues in one click with **Auto-Fix All**.
- **Read Screen Studio (OCR)**: Dedicated burned-in subtitle scanner synchronized with your workspace video, featuring a visual Subtitle Focus ROI crop, preserved stereo audio, and automatic burned-in subtitle blur cover across single or multiple pages.

### 2. Multi-Account Gemini Web Router Console
- **Executive Neural Command Console**: Built-in multi-account Gemini Web routing and automatic quota-failover engine — works with Free, Pro, and Ultra Google accounts with no API key required.
- **Live 4-Tile Telemetry Strip**: Real-time monitoring of **Engine Status**, **Pool Health**, combined **Credits Left**, and average **Speed / Served Requests**.
- **Per-Gmail Token & Credit Tracking**: Individual daily token and credit progress bars with automatic **Near-Limit** and **Limit-Reached** alert banners and one-click backup account sign-in.
- **36 Live Router Visual Themes & 36 Animated Middle Core Icons**: Dedicated **Theme (36)** and **Core (36)** visual gallery pickers with category filters (`Cyber`, `Luxe`, `Cinema`, `Nature`, `Culture`), live animated SVG previews, and a one-click **Shuffle** button.
- **Persistent Workspace Controls**: Default-closed `+ Add Gmail` drawer, persistent `Hide Pool` state, one-click session verification, and expandable telemetry log console with one-click log copy.

### 3. Khmer & Multilingual AI Voice Dubbing
- **Piseth & Sreymom Original Neural Voices**: Authentic Khmer male (`Piseth`) and female (`Sreymom`) studio voices preserving original vocal tone and natural cadence.
- **34,177-Word Khmer Pronunciation Engine**: Built-in phonetic dictionary and custom pronunciation rule manager for accurate reading of complex Khmer clusters, Pali-Sanskrit terms, numbers, time expressions, and movie dialogue.
- **VoxCPM2 Voice Cloning**: Optional local CPU or remote GPU voice cloning with strict Male/Female profile routing that seamlessly integrates with Default Male and Default Female selectors.
- **Auto Dub + AI Auto LipSync & Auto Fit**: One-click **Auto Dub** now automatically runs **AI Auto LipSync** before voice synthesis to condense fast Khmer lines (`Weak`, `Medium`, `Strong` presets), isolates original vocals at 50% BGM/SFX mix, synthesizes Piseth/Sreymom voices, resolves overlaps, and runs **Sync End** so dubbed audio and captions lock cleanly to original character timing without errors.
- **Pro Studio Audio Mixer**: Dedicated bus volume controls (`V1` Original Media, `A1` AI Dub, `BGM` Music/SFX), live VU metering, broadcast loudness normalization (`LUFS`), studio reverb presets (`Studio Room`, `Cinema Hall`, `Vocal Plate`, `Ambient Stage`), and automatic BGM ducking.
- **Neural Vocal Isolation (MDX / Demucs / Fast DSP)**: Remove spoken vocals cleanly while keeping original sound effects (SFX) and background music (`Music+SFX`, `SFX Only`, `Music Only`, `Vocals Only`), backed by corrupt-AAC safe media decoding.

### 4. Subtitle Studio & Multi-Track Timeline Editor
- **8-Track Professional Timeline**:
  - `V1`: Main video and original audio (with multi-clip split, trim, and lossless merge)
  - `T1`: Subtitle cue track
  - `A1`: AI dubbed audio clips and imported custom voice clips (real decoded PCM waveforms, emerald tint for imported voice clips)
  - `BGM`: Background music or isolated SFX/instrumental stem
  - `TXT`: Free-style text overlays and animated templates
  - `LGO`: Brand logos, imported images, and greenscreen sponsor overlays
  - `FX`: Color grading and video filters
  - `BLR`: Privacy blur and burned-in subtitle cover boxes
- **Modern Subtitle Studio**:
  - Word-synced karaoke highlighting and smooth subtitle transitions
  - Rich badge presets, Khmer & Latin font library, custom stroke/shadow/background styling, and per-word font/color editing
  - Inline cue editing, timing nudge (`-0.2s` / `+0.2s`), overlap repair, ripple delete, loop audition, and export to `.srt`, `.vtt`, and bilingual `.ass`
- **Timeline Precision Controls**: Zoom slider, snap-to-grid, razor/cut tool, delete tool, sync-end alignment, and track lock/visibility toggles.

### 5. Ultra Key Greenscreen, Effects & Cinema Studio
- **Upgraded Ultra Key Greenscreen**: Dual-stage green/blue hue dominance cutout with spill suppression, edge smoothness, shadow cleanup, live eyedropper color picker, backdrop replacement (`Alpha`, `Solid Color`, `Blur BG`, `Photo`), instant paused first-frame rendering, and dedicated **`+ Upload Greenscreen Video / Image`** workflow.
- **16 Overlay Animations & Timed In/Out Controls**: `Static`, `Slide Up`, `Slide Down`, `Slide Left`, `Slide Right`, `Fade In`, `Pop In`, `Bounce In`, `Zoom In`, `Zoom Out`, `Swing`, `Pulse`, `Float`, `Shake`, `Glow Wave`, and `Spin` with exact `In / Out` second timing (`Full`, `Now+5s`, `Now+10s`, `Now+15s`, or custom seconds) rendered 1:1 in preview and export.
- **Channel Brand Packs**: Save and apply complete channel grading, aspect framing, and subtitle style kits in one click (includes `Cinema Recap Pro`, `Viral Reels 9:16`, and `Clean Documentary` starter packs plus unlimited custom packs).
- **Smart 16:9 to 9:16 Auto-Reframe**: One-click conversion of widescreen footage into centered vertical `9:16` TikTok / Reels / Shorts framing.
- **Cinema Intro, Outro, Sponsor & Recap Hook Builder**:
  - **One-Click Movie Recap Hook Builder**: Capture dramatic `5s`, `6s`, or `8s` opening hooks directly from the timeline playhead with `film-flash` transition into your Intro.
  - Built-in animated cinema Intro/Outro templates, custom video/audio upload, and timed greenscreen sponsor insertion.
- **Video Grading & Burned-In Subtitle Auto-Cover**: Color adjustments (brightness, contrast, saturation, hue), playback speed, zoom, mirror, cinema LUT effects, and one-click AI scan to cover hardcoded foreign subtitles with frosted blur boxes.

### 6. Multi-Page Batch Workflow & Workspace Tools
- **12-Tile Workspace Tools Deck**: `Load Media`, `Load BGM`, `Load Voice`, `Load Image`, `Upload Folder`, `Mute Voice`, `Isolate Voice`, `Import SRT`, `Export SRT`, `Intro & Outro`, `Transcribe`, and `Generate`.
- **Multi-Video Import (Separate or Turbo Merge)**: Import multiple videos as independent ticket-style pages or merge them seamlessly onto a single timeline with accurate duration probing.
- **Independent Background Processing**: Run Transcribe, Isolate Voice, Generate Dub, and LipSync cleanly per page without interfering with other pages.
- **Apply Pages Bulk Sync**: Propagate logos, greenscreen overlays, blur boxes, video effects, subtitle styles, and cinema intro/outro packages across all video pages in one click.
- **Project Persistence & Safety**: Save/open `.reiyo` project bundles, automatic session recovery backup, and unsaved-work confirmation on Reset Workspace or App Close.

### 7. Themes, Visual Personalization & Security
- **Light Glass & Carbon Obsidian Dark Mode**: High-contrast studio themes crafted for long editing sessions, paired with an App View Scale selector (100% crisp default).
- **21 Top Taskbar Live Animated Themes**: Includes **Christmas 25 Dec Cinema Celebration** (with live countdown and automatic December 25 bilingual wish), **New Year 2027 Fireworks Countdown**, **Chinese New Year 2027 (Feb 6)**, **Angkor Wat Anime Sunrise**, plus modern live themes (`Sapphire Aurora Wave`, `Emerald Matrix Pulse`, `Crimson Cinema Velvet`, `Solar Eclipse Gold`, `Violet Cosmic Nebula`, `Khmer Jade Naga`, `Rose Gold Atelier`, `Titanium Obsidian Pro`, and more).
- **24 Studio Accent Color Combos & 27 Brand Icons**: Synchronized live across the Topbar, 3D Studio Visa Card, and RouterPool window.
- **Hardware-Bound Security & Lock Key**: Studio Visa Pass (`RYO1`), separate RouterPool license (`RYR1`), optional Studio Lock Password to lock the workspace on demand, and JSON settings backup/restore.

---

## Quick Start Workflow

1. **Load Video**: Click **Load Media** (or **Upload Folder**) in Workspace Tools. Choose **Separate Pages** for multi-episode batches or **Merge** for a single continuous timeline.
2. **Transcribe & Translate**: Click **Transcribe** (or **Read Screen** for burned-in subtitles, or **Auto Dub** for full automation). Review the live **QC PASS** badge in Subtitle Studio.
3. **Isolate Vocals**: Click **Isolate Voice** to strip original dialogue while preserving movie SFX and background music cleanly.
4. **Dub AI Voices**: Verify Default Male (**Piseth**) / Default Female (**Sreymom**) or enable **VoxCPM2**, then click **Generate**. Use **AI LipSync** or **Auto Fit** for tight timing sync.
5. **Style & Composite**: Customize Khmer subtitle badges, add Logos / Images (**Load Image**), custom audio (**Load Voice**), **Ultra Key Greenscreen** sponsors with **Slide Up** & **In/Out** timing, **Channel Brand Packs**, and **Intro & Outro / Hook**.
6. **Final Render (Online & Offline · Hybrid CPU + GPU)**: Click **Final Render** to export crisp 1:1 MP4/MOV/WebM video (up to 60fps). Export runs 100% locally via bundled FFmpeg — works identically **with internet or completely offline** — with selectable **Hybrid CPU + GPU** (CPU filters + audio mixing combined with NVIDIA NVENC / Intel QSV / AMD AMF hardware video encoding and automatic safe CPU fallback), **GPU Hardware**, or **CPU Multi-Core** modes.

---

## Installation & Automatic Updates

### New Installation
1. Download `ReiyoDubber Studio Setup 1.4.0.exe` (or `ReiyoDubber-Studio-v1.4.0-Setup.zip`) from the **GitHub Releases** page.
2. Run the installer and follow the on-screen setup wizard.
3. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Updating an Existing Installation
1. Open **ReiyoDubber Studio**.
2. Go to **Settings -> About -> Check for Updates**.
3. Click **Download & Install Update** — the app downloads the latest release, runs the updater cleanly, and restarts into the new version automatically.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | 4-Core x64 Processor | 8-Core+ Intel / AMD Processor |
| **RAM** | 8 GB | 16 GB or higher |
| **GPU** | Integrated Graphics | NVIDIA NVENC / AMD AMF / Intel QSV GPU for faster rendering |
| **Storage** | 2 GB free disk space | 10 GB+ SSD free space for media & exports |
| **Network** | Optional (required only for online Gemini Web AI & Edge TTS; Final Export, timeline editing & local tools work 100% offline) | Broadband connection for AI Transcribe/Dub |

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
**ReiyoDubber Studio v1.4.0 PRO** គឺជាកម្មវិធីស្ទូឌីយោដ៏ទំនើប និងគ្រប់ជ្រុងជ្រោយសម្រាប់កុំព្យូទ័រ Windows ដែលបង្កើតឡើងសម្រាប់អ្នកធ្វើវីដេអូសង្ខេបរឿង អ្នកបកប្រែរឿងភាគ Anime និងស្ទូឌីយោផលិតវីដេអូ ដើម្បី **បកប្រែ ដកស្រង់អក្សរ បញ្ចូលសំឡេង AI ខ្មែរ រចនាអក្សររត់ កាត់ផ្ទៃបៃតង និងបញ្ចេញវីដេអូ 1:1** នៅក្នុងកម្មវិធីតែមួយ។

### មុខងារសំខាន់ៗទាំងអស់

1. **ប្រព័ន្ធ AI Transcribe, Translate, Read Screen & 5-Pass SRT QC v2.0 + Sync End**
   - ភ្ជាប់ផ្ទាល់ 1:1 ជាមួយ Gemini Web សម្រាប់ **Transcribe**, **Translate**, **Read Screen OCR**, **Run All** និង **Auto Dub** ដោយកំណត់ម៉ោង (`HH:MM:SS,mmm`) និងបែងចែកសំឡេងប្រុស/ស្រីយ៉ាងត្រឹមត្រូវ។
   - ភ្ជាប់មកជាមួយ **5-Pass SRT QC v2.0** (`SKILL.md` + `validate_srt.py --dub-mode --fix`) ពិនិត្យជាន់ម៉ោង, កាត់ SFX `[music]`, ការពារអក្សរបរទេស (រួមទាំងវៀតណាម និងមីយ៉ាន់ម៉ា), លុប ZWSP, ពិនិត្យល្បឿន Lip-Sync ខ្មែរ, ការពារ AI និយាយដដែលៗ និងជួសជុលជើងអក្សរខ្មែរ (`coeng`) ដោយស្វ័យប្រវត្តិ។
   - **Sync End ស្វ័យប្រវត្តិគ្រប់លំហូរទាំង 5**: ដំណើរការស្វ័យប្រវត្តិពេលចប់ **Transcribe**, **Read Screen**, **Import SRT**, **Run All** និង **Auto Dub** ឱ្យចុង Subtitle ត្រូវតាមរយៈពេលវីដេអូ 100%។
   - មានប៊ូតុង **QC PASS / Auto-Fix** នៅលើផ្ទាំង Subtitle Studio ដើម្បីចុចលោតទៅជួរមានបញ្ហា ឬកែស្វ័យប្រវត្តិដោយចុចតែម្តង។

2. **Gemini Web Router Console (បំបែកគណនីស្វ័យប្រវត្តិ គ្មាន API Key)**
   - រចនាថ្មីបែប Executive Pro មានផ្ទាំងតាមដាន 4 ប្រអប់ (`ENGINE`, `POOL HEALTH`, `CREDITS LEFT`, `SPEED`) និងការជូនដំណឹងពេលគណនី Gmail ណាមួយជិតអស់កូតា។
   - មាន **36 Themes ផ្ទៃក្រោយ** និង **36 រូបស្នូលកណ្តាលមានចលនា** រួមទាំងប៊ូតុង **Shuffle** ប្តូររចនាប័ទ្មដោយចៃដន្យ។

3. **សំឡេង AI ខ្មែរ Piseth & Sreymom + VoxCPM2 + Audio Mixer**
   - សំឡេងប្រុស **ពិសិដ្ឋ (Piseth)** និងសំឡេងស្រី **ស្រីមុំ (Sreymom)** រក្សាទឹកដមដើម 100% ភ្ជាប់ជាមួយឃ្លាំងពាក្យបញ្ចេញសំឡេងខ្មែរជាង **34,177 ពាក្យ**។
   - គាំទ្រ **VoxCPM2** សម្រាប់ Clone សំឡេងផ្ទាល់ខ្លួនដោយបែងចែកប្រុស/ស្រីយ៉ាងច្បាស់លាស់។
   - **Auto Dub ភ្ជាប់ជាមួយ AI Auto LipSync & Auto Fit**: បង្រួមប្រយោគខ្មែរដែលលឿនពេកដោយស្វ័យប្រវត្តិមុនបង្កើតសំឡេង (Weak/Medium/Strong) គ្មាន Error រួមជាមួយ **Pro Studio Audio Mixer** និង **Neural Vocal Isolation**។
   - **Final Export (ដំណើរការទាំងមាន និងគ្មានអ៊ីនធឺណិត · Hybrid CPU + GPU)**: ប្រើ FFmpeg ក្នុងម៉ាស៊ីន 100% អាច Export បានគ្រប់ពេលទាំង Online និង Offline ដោយប្រើ **Hybrid CPU + GPU** (CPU + NVIDIA/Intel/AMD GPU ព្រមគ្នា និងប្តូរទៅ CPU ស្វ័យប្រវត្តិពេល GPU មិនគាំទ្រ)។

4. **Ultra Key Greenscreen, Load Voice, Load Image & Cinema Studio**
   - **Greenscreen (Ultra Key)**: កាត់ផ្ទៃបៃតងវីដេអូ Sponsor និងរូបភាពបានស្អាតទាំងពេល Preview និង Export ជាមួយ Eyedropper និងប៊ូតុងបញ្ចូលវីដេអូផ្ទៃបៃតងដោយផ្ទាល់។
   - **Workspace Tools 12 ប៊ូតុង**: បន្ថែម **Load Voice** (ដាក់សំឡេងផ្ទាល់លើ Track `A1` មាន Waveform ពណ៌បៃតង) និង **Load Image** (ដាក់រូបភាពផ្ទាល់លើ Track `L1`)។
   - **16 ចលនា Overlay & ម៉ោង In/Out**: មានចលនា `Slide Up`, `Slide Down`, `Bounce In`, `Zoom`, `Pop`, `Swing` និងអាចកំណត់វិនាទីចូល-ចេញបានយ៉ាងច្បាស់លាស់។
   - **Channel Brand Packs, Smart 9:16 Auto-Reframe & Hook Builder**: រក្សាទុកស្ទាយឆានែលទុកប្រើម្តងចុច, ប្តូរវីដេអូ 16:9 ទៅ 9:16 ស្វ័យប្រវត្តិ និងកាត់ឈុត Hook 5s/6s/8s ពី Playhead ដាក់ដើមវីដេអូភ្លាមៗ។

5. **Themes មានចលនាលើ Topbar & ការអាប់ដេតស្វ័យប្រវត្តិ**
   - មាន **21 Topbar Live Animated Themes** (រួមទាំងឈុត Cinema បុណ្យណូអែល ២៥ ធ្នូ, ចូលឆ្នាំចិន 2027, រាប់ថយក្រោយកាំជ្រួច 2027, ប្រាសាទអង្គរវត្ត និង Themes ទំនើបថ្មីៗ), **24 ពណ៌ Accent** និង **27 ឡូហ្គោ**។
   - អាប់ដេតក្នុងកម្មវិធីបានភ្លាមៗតាមរយៈ **Settings -> About -> Check for Updates**។
   - ទំនាក់ទំនង Admin ដើម្បីសុំ Activation Key (`RYO1` / `RYR1`) ឬជំនួយបច្ចេកទេស៖ Telegram **`@reiyoxx9698`**។
