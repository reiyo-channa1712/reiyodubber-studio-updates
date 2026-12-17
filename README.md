# ReiyoDubber Studio PRO (`v1.4.0`)

**All-in-One Windows AI Movie Dubbing, Lip-Sync Subtitling, Vocal Isolation & Video Production Studio.**
Translate • Transcribe • Dub • Render

[![Latest Release](https://img.shields.io/github/v/release/reiyo-channa1712/reiyodubber-studio-updates?style=for-the-badge&color=10b981&label=Latest%20Version)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0ea5e9?style=for-the-badge&logo=windows)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![All-in-One](https://img.shields.io/badge/All--in--One-FFmpeg%20%2B%20AI%20Engine%20Included-6366f1?style=for-the-badge)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)

---

## Download Latest Installer

**[Download ReiyoDubber Studio Setup v1.4.0 (Latest Release)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)**

> **100% All-in-One Installer:** FFmpeg, FFprobe, Offline Neural Vocal Isolation (`UVR-MDX-NET ONNX`), Embedded Local Backend Server, authentic Khmer Neural TTS Engine (`Piseth` Male & `Sreymom` Female), and **VoxCPM2** Neural Voice Engine are bundled directly inside the installer — **no manual Node.js, Python, or FFmpeg setup required.**

---

## What's New in `v1.4.0 PRO`

- **Cinema Intro, Outro, Sponsor Video (Green-Screen Chroma Key) & Movie Hook Cut Studio:**
  - **Dedicated Sponsor Ad & Green-Screen Video Slot:** Upload any normal MP4/WebM/MOV sponsor clip or Green-Screen chroma-key advertisement directly inside Intro & Outro Studio.
  - **Exact Minute:Second Placement & Sponsor Trim:** Set the exact `Min : Sec` timestamp inside your movie (`0:15`, `0:30`, `1:00`, `2:00`, `3:00`, `5:00`, or custom), trim the sponsor start/end, adjust Sponsor Audio Volume (`0% - 150%`), and choose between **Green-Screen Chroma Key Overlay** (live real-time canvas chroma-key preview + FFmpeg broadcast `chromakey` transparency removal with customizable Key Color, Similarity, Blend, Scale, and Position) or **Full Mid-Roll Insert Cut**.
  - **Movie Hook Highlight Cut & Main Movie Trim:** Cut an exciting teaser scene (`Min : Sec` Start -> End) from your movie to automatically prepend at `00:00` before Intro with smooth cinema transitions and optional Hook Teaser Badge, plus non-destructive **Main Movie Head/Tail Trim**.
- **Precision Multi-Cue VAD Transcribe Timestamp Alignment:**
  - Upgraded FFmpeg WAV energy snapping (`snapSegmentsToWavBounds`) with 3-frame moving-window RMS smoothing, multi-cue continuous speech span anchoring, and internal silence-valley boundary locking so every transcribed dialogue cue locks tightly to real spoken audio boundaries with zero drift.
- **Khmer-Safe Template Typography, 1:1 Export Parity & GPU-Smooth Animations:**
  - Eliminated Khmer subscript/vowel detachment and vertical clipping across all 80+ CapCut / Premiere Pro templates, tickers, and subtitles in both Live Video Preview and Final FFmpeg Export (`0px` Khmer ligature protection, `>= 1.42` Khmer line-height, automatic `'Kantumruy Pro', 'Noto Sans Khmer'` fallback).
  - Upgraded `.anim-typewriter` to GPU-composited `clip-path` and added hardware-accelerated compositing across all text animations and transitions for zero stutter or layout jump.
- **Flush Subtitle Studio Header & Equal-Width Timeline Action Row:**
  - Removed the floating outer box around the **Subtitle Studio** header so it aligns flush on the exact same `44px` top row as the **Video Preview** bar with full-width clean spacing.
  - Locked **Sync END**, **Auto Fit**, **Ducking**, **Read Screen**, and **Auto Dub** to the exact same compact button width (`116px`) alongside equal-width `320px` **Zoom Track** & **Reverb** controls (with zero-overflow Room Preset dropdown & settings gear) and a `196px` **Translate Language** selector.
- **Executive Gemini Web RouterPool with Per-Gmail Token & Credit Quota Alerts:**
  - Tracks daily **Token & Credit usage** per signed-in Google account (`Free`, `Pro`, and `Ultra` tiers) with a live progress meter inside each Gmail card and automatic **Near-Limit / Limit-Reached Alert Banners** when any account reaches 80%+ usage or rate limits.
  - Streamlined executive toolbar with landscape gently-curved buttons (`7px-8px` radius), **default-closed Add Gmail panel** (opens only when clicked), and **persistent Hide Pool memory** across reopening the Router.
  - Supports **Gemini 1.0 through Gemini 4** models using Google Account Sign-In directly (no API keys required).
- **Zero-Crash FFmpeg Audio Extraction Engine (`-22 Invalid argument` Fixed):**
  - 3-tier fault-tolerant FFmpeg audio extractor (`-err_detect ignore_err -fflags +genpts+discardcorrupt`, pre-resampled filter ordering, filter-free fallback, and WAV header recovery) so real-world MP4, MKV, MOV, and WebM files never fail with `-22`.
- **Gemini Master Prompt Across Transcribe, Read Screen, Run All & Auto Dub:**
  - Deep audio + visual scene transcription captures every short dialogue line, classifies Male / Female voices from audible speech timbre, delivers drama-grade Khmer localization with proper honorifics and zero CJK leftovers, and cleanly separates Read-Screen OCR from spoken dialogue.
  - **Auto Dub Pipeline:** Runs **Transcribe -> Translate -> Isolate Voice (50% BGM Volume) -> Piseth & Sreymom Neural Dubbing -> AI Auto Lip-Sync** aligned to your video.
- **Auto Fit Strength Control (`Weak` / `Medium` / `Strong`) & Broadcast Pro AI Auto-Fit Lip-Sync Studio:**
  - Right-click the **Auto Fit** button left of **Ducking** on Timeline Row 2 to pick **Weak**, **Medium**, or **Strong** for both **Transcribe** phrasing cadence and **Generate Dub** speaking speed / timestamp lock.
  - Redesigned **AI Auto-Fit Lip-Sync Studio** in a crisp Broadcast DAW Inspector style featuring architectural left-accent telemetry cards, per-cue **Cadence Meter Bars** (`1.0x - 2.0x`), 16-line fast Gemini batching, live batch progress bar, and instant **Cancel** support.
- **Upgraded Pro Studio Audio Mixer Mastering Console:**
  - Added **1-Click Studio Mixing Presets** (`Movie Dub Pro`, `Recap / Narrator`, `Cinema Action`, `0 dB Studio Flat`), **precision dB readouts (`+3 dB` to `-inf dB`)** with dB fader scales and double-click unity snap, segmented LED-style **Live Broadcast VU Peak Meter**, 5 zero-noise **Broadcast Voice Clarity EQ** profiles, **Sidechain BGM Ducking**, and **-14 LUFS Loudness Normalization**.
- **Google Gemini Web / Antigravity Dark Mode, Crisp Light Mode & Unified UI Polish:**
  - Neutral charcoal Dark Theme (`#131314` / `#1e1f20` / `#282a2c`) + Porcelain Light Mode at **90% Chrome scale**.
  - **1:1 Square Cover Window Controls** (`30px x 30px`, `8px` radius), sleek `34px x 34px` rounded-square Topbar action buttons, and **unified crisp Red Close (`X`) buttons** across every window, modal, drawer, and toast.
  - **Zero-Curve `9:16` Default Video Display** with full aspect ratio switching (`9:16`, `16:9`, `1:1`, `4:5`, `3:4`, `4:3`, `21:9`, `2.35:1`, `Original`), full **Blue Male Default** and **Pink Female Default** selectors, **Emerald Green T1 active track**, solid **Broadcast Channel Strip** track badges, **Multi-Layer Logo / Text / Blur** stability, and fixed-size **VoxCPM2** Settings integration.

---

## System Requirements

| Component | Minimum (`Core i5 Smooth` Mode) | Recommended (`Pro` / `Ultra FX`) |
| :--- | :--- | :--- |
| **OS** | Windows 10 / 11 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | Intel Core i5 (6th Gen+) / AMD Ryzen 5 | Intel Core i5/i7 (8th Gen+) / AMD Ryzen 5/7 |
| **RAM** | 8 GB RAM | 16 GB RAM |
| **GPU** | Intel HD / UHD / Iris Xe (`h264_qsv`) | NVIDIA GTX/RTX (`nvenc`), AMD (`amf`), or Intel QSV |
| **Storage** | 2 GB free disk space | 5 GB+ SSD free space |
| **Browser** | Google Chrome or Microsoft Edge *(for Gemini Web Sign-In)* | Google Chrome or Microsoft Edge |

*During installation, the Setup Wizard automatically scans your PC's CPU, RAM, and GPU and configures Performance Mode (`Balanced Smooth`, `Ultra FX`, or `Eco Mode`) so Windows stays fast and responsive even during 1080p/4K exports.*

---

## Step-by-Step Installation Guide

### Step 1: Download & Run Setup
1. Open the **[Latest Release Page](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)** and download **`ReiyoDubber.Studio.Setup.1.4.0.exe`** (or extract **`ReiyoDubber-Studio-v1.4.0-Setup.zip`** and run **`ReiyoDubber Studio Setup 1.4.0.exe`**).
2. Double-click the installer to start the Setup Wizard.
   - *If Windows Defender SmartScreen appears:* click **More info** -> **Run anyway**.
3. Follow the wizard (**Hardware Scan -> Install Folder -> Finish**).
4. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Step 2: Activate Your License Key
1. Paste your official **Activation Key** (`1-Day Test`, `7-Day Trial`, `Monthly`, or `Lifetime`).
2. Switch **English / ភាសាខ្មែរ (Khmer)** and **Light / Dark Mode** directly from the top-right circle buttons on the activation screen.

### Step 3: Sign In to REIYO RouterPool *(Zero API Keys Required)*
1. Click **RouterPool** in the top bar (or open **Settings -> Transcribe Setting**).
2. Click **Add** in the **Gemini Web Pool** sidebar and choose **Continue with Google** (supports **Free**, **Pro**, and **Ultra** Gmail accounts).
3. Sign in inside the Chrome/Edge window that opens. Your session syncs automatically to **Ready**, tracks live daily **Credits & Token Quota**, and alerts you if any Gmail nears its daily limit.

---

## Complete Studio Workflow Guide

### 1. Load & Organize Multiple Videos
- **Single Video / Audio:** Click **Load Media** in **Workspace Tools** or drag & drop directly onto the stage.
- **Multiple Episodes / Folder:** Click **Upload Folder** to open each episode as its own bottom taskbar sheet tab (navigate cleanly with **`<`** on the left and **`>`** on the far right), or choose **Merge** to combine clips cleanly with exact timestamp normalization.
- **True Multi-Page Multitasking:** While Page 1 runs **Isolate Voice**, **Transcribe**, or **Generate Dub**, switch to Page 2 to edit `.srt` cues, style overlays, or prepare another episode with zero interference — or run **Isolate Voice**, **Generate Dub**, and **AI Auto Lip-Sync** concurrently on the same page.

### 2. One-Click Automation Pipelines & Auto Fit Control
Right-click **Auto Dub** in the **Timeline Editor** to select your batch workflow:

| Pipeline Mode | What It Runs Automatically |
| :--- | :--- |
| **Run All** | Runs **Transcribe -> Translate** sequentially across every loaded video page with accurate timestamps and Male / Female detection. |
| **Auto Dub** | Runs the full production pipeline across every page: **Transcribe -> Translate -> Isolate Voice (50% BGM Volume) -> Generate AI Dub (Piseth & Sreymom) -> AI Auto Lip-Sync** -> optional **Auto-Save MP4** straight into your chosen folder. |

Right-click **Auto Fit** (left of **Ducking** in Timeline Row 2) to tune phrasing & dubbing speed:

| Auto Fit Strength | Cadence & Speed Range | Best For |
| :--- | :--- | :--- |
| **Weak** | `1.00x - 1.18x` (Lip-Sync `1.35x`) | Full expressive dialogue with minimal condensation and relaxed natural pacing. |
| **Medium** *(Default)* | `1.00x - 1.35x` (Lip-Sync `1.25x`) | Balanced drama localization with natural voice cadence and clean timestamp fit. |
| **Strong** | `1.00x - 1.60x` (Lip-Sync `1.15x`) | Fast-paced dialogue, shorts, and tight scenes requiring strict timestamp lock. |

### 3. Khmer Neural AI Voice Dubbing (`Piseth`, `Sreymom` & `VoxCPM2`)
- **Official Khmer Neural Voices:** Maps Male lines to **Piseth** (`km-KH-PisethNeural`) and Female lines to **Sreymom** (`km-KH-SreymomNeural`) with expressive per-cue emotion direction, accurate speaking-rate sync, and **AI Auto Lip-Sync**.
- **VoxCPM2 Neural Engine (`Settings -> VoxCPM2 Voice`):** Upload Male/Female voice samples or a full Voice folder, toggle VoxCPM2 ON/OFF cleanly without resizing the Settings window, and choose Local CPU (Core i5 Safe 1-3 Threads) or Remote GPU execution.
- **Scrollable Parallel Threads (`1T - 12T`):** Open **Settings -> AI Voice** and scroll or click on **AI Voice Parallel Threads** (`1T, 2T, 3T, 4T, 6T, 8T, 10T, 12T`).
  - *Recommended:* **`4T-6T`** on Core i5 PCs, **`8T-12T`** on multi-core CPUs.
- **Pro Studio Audio Mixer & Broadcast EQ:** Open **Audio Mixer** for 1-click mixing presets, vertical channel faders with precision dB scales, Solo/Mute per bus, 5 Broadcast Voice Clarity EQ profiles, Sidechain BGM Ducking, and `-14 LUFS` loudness mastering.

### 4. Offline Neural Vocal Isolation (`Isolate Voice`)
- Removes original spoken vocals cleanly while preserving background music and sound effects using local ONNX neural separation (`UVR-MDX-NET`).
- **Right-click Isolate Voice** to select stem output: **Music + SFX (No Vocals)**, **SFX Only**, **Music Only (BGM)**, or **Vocals Only**.

### 5. Templates, Badge Tickers, Freestyle Text, Karaoke, Crop & Watermark
- **80 CapCut & Premiere Templates + Custom Badge Ticker Designer:** 60fps native FFmpeg endless scrolling (`Scroll Left`, `Scroll Right`, `Scroll Up`) with clean Khmer vowel rendering, **Keep Text** / **Keep Size** toggles, and **My Templates** saving.
- **Freestyle Per-Word Styling & Multi-Layer Editing:** Select any word or sentence to style color, font, bold, or italic independently, and add/edit multiple Logos, Text layers, and Blur boxes with reliable layer locking.
- **Word-Pop Karaoke Subtitles, Cinema Intro & Outro Packs, 8-Handle Interactive Video Crop & Top-Right Logo Watermark Toggle.**

### 6. Fast GPU-Accelerated Export & Native `.reiyo` Projects
1. Click **Final Render & Export** and pick a 1-click profile (**YouTube 1080p**, **4K UHD Master**, **TikTok / Reels 60fps**, **1:1 Native Master**, **Core i5 Turbo 720p**, or **MP3 320k Audio**).
2. Choose **Current Page**, **Separate Files**, or **Merge Into 1 Movie** with automatic **Intel QSV / NVIDIA NVENC / AMD AMF** GPU acceleration and live **0%-100%** progress, FPS, and ETA.
3. Press **`Ctrl+S`** anytime to save full multi-page `.reiyo` project files with the official ReiyoDubber Studio icon.

---

## How to Update Inside the App (No Uninstall Needed)

1. Open **Settings -> About**.
2. Click **Check for Updates**.
3. Review the latest version number and **"What's New"** release notes.
4. Click **Download & Update** — live **0%-100%** progress + automatic **SHA-256 verification** -> in-place upgrade splash -> automatic restart directly into the new version.
5. **Your Data Stays Safe:** Activation Keys, signed-in Google RouterPool accounts, saved **My Templates**, pronunciation rules, and preferences are preserved.

---

## Support & Official Contact

- **Official Developer & Admin:** Reiyo (`@reiyoxx9698`)
- **Latest Releases & Downloads:** [github.com/reiyo-channa1712/reiyodubber-studio-updates/releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases)
- **In-App Support:** Open **Settings -> Contact & Support** inside ReiyoDubber Studio for direct Telegram support and 1-click PC diagnostic reports.

---

*© ReiyoDubber Studio PRO — Engineered for creators & professional Khmer movie dubbing studios.*
