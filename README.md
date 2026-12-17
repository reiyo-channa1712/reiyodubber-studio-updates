# ReiyoDubber Studio PRO (`v1.4.0`)

**All-in-One Windows AI Movie Dubbing, Lip-Sync Subtitling, Vocal Isolation & Cinema Production Studio.**
Translate • Transcribe • Dub • Render

[![Latest Release](https://img.shields.io/github/v/release/reiyo-channa1712/reiyodubber-studio-updates?style=for-the-badge&color=10b981&label=Latest%20Version)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0ea5e9?style=for-the-badge&logo=windows)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)
[![All-in-One](https://img.shields.io/badge/All--in--One-FFmpeg%20%2B%20AI%20Engine%20Included-6366f1?style=for-the-badge)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)

---

## Download Latest Installer

**[Download ReiyoDubber Studio Setup v1.4.0 (Latest Release)](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases/latest)**

> **100% All-in-One Installer:** FFmpeg, FFprobe, Offline Neural Vocal Isolation (`UVR-MDX-NET ONNX`), Embedded Local Backend Server, authentic Khmer Neural TTS Engine (`Piseth` Male & `Sreymom` Female), **34,177-Word Khmer Pronunciation Engine**, and **VoxCPM2** Neural Voice Engine are bundled directly inside the installer — **no manual Node.js, Python, or FFmpeg setup required.**

---

## What's New in `v1.4.0 PRO`

- **Direct Gemini Master Prompt Transcribe & Audible Voice Detection (`Gemini Web RouterPool`):**
  - Uploads compact synced `video/mp4` directly to your signed-in **Gemini Web RouterPool** accounts (videos up to 2.5 minutes send as 1 unsplit clip with zero chunk drift; longer videos split cleanly on silence pauses in parallel) so Gemini sees every burned-in subtitle, sign, and character banner alongside continuous synced audio.
  - **Detect Voice** and **Transcribe** now follow **GEMINI MASTER PROMPT Section 2** directly via Gemini audio+video analysis for audible speaker gender classification (`Piseth` Male / `Sreymom` Female), preventing BGM harmonics or pitch noise from misclassifying male speakers as female.
  - Runs across **Transcribe**, **Translate**, **Read Screen OCR**, **Run All**, and **Auto Dub** with **Concise Subtitle Cue Auto-Splitting**, **10ms WAV Vocal Onset Locking**, strict non-overlapping Section 8 QC, automatic zero-CJK cleanup, and **automatic removal of original source text** once translated so only clean translated lines remain.
- **34,177-Word Built-in Khmer Pronunciation & Linguistics Engine (All Voices):**
  - Bundled `34,177`-entry Khmer pronunciation lexicon (`28,912` Khmer morpheme compounds, special readings, royal *Reachasap* vocabulary, and idioms + `5,265` English, tech, brand, city, unit, and episode spoken Khmer phonetics) plus canonical Khmer Unicode ordering and safe `ៗ` reduplication expansion.
  - Applied automatically across **Piseth**, **Sreymom**, **VoxCPM2**, preview speech, and full dubbing while preserving **100% pure original Piseth & Sreymom voice tone** (native Edge Neural pitch/rate with single-pass pitch-preserving `atempo`).
- **Upgraded Timeline Editor (`V1`, `T1`, `A1` Compact Stack + Show/Hide Extra Tracks):**
  - Enlarged **`T1`** (`54px`) and **`A1`** (`58px`) track heights to match **`V1`**'s compact studio presence, with taller `44px` AI Dub waveforms and `48px` reference dialogue waveforms.
  - Locks **`V1`, `T1`, and `A1`** as the always-visible default 3 tracks, while adding a 1-click **Show / Hide Extra Tracks** toggle inside the `TIMECODE` header (plus a slim collapsible summary bar underneath `A1`) whenever you add **BGM**, **Text**, **Logo**, **Effects**, or **Blur** tracks.
  - Widened the **Translate Language** selector (`236px`) with an exact-fit glass popup, equal-width `320px` **Zoom Track** & **Reverb** controls, and balanced Row-2 controls (`Sync END`, `Auto Fit`, `Ducking`, `Read Screen`, `Auto Dub / បញ្ចូលសំឡេង`).
- **Executive Subtitle Cue Table, Precision Speed Fader & Fitted Glass Popups:**
  - Clean translated-only **Subtitle Cue** grid in pure Antigravity Dark (`#131314` / `#18191b`) & Studio Light modes with straight top-to-bottom and left-to-right column alignment, **`Re-Dub`** pill aligned neatly inside `AUDIO STATUS`, wider `206px` **Voice Profile** selector, wider `162px` Male (`Piseth`) & Female (`Sreymom`) Subtitle Studio header buttons, and crisp single-line edge-to-edge fitted glass menus.
  - Redesigned **Studio Speed Fader** featuring a `1.0x` center-detent calibration notch, illuminated gradient track, sculpted `13px` studio thumb, and bordered monospace readout pill (`0.5x - 2.0x`).
  - Split-chamber **Obsidian Precision Mastering** Transcribe progress console (116px orbital dial + 32-needle waveform oscilloscope + 4-stage pipeline rail) and architectural **Square-Grid Video Preview Surround**.
- **Cinema-Ticket Bottom Pages Bar & Brand-New `Apply Pages` Sync Command Deck:**
  - Sculpted **Studio Boarding-Pass Ticket** page tabs with side punch-notches, perforated tear seams, numbered gradient stubs (`P01`, `P02`...), glowing status pips, and crisp red `x` close buttons, with the **`>`** navigator positioned directly in front of the upgraded **`Apply Pages`** button.
  - Completely redesigned **`Apply Pages` Sync Command Deck** featuring a live sync flow strip (`P01 -> 5/5 -> N Target`), ticket-style source template pills, icon toggle-switch cards for all 5 channels (`Blur`, `Logo`, `Effects`, `Text`, `Subtitle Style`), live sync meter with `Select All` / `Unsynced` / `Clear`, and clickable ticket-style destination page cards with 1-click `Open` navigation.
- **3-Tier Turbo Multi-Video Merge (2+ Videos):**
  - Parallel 3-clip staging and parallel `ffprobe` inspection with **Tier 1 Direct Lossless Concat Copy**, **Tier 2 Lossless MPEG-TS Timebase-Normalizing Stream Copy** (instant ~1s lossless merge even when MP4 container timebases differ, with strict duration verification), and **Tier 3 GPU-Accelerated Fallback** (`Intel QSV` / `NVIDIA NVENC` / `AMD AMF`).
- **Cinema Intro, Outro, Sponsor Video (Green-Screen Chroma Key) & Movie Hook Cut Studio:**
  - Dedicated **Sponsor Ad & Green-Screen Video** tab with exact `Min : Sec` placement, clip trim, audio volume (`0% - 150%`), live real-time canvas chroma-key preview, and FFmpeg broadcast `chromakey` transparency removal or full Mid-Roll Insert Cut.
  - **Movie Hook Highlight Cut** (`Min : Sec` teaser prepended before Intro) and non-destructive **Main Movie Head/Tail Trim**.
- **Executive Save-on-Close Project Guard & Reset Workspace Dialogs:**
  - Intercepts window close (`Topbar X`, `Alt+F4`, or Windows Taskbar close) whenever project work is loaded, showing an executive 5-card live inventory dashboard (Pages, Videos, Subtitles, AI Dubs, Overlays), safety notice strip, and icon-paired actions (**Save `.reiyo` & Close**, **Close Without Saving**, **Cancel**).
  - Matching executive **Reset Workspace Modal** displaying active workspace contents with a 1-click **Save `.reiyo` Backup** option before resetting.
- **Hollywood & Anime Seasonal Celebration Overlays + Full-Bleed Desktop & Taskbar Icon:**
  - Four live 60fps Canvas celebration shows with instant **Preview** test buttons inside **Settings -> Theme Studio** and an in-overlay 4-show switcher: **New Year 2027 Hollywood Pyrotechnics**, **Hollywood Christmas**, **Real 5-Tower Hand-Drawn Anime Angkor Wat**, and **Imperial Chinese New Year 2027**.
  - Upgraded **Full-Bleed Desktop & Taskbar App Icon** (`96.8%` fill multi-resolution `.ico`), executive **Gemini Web RouterPool** with per-Gmail daily token/credit quota meters, **Pro Studio Audio Mixer** (`-14 LUFS` mastering), **Auto Fit Strength (`Weak` / `Medium` / `Strong`)**, and Broadcast Pro **AI Auto-Fit Lip-Sync Studio**.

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

*During installation, the Setup Wizard automatically scans your PC's CPU, RAM, and GPU and configures Performance Mode (`Balanced Smooth`, `Ultra FX`, or `Eco Mode`) so Windows stays responsive even during 1080p/4K exports.*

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
2. Switch **English / ភាសាខ្មែរ (Khmer)** and **Light / Dark Mode** directly from the top-right buttons on the activation screen.

### Step 3: Sign In to REIYO RouterPool *(Zero API Keys Required)*
1. Click **RouterPool** in the top bar (or open **Settings -> Transcribe Setting**).
2. Click **Add** in the **Gemini Web Pool** sidebar and choose **Continue with Google** (supports **Free**, **Pro**, and **Ultra** Gmail accounts).
3. Sign in inside the Chrome/Edge window that opens. Your session syncs automatically to **Ready**, tracks live daily **Credits & Token Quota**, and alerts you if any Gmail nears its daily limit.

---

## Complete Studio Workflow Guide

### 1. Load, Merge & Multitask Across Multiple Ticket Pages
- **Single Video / Audio:** Click **Load Media** in **Workspace Tools** or drag & drop directly onto the stage.
- **Multiple Episodes / Folder:** Click **Upload Folder** to open each episode as its own cinema-ticket tab in the bottom taskbar (navigate cleanly with **`<`** on the left and **`>`** directly in front of **`Apply Pages`** on the right), or choose **Merge** to combine 2+ videos instantaneously via the 3-Tier Lossless / GPU Merge Pipeline.
- **Sync Styles Across Pages:** Click **`Apply Pages`** to open the **Studio Sync Command Deck** and copy your Logo, Privacy Blur, Effects, Text Layers, and Subtitle Style from any template ticket to all selected pages in 1 click without touching each page's video or subtitle script.
- **True Multi-Page Multitasking:** While Page 1 runs **Isolate Voice**, **Transcribe**, or **Generate Dub**, switch to Page 2 to edit `.srt` cues, style overlays, or prepare another episode with zero interference — or run **Isolate Voice**, **Generate Dub**, and **AI Auto Lip-Sync** concurrently.

### 2. One-Click Automation Pipelines & Auto Fit Control
Right-click **Auto Dub** in the **Timeline Editor** to select your batch workflow:

| Pipeline Mode | What It Runs Automatically |
| :--- | :--- |
| **Run All** | Runs **Synced MP4 Transcribe -> Khmer Translate -> Gemini Audible Voice Detection** across every loaded video page with concise cue pacing, clean translated-only rows, and 10ms WAV onset sync. |
| **Auto Dub** | Runs the complete production pipeline across every page: **Transcribe -> Translate -> Isolate Voice (50% BGM Volume) -> Generate AI Dub (Piseth & Sreymom) -> AI Auto Lip-Sync** -> optional **Auto-Save MP4** directly into your chosen folder. |

Right-click **Auto Fit** (between **Sync END** and **Ducking** on Timeline Row 2) to tune phrasing & dubbing speed:

| Auto Fit Strength | Cadence & Speed Range | Best For |
| :--- | :--- | :--- |
| **Weak** | `1.00x - 1.18x` (Lip-Sync `1.35x`) | Full expressive dialogue with minimal condensation and relaxed natural pacing. |
| **Medium** *(Default)* | `1.00x - 1.35x` (Lip-Sync `1.25x`) | Balanced drama localization with natural voice cadence and clean timestamp fit. |
| **Strong** | `1.00x - 1.60x` (Lip-Sync `1.15x`) | Fast-paced dialogue, shorts, and tight scenes requiring strict timestamp lock. |

### 3. Khmer Neural AI Voice Dubbing (`Piseth`, `Sreymom` & `VoxCPM2`)
- **Pure Original Khmer Neural Voices:** Maps Male lines to **Piseth** (`km-KH-PisethNeural`) and Female lines to **Sreymom** (`km-KH-SreymomNeural`) locked to their pure original vocal tone, powered by the built-in **34,177-Word Khmer Pronunciation Engine** and **AI Auto Lip-Sync**.
- **Subtitle Studio Default Sync:** Setting the Default Male (`Piseth` or any custom voice) or Default Female (`Sreymom` or any custom voice) in the Subtitle Studio header automatically syncs every matching cue's Voice Profile.
- **VoxCPM2 Neural Engine (`Settings -> VoxCPM2 Voice`):** Upload Male/Female voice samples or a full Voice folder, toggle VoxCPM2 ON/OFF cleanly without resizing the Settings window, and choose Local CPU (Core i5 Safe 1-3 Threads) or Remote GPU execution.
- **Scrollable Parallel Threads (`1T - 12T`):** Open **Settings -> AI Voice** and scroll or click on **AI Voice Parallel Threads** (`1T, 2T, 3T, 4T, 6T, 8T, 10T, 12T`).
  - *Recommended:* **`4T-6T`** on Core i5 PCs, **`8T-12T`** on multi-core CPUs.

### 4. Offline Neural Vocal Isolation (`Isolate Voice`)
- Removes original spoken vocals cleanly while preserving background music and sound effects using local ONNX neural separation (`UVR-MDX-NET`).
- **Right-click Isolate Voice** to select stem output: **Music + SFX (No Vocals)**, **SFX Only**, **Music Only (BGM)**, or **Vocals Only**.

### 5. Timeline Tracks, Templates, Sponsor Ads, Hook Cuts, Crop & Watermark
- **Clean Core Tracks + Collapsible Extra Layers:** **`V1`**, **`T1`**, and **`A1`** stay pinned by default at balanced compact studio heights (`68px` / `54px` / `58px`); use the `TIMECODE` Layers toggle anytime to show or hide **BGM**, **Text**, **Logo**, **Effects**, and **Blur** tracks.
- **80+ CapCut & Premiere Templates + Custom Badge Ticker Designer:** 60fps native FFmpeg endless scrolling (`Scroll Left`, `Scroll Right`, `Scroll Up`) with Khmer-safe ligature rendering, **Keep Text** / **Keep Size** toggles, and **My Templates** saving.
- **Cinema Intro, Outro, Green-Screen Sponsor Ad & Movie Hook Cut:** Add timed sponsor clips (`Min : Sec`), chroma-key transparency overlays, opening hook teasers, and main movie head/tail trim.
- **Freestyle Per-Word Styling, Word-Pop Karaoke Subtitles, Multi-Layer Logos/Text/Blur, 8-Handle Interactive Crop & Top-Right Logo Watermark Toggle.**

### 6. Fast GPU-Accelerated Export & Protected `.reiyo` Projects
1. Click **Final Render & Export** and pick a 1-click profile (**YouTube 1080p**, **4K UHD Master**, **TikTok / Reels 60fps**, **1:1 Native Master**, **Core i5 Turbo 720p**, or **MP3 320k Audio**).
2. Choose **Current Page**, **Separate Files**, or **Merge Into 1 Movie** with automatic **Intel QSV / NVIDIA NVENC / AMD AMF** GPU acceleration and live **0%-100%** progress, FPS, and ETA.
3. Press **`Ctrl+S`** anytime to save full multi-page `.reiyo` project files — plus built-in **Save-on-Close** and **Reset Workspace** guards protect active projects from accidental loss.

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
