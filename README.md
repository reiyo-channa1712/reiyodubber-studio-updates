# ReiyoDubber Studio PRO (`v1.3.5`)

**All-in-One Windows AI Movie Dubbing, Lip-Sync Subtitling, Vocal Isolation & Video Production Studio.**
Translate • Transcribe • Dub • Render

[![Latest Release](https://img.shields.io/github/v/release/reiyo-channa1712/reiyodubber-studio-updates?style=for-the-badge&color=10b981&label=Latest%20Version)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0ea5e9?style=for-the-badge&logo=windows)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![All-in-One](https://img.shields.io/badge/All--in--One-FFmpeg%20%2B%20AI%20Engine%20Included-6366f1?style=for-the-badge)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)

---

## Download Latest Installer

**[Download ReiyoDubber Studio Setup v1.3.5 (Latest Release)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)**

> **100% All-in-One Installer:** FFmpeg, FFprobe, Offline Neural Vocal Isolation (`UVR-MDX-NET ONNX`), Embedded Local Backend Server, Khmer Neural TTS Engine (`Piseth` & `Sreymom`), and VoxCPM Voice Cloning support are bundled directly inside the installer — **no manual Node.js, Python, or FFmpeg setup required.**

---

## What's New in `v1.3.5 PRO`

- **CapCut & Adobe Premiere Pro 1:1 Subtitle Layout & Export Engine:**
  - Live Video Display preview and exported MP4 now share the **exact same balanced Canvas font-metric line-wrapping engine** (`subtitleLayout`), guaranteeing identical row counts, identical word breaks, and identical alignment across every aspect ratio (`9:16`, `16:9`, `1:1`, `4:5`, `21:9`) and resolution (`720p`, `1080p`, `4K`).
  - **Zero Out-of-Row / Zero Clipped Text:** Symmetrical multi-line balancing eliminates ugly 1-word orphans, fixes Khmer vowel/coeng clipping, prevents any word from overflowing out of its row or box, and removes horizontal jitter on Karaoke Pill highlights.
  - Exact overlay bounding-box measurement guarantees tall multi-line subtitles, thick strokes, shadows, and Karaoke Pop bounces are never cut off during FFmpeg compositing.
- **80 CapCut & Adobe Premiere Pro Templates + Custom Broadcast Badge Ticker Designer:**
  - Includes **12 Broadcast Badge Ticker templates** (customizable pinned left badge + pill/bar container + native 60fps silky-smooth scrolling text) + save/reuse your own presets in **My Templates**.
- **CapCut / Premiere Freestyle Per-Word Color & Font Styling:**
  - Highlight any specific word or phrase inside the Text Content box to customize **only that selection's** color, font family, bold, or italic — rendered 1:1 in preview and exported MP4.
- **Silky-Smooth Khmer & English Word-Pop Karaoke Subtitles:**
  - Upgraded Khmer word segmentation (`Intl.Segmenter`) with spring-animated **Karaoke Pop**, **Karaoke Gold**, and **Karaoke Pill** modes synced 1:1 between preview and export.
- **True Multi-Page Job Isolation + Concurrent Same-Page Multitasking:**
  - Page 1 and Page 2 run independently; run **Isolate Voice**, **Generate Dub**, and **AI Auto Lip-Sync** concurrently on the same page.
- **Fixed Multi-Video Merge Duration Sync:**
  - Eliminated timestamp/timebase drift when uploading and merging multiple videos so timecodes always match true duration.
- **Hardened Bulletproof Auto-Restart Updater & Auto-Synced Installer Branding:**
  - Cleanly closes all background processes, shows a live dark-glass upgrade progress splash (`Step 1/3` → `Step 2/3 (Xs)` → `Step 3/3`), automatically reopens the upgraded version, and reuses cached verified installers.
  - Installer header banner, installer sidebar, uninstaller sidebar, and setup wizard pages stay 100% synced with the active release version automatically.
- **Flexible License Tiers:** Supports **1-Day Test (24H)**, **7-Day Trial**, **Monthly**, and **Lifetime** activation keys.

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

*During installation, the Setup Wizard automatically scans your PC's CPU, RAM, and GPU and configures Performance Mode (`Core i5 Smooth`, `Ultra FX`, or `Eco Mode`) so Windows stays fast and responsive even during 1080p/4K exports.*

---

## Step-by-Step Installation Guide

### Step 1: Download & Run Setup
1. Open the **[Latest Release Page](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)** and download **`ReiyoDubber.Studio.Setup.1.3.5.exe`**.
2. Double-click the `.exe` file to start the Setup Wizard.
   - *If Windows Defender SmartScreen appears:* click **More info** → **Run anyway**.
3. Follow the wizard (**Hardware Scan → Install Folder → Finish**).
4. Open **ReiyoDubber Studio** from your Desktop or Start Menu.

### Step 2: Activate Your License Key
1. Paste your official **Activation Key** (`1-Day Test`, `7-Day Trial`, `Monthly`, or `Lifetime`).
2. Switch **English / ភាសាខ្មែរ (Khmer)** and **Light / Dark Mode** directly from the top-right circle buttons on the activation screen.

### Step 3: Sign In to REIYO RouterPool *(Zero API Keys Required)*
1. Click **RouterPool** in the top bar (or open **Settings → Transcribe Setting**).
2. Click **Continue with Google** (supports **Free** and **Pro** Gmail accounts, and allows multiple accounts in rotation for higher speed and reliability).
3. Sign in inside the Chrome/Edge window that opens. Your session syncs automatically to **Ready** and supports Gemini 1.0 through Gemini 4 models.

---

## Complete Studio Workflow Guide

### 1. Load & Organize Multiple Videos
- **Single Video / Audio:** Click **Load Media** in **Workspace Tools** or drag & drop directly onto the stage.
- **Multiple Episodes / Folder:** Click **Upload Folder** to open each episode as its own bottom taskbar sheet tab, or choose **Merge** to combine clips cleanly with exact timestamp normalization.
- **True Multi-Page Multitasking:** While Page 1 runs **Isolate Voice**, **Transcribe**, or **Generate Dub**, switch to Page 2 to edit `.srt` cues, style overlays, or prepare another episode with zero interference — or run **Isolate Voice**, **Generate Dub**, and **AI Auto Lip-Sync** concurrently on the same page.

### 2. One-Click Automation Pipelines
Right-click the automation button in the **Timeline Editor** to choose your workflow:

| Pipeline Mode | What It Runs Automatically |
| :--- | :--- |
| **Transcribe** | Extracts video-locked audio, detects accurate speech timestamps, identifies **Male / Female** speakers, and translates to your target language via Gemini Web RouterPool. |
| **Run All** | Runs **Transcribe → Translate** sequentially across every loaded page. |
| **Full Dub** | Runs the full production pipeline across every page: **Transcribe → Translate → Isolate Voice (50% BGM Volume) → Generate AI Dub (Piseth & Sreymom)** → optional **Auto-Save MP4** straight into your chosen folder. |

### 3. AI Voice Dubbing (`Piseth`, `Sreymom` & `VoxCPM` Voice Clone)
- **Khmer Neural Voices:** Automatically maps Male lines to **Piseth** (`km-KH-PisethNeural`) and Female lines to **Sreymom** (`km-KH-SreymomNeural`) with accurate speaking-rate sync and **AI Auto Lip-Sync**.
- **VoxCPM Voice Cloning:** Clone custom reference voices directly inside the voice studio for unique narrator or character dubbing.
- **Scrollable Parallel Threads (`1T – 12T`):** Open **Settings → AI Voice** and scroll (`↕`) or click on the **AI Voice Parallel Threads** control (`1T, 2T, 3T, 4T, 6T, 8T, 10T, 12T`) to tune generation speed for your PC and internet connection.
  - *Recommended:* **`4T–6T`** on Core i5 PCs, **`8T–12T`** on multi-core CPUs.
- **Studio Audio Mixing:** Apply vocal reverb per cue (or multi-select cues with `Ctrl+Click`) and enable **Auto-Duck BGM** in the timeline.

### 4. Offline Neural Vocal Isolation (`Isolate Voice`)
- Cleanly removes original spoken vocals while preserving background music and sound effects using local ONNX neural separation (`UVR-MDX-NET`).
- **Right-click Isolate Voice** to select exact stem output:
  - **Music + SFX (No Vocals)** *(default for movie dubbing)*
  - **SFX Only** *(keeps footsteps, doors, impacts, and ambient SFX while stripping vocals & music)*
  - **Music Only (BGM)**
  - **Vocals Only**

### 5. Templates, Badge Tickers, Freestyle Text, Karaoke, Crop & Watermark
- **80 CapCut & Premiere Templates + Custom Badge Ticker Designer:**
  - Open the **Text (`T`)** inspector to pick from 80 styles — including **12 Broadcast Badge Tickers** with pinned badges and native 60fps endless scrolling (`Scroll ←`, `Scroll →`, `Scroll ↑`) with zero stutter and clean Khmer vowel rendering.
  - Customize badge label, colors, border, width, corner radius, and speed, then save your custom design under **My Templates**.
  - Use **Keep Text** and **Keep Size** toggles to swap styles without losing your copy or layout.
- **Freestyle Per-Word Styling:** Select any word or sentence inside the Text Content box to change **only that selection's** color, font family, bold, or italic (1:1 in preview & export).
- **Word-Pop Karaoke Subtitles:** Smooth word-by-word Khmer & English highlighting with spring pop animations (`Karaoke Pop`, `Karaoke Highlight`, and more) plus rich Khmer & English font collections.
- **Multiple Text & Logo Layers:** Click **`+`** on the `TXT` or `LGO` track (or inspector) to stack multiple text overlays and logos.
- **Interactive 8-Handle Video Crop:** Click the **Crop** button above the Video Display to drag any corner/edge handle with a live Rule-of-Thirds grid, quick aspect presets (`21:9`, `16:9`, `1:1`, `9:16`), and 1:1 pixel-accurate FFmpeg export.
- **Top-Right Logo Watermark (ON/OFF):** Toggle the **ReiyoDubber Studio** top-right logo watermark directly above the Video Display or inside **Export Studio**.
- **Click-Out Cancel:** Click any empty area to cleanly deselect active text, subtitles, or timeline clips.

### 6. Fast GPU-Accelerated Export
1. Click **Export** to open **Pro Export Studio**.
2. Choose your export scope:
   - **Current Video** — export the active page
   - **Separate Videos** — batch export every page as individual `.mp4` files
   - **Merge All Videos** — stitch multiple pages into one seamless `.mp4` movie
3. Select aspect ratio (`9:16`, `16:9`, `1:1`, `4:5`, `21:9`), quality, and automatic hardware acceleration (**Intel QSV / NVIDIA NVENC / AMD AMF**) with live **0%–100%** progress, FPS, and ETA.

### 7. Native `.reiyo` Project Files
- Press **`Ctrl+S`** (or click **Save**) to save your full multi-page workspace as a `.reiyo` project file with the official **ReiyoDubber Studio** icon. Double-click any `.reiyo` file in Windows Explorer to reopen it directly.

---

## How to Update Inside the App (No Uninstall Needed)

ReiyoDubber Studio includes a built-in **Software Update Center** connected directly to GitHub Releases:

1. Open **Settings → About**.
2. Click **Check for Updates**.
3. Review the latest version number and **"What's New"** release notes.
4. Click **Download & Update**:
   - Live **0%–100%** progress (`MB`, `MB/s`, `ETA`) + automatic **SHA-256 verification**.
   - Once verified, the app automatically closes cleanly, displays the live **Upgrading ReiyoDubber Studio PRO** progress splash (`Step 1/3` → `Step 3/3`), installs the update in-place, and **restarts directly into the new version**.
5. **Your Data Stays 100% Safe:** Your Activation Key, signed-in Google RouterPool accounts, saved **My Templates**, pronunciation rules, and studio preferences are never erased.

---

## Support & Official Contact

- **Official Developer & Admin:** Reiyo (`@reiyoxx9698`)
- **Latest Releases & Downloads:** [github.com/reiyo-channa1712/reiyodubber-studio-updates/releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases)
- **In-App Support:** Open **Settings → Contact & Support** inside ReiyoDubber Studio for direct Telegram support and 1-click PC diagnostic reports.

---

*© ReiyoDubber Studio PRO — Engineered for creators & professional Khmer movie dubbing studios.*
