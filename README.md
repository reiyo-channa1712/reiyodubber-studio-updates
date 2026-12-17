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

- **Zero-Crash FFmpeg Audio Extraction Engine (`-22 Invalid argument` Fixed):**
  - Built a 3-tier fault-tolerant FFmpeg audio extractor (`-err_detect ignore_err -fflags +genpts+discardcorrupt`, pre-resampled filter ordering, filter-free fallback, and WAV header recovery) so real-world MP4, MKV, MOV, and WebM files never crash with `-22` during Transcribe, Isolate Voice, or Export.
- **Gemini Master Prompt Across Transcribe, Read Screen, Run All & Auto Dub:**
  - Deep audio + visual scene transcription captures every short dialogue line, classifies Male / Female speakers accurately from audible voice timbre, delivers natural drama-grade Khmer localization with proper honorifics and zero CJK leftovers, and cleanly separates Read-Screen OCR from spoken dialogue.
  - **Auto Dub Pipeline:** Automatically runs **Transcribe -> Translate -> Isolate Voice (50% BGM Volume) -> Piseth & Sreymom Neural Dubbing -> AI Auto Lip-Sync** aligned to your uploaded video.
- **Auto Fit Strength Control (`Weak` / `Medium` / `Strong`) & Upgraded AI Auto-Fit Lip-Sync Studio:**
  - New **Auto Fit** button on Timeline Row 2 directly to the left of **Ducking** — left-click to cycle or right-click to pick **Weak**, **Medium**, or **Strong** to control both **Transcribe** phrasing cadence and **Generate Dub** speaking speed / timestamp accuracy.
  - Rebuilt **AI Auto-Fit Lip-Sync Studio** synced directly with `Strong (1.15x)` / `Medium (1.25x)` / `Weak (1.35x)` modes, faster 16-line Gemini batches, a live batch progress bar, robust JSON recovery, and an instant **Cancel** button.
- **Google Gemini Web / Antigravity Dark Mode, Crisp Light Mode & 1:1 Square Window Controls:**
  - Refined neutral charcoal Dark Theme inspired by Google Gemini Web & Antigravity (`#131314` canvas, `#1e1f20` surfaces, `#282a2c` controls) plus crisp Porcelain Light Mode, locked cleanly to **90% Chrome scale**.
  - **1:1 Square Cover Window Controls:** Precision `30px x 30px` framed Minimize, Maximize/Restore, and Close controls in the top-right bar with balanced spacing and red hover highlight on Close.
  - **Lean Core i5 Engine:** Removed legacy Topbar mascot bloat for faster startup, lower RAM usage, and smoother Core i5 playback while keeping **VoxCPM2** cleanly integrated inside the fixed-size Settings modal (zero window resizing).
- **Upgraded Workspace, Stage, Subtitle Studio & Timeline Layout:**
  - **SVG-Only Save / Open Pill** in the top bar.
  - **Zero-Curve `9:16` Default Video Display:** Sharp `0px` frame corners defaulting to `9:16` with seamless aspect ratio switching (`9:16`, `16:9`, `1:1`, `4:5`, `3:4`, `4:3`, `21:9`, `2.35:1`, `Original`) and full-color icons across every stage toolbar button and popover.
  - **Reordered Workspace Tools & Responsive Active Jobs Pill:** **Intro & Outro** sits beside **Export SRT**, **Generate** sits directly underneath **Intro & Outro**, and **Transcribe** sits beside **Generate**; the live **Active Jobs Pill** scales cleanly across every video layout width without clipping the cancel `(X)` button.
  - **Uniform Detached Subtitle Studio Toolbar:** Lifted cleanly above the subtitle card with uniform `30px` height, `8px` corner radius, even spacing, **1:1 square `+` and Delete** icon buttons, compact **Blue Default Male** and **Pink Default Female** selectors (zero dead whitespace), sleek status chips (`Classic Dark`, `KHMER Kantumruy Pro`, `Overlay On`), and 1-click **Fix Overlaps**, **`-0.2s` / `+0.2s` Timing Shift**, and **Polish** controls.
  - **Modern Timeline Editor & Emerald Green T1 Track:** Wider **Zoom track**, seamless divider-free two-row toolbar, **Language-Only Translate Selector** beside **Reverb**, **SVG-Only Delete** next to the separator followed by **Cut**, **Razor**, **`| Snap & Sync END`**, and **Auto Fit / Ducking / Read Screen / Auto Dub** on Row 2. Active subtitle cues and the **T1** track header highlight in **Emerald Green**.
  - **Scrollbar-Free Bottom Pages Bar:** Clean **`<`** (left) and **`>`** (far right) page navigators for smooth multi-page episode browsing.
  - **Rock-Solid Multi-Layer Editing (Logo, Text & Blur):** Fixed inspector click-out selection resets so editing your 2nd, 3rd, or any Logo, Text, or Blur layer stays locked onto that exact layer.
  - **Enhanced Final Render & Export:** Added **1:1 Native Master** and **Core i5 Turbo 720p** 1-click profiles plus a live **Export Pipeline Summary Strip** (`GPU / Core i5 CPU`, `LUFS -14dB`, `Cinema Intro/Outro`, `Watermark`).
- **CapCut & Adobe Premiere Pro 1:1 Subtitle Layout, 80 Templates & Multi-Page Multitasking:**
  - Balanced Canvas font-metric subtitle wrapping (`1:1` preview-to-MP4 match), 60fps native FFmpeg marquee tickers, per-word color/font freestyle styling, interactive 8-handle video crop, top-right watermark toggle, concurrent multi-page multitasking, and auto-restart in-app updates.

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
2. Click **Continue with Google** (supports both **Free** and **Pro** Gmail accounts, and allows multiple accounts in rotation for higher speed and reliability).
3. Sign in inside the Chrome/Edge window that opens. Your session syncs automatically to **Ready** and supports Gemini 1.0 through Gemini 4 models.

---

## Complete Studio Workflow Guide

### 1. Load & Organize Multiple Videos
- **Single Video / Audio:** Click **Load Media** in **Workspace Tools** or drag & drop directly onto the stage.
- **Multiple Episodes / Folder:** Click **Upload Folder** to open each episode as its own bottom taskbar sheet tab (browse effortlessly with **`<`** on the left and **`>`** on the far right), or choose **Merge** to combine clips cleanly with exact timestamp normalization.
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
| **Weak** | `1.00x - 1.18x` (Lip-Sync `1.35x`) | Full expressive dialogue with minimal condensation and natural relaxed pacing. |
| **Medium** *(Default)* | `1.00x - 1.35x` (Lip-Sync `1.25x`) | Balanced drama localization with natural voice cadence and clean timestamp fit. |
| **Strong** | `1.00x - 1.60x` (Lip-Sync `1.15x`) | Fast-paced dialogue, shorts, and tight scenes requiring strict timestamp lock. |

### 3. Khmer Neural AI Voice Dubbing (`Piseth`, `Sreymom` & `VoxCPM2`)
- **Official Khmer Neural Voices:** Automatically maps Male lines to **Piseth** (`km-KH-PisethNeural`) and Female lines to **Sreymom** (`km-KH-SreymomNeural`) with expressive per-cue emotion direction, accurate speaking-rate sync, and **AI Auto Lip-Sync**.
- **VoxCPM2 Neural Engine (`Settings -> VoxCPM2 Voice`):** Upload Male/Female voice samples or a full Voice folder, toggle VoxCPM2 ON/OFF cleanly without resizing the Settings window, and choose Local CPU (Core i5 Safe 1-3 Threads) or Remote GPU execution.
- **Scrollable Parallel Threads (`1T - 12T`):** Open **Settings -> AI Voice** and scroll or click on the **AI Voice Parallel Threads** control (`1T, 2T, 3T, 4T, 6T, 8T, 10T, 12T`) to tune generation speed for your PC and internet connection.
  - *Recommended:* **`4T-6T`** on Core i5 PCs, **`8T-12T`** on multi-core CPUs.
- **Smart Khmer Pronunciation Lexicon:** Customize phonetic rules in **Settings -> Pronounce** so names, numbers, dates, and complex Khmer terms sound 100% natural.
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
  - Open the **Text (`T`)** inspector to pick from 80 styles — including **12 Broadcast Badge Tickers** with pinned badges and native 60fps endless scrolling (`Scroll Left`, `Scroll Right`, `Scroll Up`) with zero stutter and clean Khmer vowel rendering.
  - Customize badge label, colors, border, width, corner radius, and speed, then save your custom design under **My Templates**.
  - Use **Keep Text** and **Keep Size** toggles to swap styles without losing your copy or layout.
- **Freestyle Per-Word Styling:** Select any word or sentence inside the Text Content box to change **only that selection's** color, font family, bold, or italic (`1:1` in preview & export).
- **Multi-Layer Editing:** Add and independently style multiple Logos, Text overlays, and Blur boxes with reliable layer locking.
- **Word-Pop Karaoke Subtitles:** Smooth word-by-word Khmer & English highlighting with spring pop animations (`Karaoke Pop`, `Karaoke Highlight`, and more) plus rich Khmer & English font collections.
- **Cinema Intro & Outro Studio:** Open **Intro & Outro** in **Workspace Tools** for 1-click Cinema Studio Packs (`Khmer Royal Gold`, `Cinema Epic`, `Neon Action`, `Clean Glass`), transitions, sound stingers, and cross-page branding sync.
- **Interactive 8-Handle Video Crop & Top-Right Logo Watermark:** Crop directly on the Video Display with a live Rule-of-Thirds grid and toggle the top-right ReiyoDubber Studio watermark ON/OFF anytime.

### 6. Fast GPU-Accelerated Export
1. Click **Final Render & Export** to open **Export Studio**.
2. Pick a 1-click profile (**YouTube 1080p**, **4K UHD Master**, **TikTok / Reels 60fps**, **1:1 Native Master**, **Core i5 Turbo 720p**, or **MP3 320k Audio**).
3. Choose your delivery scope (**Current Page**, **Separate Files**, or **Merge Into 1 Movie**) and render with automatic hardware acceleration (**Intel QSV / NVIDIA NVENC / AMD AMF**) and live **0%-100%** progress, FPS, and ETA.

### 7. Native `.reiyo` Project Files
- Press **`Ctrl+S`** (or click the **Save** icon) to save your full multi-page workspace as a `.reiyo` project file with the official **ReiyoDubber Studio** icon. Double-click any `.reiyo` file in Windows Explorer to reopen it directly.

---

## How to Update Inside the App (No Uninstall Needed)

ReiyoDubber Studio includes a built-in **Software Update Center** connected directly to GitHub Releases:

1. Open **Settings -> About**.
2. Click **Check for Updates**.
3. Review the latest version number and **"What's New"** release notes.
4. Click **Download & Update**:
   - Live **0%-100%** progress (`MB`, `MB/s`, `ETA`) + automatic **SHA-256 verification**.
   - Once verified, the app automatically closes cleanly, displays the live **Upgrading ReiyoDubber Studio PRO** progress splash (`Step 1/3` -> `Step 3/3`), installs the update in-place, and **restarts directly into the new version**.
5. **Your Data Stays 100% Safe:** Your Activation Key, signed-in Google RouterPool accounts, saved **My Templates**, pronunciation rules, and studio preferences are never erased.

---

## Support & Official Contact

- **Official Developer & Admin:** Reiyo (`@reiyoxx9698`)
- **Latest Releases & Downloads:** [github.com/reiyo-channa1712/reiyodubber-studio-updates/releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases)
- **In-App Support:** Open **Settings -> Contact & Support** inside ReiyoDubber Studio for direct Telegram support and 1-click PC diagnostic reports.

---

*© ReiyoDubber Studio PRO — Engineered for creators & professional Khmer movie dubbing studios.*
