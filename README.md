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

- **Smart `Default Male` / `Default Female` Voice Switching & Strict `VoxCPM2` Gender Separation:**
  - The Subtitle Studio header buttons now clearly read **`Default Male`** and **`Default Female`** at uniform `34px` height alongside **`+`**, **`Delete`**, **`Subtitle Studio`**, and **`Detect Voice`**, followed by a clean vertical divider and new landscape **`AI LipSync`** and **`Audio Mixer`** studio buttons.
  - **When `VoxCPM2` is OFF:** **`Default Male`**, **`Default Female`**, and every **Subtitle Cue Voice Profile** cleanly route exclusively to pure native **Piseth** (Male) and **Sreymom** (Female) voices with 100% original vocal tone.
  - **When `VoxCPM2` is ON:** Uploading individual voice files or an entire Voice folder inside **Settings -> VoxCPM2 Voice** automatically classifies and separates every Male and Female voice (`VoxCPM2 Male` / `VoxCPM2 Female`), syncing instantaneously into **`Default Male`**, **`Default Female`**, and per-cue **Voice Profile** dropdowns.
- **Creative Subtitle Studio Redesign & Swap-Down Speed Popover:**
  - Redesigned the expanded **Subtitle Studio** drawer with a grid-lit cinema live preview stage, single-row 6-tab segmented navigation (`Color Badge`, `Khmer & Fonts`, `Layout & Motion`, `Cast`, `QA Check`, `Tools & Batch`), elevated visual preset cards, modern color swatch tiles, and precision sliders.
  - Upgraded the **Subtitle Cue Table** with tinted studio **Voice Profile** pills, a new **Swap-Down Speed Popover** (`0.75x - 2.00x` quick presets + fine-tune slider + `1.0x` reset + scroll-wheel nudging), and crisp modern **Audio Status** / **`Re-Dub`** pills.
- **Next-Gen Workspace Tools, Lively Processing Animations & Cinema Prism Export CTA:**
  - Rebuilt **Workspace Tools** as horizontal command-module tiles with chromatic icon jewel boxes, plus brand-new lively animations for **Transcribe**, **Isolate Voice**, and **Generate** featuring a live 5-bar dancing equalizer, luminous horizontal progress sweep, shimmering light beam, and live percentage beacon.
  - Refreshed **Reset Workspace** (sleek crimson-accent utility bar) and **Final Render & Export** (Cinema Prism primary CTA with animated specular sweep), plus redesigned **Final Render & Export Studio**, live **`ENCODING`** progress console, and floating **Background Export Queue** HUD.
- **Holographic Cinema-Pass Ticket Pages Bar, Release Command Center & Crisp 95% View Scale:**
  - Upgraded the bottom **Pages** taskbar with a fresh **Holographic Cinema-Pass Ticket** design (scalloped notches, foil-edge numbered stubs, active bottom glow rail, `<` left navigator, and `>` directly in front of **`Apply Pages`**).
  - Redesigned the **Software Update Center** (`Settings -> About -> Check for Updates`) with an obsidian-prism **Release Command Center** card, live `0%-100%` progress ring, SHA-256 verification, and 1-click Auto-Restart upgrade.
  - Calibrated the entire desktop and browser workspace to a clean, balanced **95% Chrome view scale** (`0.95` zoom factor) with pixel-accurate portal and timeline coordinates.
- **Bulletproof Corrupt-AAC MP4 Backend Resilience & 3-Tier Lossless Multi-Video Merge:**
  - Eliminated `FFmpeg exited 4294967274` (`Invalid data found when processing input`) crashes on downloaded Douyin, TikTok, Telegram, and short-drama MP4s via global `-max_error_rate 1.0 -err_detect ignore_err -fflags +genpts+discardcorrupt` injection, a 4096-byte RIFF WAV chunk header repairer, and automatic graceful recovery across **Transcribe**, **Detect Voice**, **Isolate Voice**, **VAD Silence Detect**, **Audio Mix**, **Merge**, **Waveform Peaks**, and **Export**.
  - Fixed multi-video merge parallel upload races, display rotation aspect checks, and zero-drift audio padding across **Tier 1 Lossless Copy**, **Tier 2 Lossless MPEG-TS Copy**, and **Tier 3 GPU Fallback** (`Intel QSV` / `NVIDIA NVENC` / `AMD AMF`).
- **Gemini Ultimate Master Prompt Transcribe, Detect Voice & 34,177-Word Khmer Linguistics Engine:**
  - Full 16-section **Gemini Ultimate Master Prompt** wired across **Transcribe**, **Detect Voice**, **Translate**, **Read Screen OCR**, **Run All**, and **Auto Dub** via **Gemini Web RouterPool** (with `2.5s` boundary overlap deduplication, permanent `Speaker 1 / Speaker 2` diarization, majority gender lock, automatic removal of original source text after translation, and `10ms` WAV vocal onset locking).
  - Bundled `34,177`-entry Khmer pronunciation lexicon applied automatically across **Piseth**, **Sreymom**, and **VoxCPM2** while keeping **100% pure original Piseth & Sreymom voice tone**.
- **Balanced Timeline Editor, Cinema Intro/Outro/Sponsor Studio & Project Safety Guards:**
  - Balanced compact **`V1`** (`68px`), **`T1`** (`46px`), and **`A1`** (`48px`) core tracks with 1-click **Show / Hide Extra Tracks** (`BGM`, `Text`, `Logo`, `Effects`, `Blur`).
  - Dedicated **Sponsor Ad & Green-Screen Chroma Key** tab (`Min : Sec` placement, live preview, clip trim), **Movie Hook Highlight Cut**, **Save-on-Close** & **Reset Workspace** guards, **Import Multiple Videos** dialog, floating **Auto-Saved Session** dock, and 4 seasonal 60fps Canvas celebration shows.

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
- **Multiple Episodes / Folder:** Click **Upload Folder** to open each episode as its own Holographic Cinema-Pass ticket tab in the bottom taskbar (navigate cleanly with **`<`** on the left and **`>`** directly in front of **`Apply Pages`** on the right), or choose **Merge All Into One Page Only** to combine 2+ videos seamlessly via the 3-Tier Lossless / GPU Merge Pipeline.
- **Sync Styles Across Pages:** Click **`Apply Pages`** to open the **Studio Sync Command Deck** and copy your Logo, Privacy Blur, Effects, Text Layers, and Subtitle Style from any template ticket to selected pages in 1 click.
- **True Multi-Page Multitasking:** While Page 1 runs **Isolate Voice**, **Transcribe**, or **Generate Dub**, switch to Page 2 to edit subtitles or prepare another episode with zero interference — or run **Isolate Voice**, **Generate Dub**, and **AI Auto Lip-Sync** concurrently.

### 2. One-Click Automation Pipelines & Auto Fit Control
Right-click **Auto Dub** in the **Timeline Editor** to select your batch workflow:

| Pipeline Mode | What It Runs Automatically |
| :--- | :--- |
| **Run All** | Runs **Synced MP4 Transcribe -> Khmer Translate -> Gemini Audible Voice Detection** across every loaded video page with concise cue pacing, clean translated-only rows, and 10ms WAV onset sync. |
| **Auto Dub** | Runs the complete production pipeline across every page: **Transcribe -> Translate -> Isolate Voice (50% BGM Volume) -> Generate AI Dub (Piseth / Sreymom or VoxCPM2) -> AI Auto Lip-Sync** -> optional **Auto-Save MP4** directly into your chosen folder. |

Right-click **Auto Fit** (between **Sync END** and **Ducking** on Timeline Row 2) to tune phrasing & dubbing speed:

| Auto Fit Strength | Cadence & Speed Range | Best For |
| :--- | :--- | :--- |
| **Weak** | `1.00x - 1.18x` (Lip-Sync `1.35x`) | Full expressive dialogue with minimal condensation and relaxed natural pacing. |
| **Medium** *(Default)* | `1.00x - 1.35x` (Lip-Sync `1.25x`) | Balanced drama localization with natural voice cadence and clean timestamp fit. |
| **Strong** | `1.00x - 1.60x` (Lip-Sync `1.15x`) | Fast-paced dialogue, shorts, and tight scenes requiring strict timestamp lock. |

### 3. Khmer Neural AI Voice Dubbing (`Default Male`, `Default Female` & `VoxCPM2`)
- **Pure Original Khmer Neural Voices (VoxCPM2 OFF):** **`Default Male`** uses **Piseth** (`km-KH-PisethNeural`) and **`Default Female`** uses **Sreymom** (`km-KH-SreymomNeural`) locked to their pure original vocal tone, powered by the built-in **34,177-Word Khmer Pronunciation Engine**.
- **VoxCPM2 Voice Cloning (VoxCPM2 ON):** Open **Settings -> VoxCPM2 Voice**, turn **VoxCPM2 ON**, and upload individual vocal files or an entire folder of vocals. Male and Female voices are automatically separated and become immediately available inside **`Default Male`**, **`Default Female`**, and every **Subtitle Cue Voice Profile** dropdown.
- **Quick Studio Tools & Per-Cue Speed Popover:** Launch **`AI LipSync`** or **`Audio Mixer`** directly next to **`Default Male`** and **`Default Female`** in the Subtitle Studio header, and click any cue's speed pill (`1.0x`) to open the **Swap-Down Speed Popover** (`0.50x - 2.00x`).
- **Scrollable Parallel Threads (`1T - 12T`):** Open **Settings -> AI Voice** and choose **AI Voice Parallel Threads** (`4T-6T` recommended on Core i5 PCs, `8T-12T` on multi-core CPUs).

### 4. Offline Neural Vocal Isolation (`Isolate Voice`)
- Removes original spoken vocals cleanly while preserving background music and sound effects using local ONNX neural separation (`UVR-MDX-NET`).
- **Right-click Isolate Voice** (or click its inline options chip) to select stem output: **Music + SFX (No Vocals)**, **SFX Only**, **Music Only (BGM)**, or **Vocals Only**.

### 5. Timeline Tracks, Templates, Sponsor Ads, Hook Cuts, Crop & Watermark
- **Clean Core Tracks + Collapsible Extra Layers:** **`V1`**, **`T1`**, and **`A1`** stay pinned by default; use the `TIMECODE` Layers toggle anytime to show or hide **BGM**, **Text**, **Logo**, **Effects**, and **Blur** tracks.
- **80+ CapCut & Premiere Templates + Custom Badge Ticker Designer:** 60fps native FFmpeg endless scrolling (`Scroll Left`, `Scroll Right`, `Scroll Up`) with Khmer-safe ligature rendering, **Keep Text** / **Keep Size** toggles, and **My Templates** saving.
- **Cinema Intro, Outro, Green-Screen Sponsor Ad & Movie Hook Cut:** Add timed sponsor clips (`Min : Sec`), chroma-key transparency overlays, opening hook teasers, and main movie head/tail trim.
- **Freestyle Per-Word Styling, Word-Pop Karaoke Subtitles, Multi-Layer Logos/Text/Blur, 8-Handle Interactive Crop & Top-Right Logo Watermark Toggle.**

### 6. Fast GPU-Accelerated Export & Protected `.reiyo` Projects
1. Click **Final Render & Export** and pick a 1-click profile (**YouTube 1080p**, **4K UHD Master**, **TikTok / Reels 60fps**, **1:1 Native Master**, **Core i5 Turbo 720p**, or **MP3 320k Audio**).
2. Choose **Current Page**, **Separate Files**, or **Merge Into 1 Movie** with automatic **Intel QSV / NVIDIA NVENC / AMD AMF** GPU acceleration, live **`ENCODING`** progress console, and background queue HUD.
3. Press **`Ctrl+S`** anytime to save full multi-page `.reiyo` project files — plus built-in **Save-on-Close** and **Reset Workspace** guards protect active projects from accidental loss.

---

## How to Update Inside the App (No Uninstall Needed)

1. Open **Settings -> About**.
2. Click **Check for Updates** to open the **Software Update Center**.
3. Review the latest version number and **"What's New"** release notes.
4. Click **Download & Update** — live **0%-100%** progress + automatic **SHA-256 verification** -> in-place upgrade splash -> automatic restart directly into the new version.
5. **Your Data Stays Safe:** Activation Keys, signed-in Google RouterPool accounts, saved **My Templates**, VoxCPM2 voice library, pronunciation rules, and preferences are preserved.

---

## Support & Official Contact

- **Official Developer & Admin:** Reiyo (`@reiyoxx9698`)
- **Latest Releases & Downloads:** [github.com/reiyo-channa1712/reiyodubber-studio-updates/releases](https://github.com/reiyo-channa1712/reiyodubber-studio-updates/releases)
- **In-App Support:** Open **Settings -> Contact & Support** inside ReiyoDubber Studio for direct Telegram support and 1-click PC diagnostic reports.

---

*© ReiyoDubber Studio PRO — Engineered for creators & professional Khmer movie dubbing studios.*
