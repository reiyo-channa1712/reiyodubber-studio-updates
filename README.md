<p align="center">
  <img src="https://github.com/user-attachments/assets/a0347306-5240-44ae-b4ec-0414cb67f438" alt="ReiyoDubber Studio Logo" width="140" />
</p>

# ReiyoDubber Studio v1.0.6 PRO

## What's New & Fixed in v1.0.6

### Video Stage & Workspace UI/UX
- **Cloned Full Video Stage Slide-Out Tools ("Swap Page")**: All 13 quick & studio stage tools integrated smoothly with single-video `Apply to Pages` protection (enabled for multi-page projects).
- **Redesigned SVG Icons & Modern Zero-Curve Video Frame**: Crisp custom SVG icons across Video Stage, Video Preview, Workspace Tools, Subtitle Studio, and Timeline Editor with centered stage emblem and sharp modern video framing.
- **Redesigned Cinema Fullscreen View**: Stacked 3-tier theater layout seating the Video Control deck cleanly **under** the Video Display (zero overlap over subtitles or video).
- **Refined Subtle-Curve Toggles & Zero Hover Jitter**: Standardized every toggle switch across Settings, Export, Cinema Intro/Outro, VoxCPM2, Chroma Key, and Audio Mixer with smooth `translate3d` transitions and removed hover-transform edge flicker app-wide.
- **Rock-Solid Sidebar & Timeline Layout**: Stable `480px` default sidebar width with locked default video display size during resize, clean stop at Video Controls, aligned `S1` / Voice Profile sizing, single-row Timeline controls (`Read Screen` & `Ducking` beside `Auto Fit`), horizontal toolbar scroll for smaller windows, crisp header separator, and clean `v1.0.6` badge alignment.

### Export Engine, Intro/Outro & VoxCPM2 Khmer Pronunciation
- **Smoother Animated Subtitle & Greenscreen Exports**: 24–30fps animated subtitle/karaoke rendering, CFR frame-rate normalization, native high-FPS FFmpeg video logo & chroma compositing, Film Grain parity, and fixed FFmpeg `lutrgb` Invert Mask crash.
- **Multi-Page Intro & Outro Precision**: Separate export applies Intro only to the first video and Outro only to the last video; Merge export places Intro once at the start and Outro once at the end with clean sequential playback.
- **VoxCPM2 Khmer Pronunciation Upgrade**: Expanded & deduplicated to 301 unique Khmer pronunciation rules with inline rule editing, SRT/ASS stripping, canonical Unicode ordering, clause chunking, and gentle final-consonant preservation.

### Database & Backend Reliability
- **Crash-Safe Atomic Database Persistence**: Atomic temp-file write + `.bak` backup recovery for bridge configuration and offline pack verification inside writable `%APPDATA%\ReiyoDubber Studio`.
- **Hardened Upstream JSON Parsing**: Safe retry & boundary extraction for CodeCraft Audio and Viral Pack API responses.

---

## Installer Verification
- **File**: `ReiyoDubber Studio Setup 1.0.6.exe`
- **Size**: 396.07 MB (415,310,398 bytes)
- **SHA-256**: `B4A9453EAFE0CF435DEC405B2C58505570AAF8AD7D0BCD9E6732A3E47CE685CD`
