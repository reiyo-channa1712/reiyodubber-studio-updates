# 🎬 ReiyoDubber Studio PRO (`v1.3.2`)

**All-in-One AI Movie Dubbing, Lip-Sync Subtitling, Vocal Isolation & Video Production Studio for Windows.**

[![Latest Release](https://img.shields.io/github/v/release/reiyo-channa1712/reiyodubber-studio-updates?style=for-the-badge&color=10b981&label=Latest%20Version)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0ea5e9?style=for-the-badge&logo=windows)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![All-in-One](https://img.shields.io/badge/All--in--One-FFmpeg%20%2B%20AI%20Engine%20Included-6366f1?style=for-the-badge)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)

---

## ⬇️ Download Latest Installer

👉 **[Download ReiyoDubber Studio Setup (Latest Version)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)**

> **100% All-in-One Package:** FFmpeg, FFprobe, Neural Vocal Isolation (ONNX MDX-NET), Local Backend Server, and Khmer Neural TTS Engine are already bundled inside the setup file — **no manual Python, Node.js, or FFmpeg installation required.**

---

## 💻 System Requirements

| Component | Minimum (Core i5 Smooth Mode) | Recommended (Pro / Ultra FX) |
| :--- | :--- | :--- |
| **OS** | Windows 10 / 11 (64-bit) | Windows 10 / 11 (64-bit) |
| **CPU** | Intel Core i5 (6th Gen+) / Ryzen 5 | Intel Core i5/i7 (8th Gen+) / Ryzen 5/7 |
| **RAM** | 8 GB RAM | 16 GB RAM |
| **GPU** | Intel HD / UHD / Iris Xe (`h264_qsv`) | NVIDIA GTX/RTX (`nvenc`), AMD (`amf`), or Intel QSV |
| **Storage** | 2 GB free disk space | 5 GB+ SSD free space |
| **Browser** | Google Chrome or Microsoft Edge *(for Gemini Web Sign-In)* | Google Chrome or Microsoft Edge |

*During installation, the Setup wizard automatically scans your PC's CPU, RAM, and GPU and auto-tunes Performance Mode (`Core i5 Smooth`, `Ultra FX`, or `Eco Mode`) so your PC stays responsive with zero lag.*

---

## 🚀 Step-by-Step Installation Guide

### Step 1: Download & Run the Installer
1. Open the **[Latest Release Page](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)** and download **`ReiyoDubber.Studio.Setup.1.3.2.exe`**.
2. Double-click the downloaded `.exe` file to launch the Setup Wizard.
   - *If Windows Defender SmartScreen appears:* click **More info** → **Run anyway**.
3. Follow the installer wizard (**Hardware Scan → Install Location → Finish**).
4. Launch **ReiyoDubber Studio** from your Desktop or Start Menu.

### Step 2: Activate Your License Key
1. On first launch, paste your official **Activation Key** (e.g., `RYO-XXXX-XXXX-XXXX`).
2. You can switch **English / ភាសាខ្មែរ (Khmer)** and **Light / Dark Mode** directly from the top-right circle buttons on the activation screen.

### Step 3: Connect Google Account in REIYO RouterPool *(Zero API Keys Needed!)*
1. Click the **RouterPool** button in the top bar (or open **Settings → Transcribe Setting**).
2. Click **Continue with Google** (supports both **Free** and **Pro** Gmail accounts — you can add multiple Gmail accounts for faster parallel transcription!).
3. Sign in inside the Chrome/Edge browser window that opens. Once signed in, the session syncs automatically to **Ready**!

---

## 🎬 Complete Studio Workflow Guide

### 1. Load Your Video(s)
- **Single Video / Audio:** Click **Load Media** in **Workspace Tools** (or drag & drop onto the stage).
- **Multiple Episodes / Folder:** Click **Upload Folder** to load all episodes as separate bottom taskbar tabs (or merge them).
- **Switch Pages Anytime:** Even while **Isolate Voice**, **Transcribe**, or **Generate Dub** is running on Page 1, you can freely switch to Page 2, edit `.srt` cues, or adjust overlays without waiting.

### 2. Choose Your Automation Pipeline
Right-click the **Full Dub / Run All** button in the Timeline Editor to pick your mode:

| Mode | What It Does Automatically |
| :--- | :--- |
| **Transcribe** | Extracts video-locked audio, detects exact speech timestamps, identifies **Male / Female** speakers, and translates to your target language via Gemini Web RouterPool. |
| **Run All** | Runs **Transcribe → Translate** sequentially across every loaded video page. |
| **Full Dub** | Runs the complete movie-dubbing pipeline across every page: **Transcribe → Translate → Isolate Voice (50% BGM Volume) → Generate AI Dub (Piseth & Sreymom)** → optional **Auto-Save MP4** directly into your chosen PC folder! |

### 3. Fast Parallel AI Voice Dubbing (Piseth & Sreymom)
- **Male / Female Voices:** Automatically matches Male cues to **Piseth** (`km-KH-PisethNeural`) and Female cues to **Sreymom** (`km-KH-SreymomNeural`).
- **Scrollable Threads Selector (`1T – 12T`):** Open **Settings → AI Voice** and hover over the **AI Voice Parallel Threads (Piseth & Sreymom)** card — **scroll your mouse wheel (`↕`)** or click to pick parallel generation threads (`1T, 2T, 3T, 4T, 6T, 8T, 10T, 12T`).
  - *Recommended:* **`4T–6T`** on Core i5 PCs, **`8T–12T`** on fast internet & multi-core CPUs.
- **Audio Effects:** Add Studio Vocal Reverb per cue (or multi-select cues with `Ctrl+Click`) and enable **Auto-Duck BGM** in the timeline.

### 4. Neural Vocal Isolation (`Isolate Voice`)
- Click **Isolate Voice** to cleanly strip original spoken dialogue while keeping background music & sound effects.
- **Right-click Isolate Voice** to choose exact stem modes:
  - **Music + SFX (No Vocals)** *(default for movie dubbing)*
  - **SFX Only** *(keeps footsteps, impacts, doors, action SFX while removing vocals & music)*
  - **Music Only (BGM)**
  - **Vocals Only**

### 5. Interactive Video Crop, Top-Right Logo Watermark & 68 CapCut/Premiere Templates
- **Interactive On-Stage Video Crop:** Right after uploading any video, click the **Crop** icon above the Video Display to drag all **8 corner/edge handles** (or drag inside to reposition) with a live Rule-of-Thirds grid, quick crop presets (`21:9`, `16:9`, `1:1`, `9:16`), **Reset**, and **1:1 pixel-accurate FFmpeg export**.
- **Top-Right ReiyoDubber Logo Watermark (ON/OFF):** Toggle the frosted **ReiyoDubber Studio** logo watermark at the top-right corner of the video anytime using the **Watermark** button above the Video Display OR inside **Export Studio** (`ReiyoDubber Logo Watermark`) — synced 1:1 between preview and exported MP4.
- **68 Built-in Templates + Native 60fps Silky-Smooth Scroll Export:** Open the **Text (`T`)** inspector to browse **68 CapCut & Adobe Premiere Pro** styles (Promo Tickers with true frame-locked 30/60fps hardware-composited endless `Scroll ←` / `Scroll →` / `Scroll ↑` with zero stutter or Khmer vowel clipping on any video length, Khmer Drama, Premiere Lower-Thirds, Cinema, Neon, Festive, Badges).
  - Toggle **Keep Text** to preserve your own wording while switching templates.
  - Toggle **Keep Size** to preserve your custom resized font size & X/Y position.
  - Drag any corner handle directly on the video stage to resize freely (`6px – 160px`) with a live `px · °` HUD.
- **Multiple Texts & Logos:** Click **`+`** on the `TXT` or `LGO` timeline track (or inside the inspector) to add multiple layers.
- **Click-Out Cancel:** Click any empty workspace area to cleanly deselect active text, subtitles, or timeline clips.

### 6. Fast Hardware-Accelerated Export
1. Click **Export** to open the Pro Export Studio.
2. Choose your export mode:
   - **Current Video** (export active page)
   - **Separate Videos** (batch export every page as individual `.mp4` files into your folder)
   - **Merge All Videos** (combine multiple pages into one continuous movie `.mp4`)
3. Choose resolution, aspect ratio (`9:16`, `16:9`, `1:1`, `4:5`, `21:9`), and enjoy automatic GPU acceleration (**Intel QSV / NVIDIA NVENC / AMD AMF**) with live **0%–100%** progress.

### 7. Save & Re-Open Projects (`.reiyo`)
- Press **`Ctrl+S`** (or click **Save**) to save your full project as a native **`.reiyo`** file with the custom **ReiyoDubber Studio** icon. Double-click any `.reiyo` file in Windows Explorer to reopen your project immediately.

---

## 🔄 How to Update ReiyoDubber Studio (No Uninstall Needed!)

ReiyoDubber Studio includes a built-in **Software Update Center** connected directly to this repository:

1. Open **Settings → About**.
2. Click **Check for Updates**.
3. The **Software Update Center** opens, showing your current version, the latest version on GitHub, and **"What's New"** release notes.
4. Click **Download & Update**:
   - Watch live **0%–100%** download progress (`MB`, `MB/s`, `ETA`) + automatic **SHA-256 verification**.
   - Once verified at **100%**, the app automatically installs the new version silently in-place and **restarts directly into the new version**!
5. **100% Safe Upgrade:** Your Activation Key, signed-in Google RouterPool accounts, custom templates, pronunciation rules, and studio settings are **never erased**.

---

## 🛠️ Support & Official Contact

- **Official Developer & Admin:** Reiyo (`@reiyoxx9698`)
- **Latest Downloads & Releases:** [github.com/reiyo-channa1712/reiyodubber-studio-updates/releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases)
- **Built-in Help:** Open **Settings → Contact & Support** inside the app for direct Telegram contact & 1-click PC Diagnostic Tickets.

---

*© ReiyoDubber Studio PRO — Engineered for creators & professional Khmer movie dubbing studios.*
