# Audio Remaster Studio

**Autonomous, offline AI audio restoration, neural stem separation, and lossless mastering utility for Windows 64-bit.**

* **Official Website:** [https://audioremasterstudio.coderiotlabs.com/](https://audioremasterstudio.coderiotlabs.com/)
* **Public Repository:** [https://github.com/CodeRiot-Labs/audio-remaster-studio](https://github.com/CodeRiot-Labs/audio-remaster-studio)
* **Latest Releases & Binaries:** [GitHub Releases](https://github.com/CodeRiot-Labs/audio-remaster-studio/releases)
* **Support & Issue Tracker:** [GitHub Issues](https://github.com/CodeRiot-Labs/audio-remaster-studio/issues)
* **Studio Portal:** [CodeRiot Labs](https://coderiotlabs.com/)

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Dynamic Hardware Detection & VRAM Protection](#dynamic-hardware-detection--vram-protection)
4. [System Requirements](#system-requirements)
5. [Installation (Windows 64-Bit)](#installation-windows-64-bit)
6. [User Interface & Menu Reference](#user-interface--menu-reference)
7. [Supported Audio Formats & Export Specifications](#supported-audio-formats--export-specifications)
8. [Real-World Use Cases](#real-world-use-cases)
9. [Best Practices & Restoration Workflow](#best-practices--restoration-workflow)
10. [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
11. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
12. [Privacy & Security Guarantee](#privacy--security-guarantee)
13. [Support the Project](#support-the-project)
14. [Disclaimer & Non-Commercial Notice](#disclaimer--non-commercial-notice)

---

## Overview

**Audio Remaster Studio** is a standalone Windows desktop application developed by **CodeRiot Labs** for audio engineers, archivists, musicians, and researchers. It combines local deep-learning source separation with digital signal processing (DSP) restoration and peak-safe mastering—executing every stage directly on local CPU/GPU hardware without cloud subscriptions, upload queues, file-size limits, or telemetry.

---

## Key Features

* **Multi-Stem Neural Separation:** Isolate **Vocals**, **Drums**, **Bass**, and **Other / Instrumental** tracks with phase-coherent neural models, or export a 2-stem (Vocals + Instrumental) split for rapid practice and remix workflows.
* **Spectral De-Noising & Analog Cleanup:** Suppress constant tape hiss, vinyl surface noise, electrical hum (50/60 Hz), and low-frequency rumble while preserving high-frequency transients and harmonic air.
* **De-Reverb & Room Ambience Control:** Attenuate excessive room reflections and diffuse echo from live recordings, rehearsals, and untreated vocal booths.
* **32-Bit Floating-Point Internal Pipeline:** All decoding, neural inference, gain staging, and filtering run in 32-bit IEEE floating-point precision to prevent internal clipping and quantization distortion.
* **Lossless High-Resolution Mastering:** Rebalance stem levels, apply tonal EQ shaping, and render true-peak-safe stereo masters in uncompressed 16-bit/24-bit WAV or lossless FLAC.
* **Dynamic Hardware Detection & VRAM Protection:** Automatically inspects available GPU VRAM and system RAM before inference, dynamically adjusting chunk lengths and falling back gracefully to CPU execution when needed.
* **Batch Queue Processing:** Queue multiple tracks or full album folders for unattended overnight restoration and stem extraction with deterministic output naming.
* **100% Offline & Self-Contained:** Bundled FFmpeg engine and local inference runtime require zero internet access after installation.

---

## Dynamic Hardware Detection & VRAM Protection

High-resolution neural audio separation can exhaust GPU memory on long tracks (such as live concerts or full DJ/radio sets). Audio Remaster Studio includes an adaptive memory management engine to prevent out-of-memory (OOM) crashes:

1. **Pre-Flight Hardware Telemetry:** At startup and prior to every job, the engine queries available dedicated GPU VRAM (NVIDIA CUDA / DirectML-compatible GPUs), system RAM, and logical CPU core count.
2. **Adaptive Chunking & Overlap-Add Windowing:** Instead of loading an entire 60-minute WAV file into VRAM at once, the pipeline slices audio into overlapping segments sized according to your free VRAM budget (for example, 6-second to 12-second windows on 2 GB–4 GB GPUs, scaling up on 8 GB+ GPUs).
3. **Crossfade Boundary Stitching:** Processed chunks are reconstructed using Hann/raised-cosine overlap-add crossfades, eliminating clicks, pops, or phase discontinuities at segment boundaries.
4. **Automatic Low-VRAM & CPU Fallback:**
   * If free VRAM drops below the safe threshold (`< 1.5 GB` available), the studio automatically reduces batch/segment size and clears intermediate tensors between stems.
   * If no dedicated GPU is present or VRAM is critically constrained by other applications, the engine seamlessly routes inference to multi-threaded CPU execution without aborting the queue.
5. **Thermal & Memory Guardrails:** Explicit garbage collection and tensor cache flushing run after each stem pass so multi-track batch jobs maintain a flat memory footprint.

---

## System Requirements

| Component | Minimum Specification | Recommended Specification |
| :--- | :--- | :--- |
| **Operating System** | Windows 10 (64-bit, v1909 or later) | Windows 11 (64-bit) |
| **Processor (CPU)** | Quad-core x64 processor (Intel Core i5 / AMD Ryzen 5) | 8-core+ x64 processor (Intel Core i7/i9 or AMD Ryzen 7/9) |
| **System Memory (RAM)** | 8 GB RAM | 16 GB RAM or higher |
| **Graphics (GPU)** | Integrated graphics (runs via CPU fallback) | Dedicated GPU with 4 GB+ VRAM (NVIDIA CUDA recommended) |
| **Storage** | 4 GB free disk space (SSD recommended) | 10 GB+ NVMe SSD space for temporary 32-bit PCM buffers |
| **Display** | 1280 × 720 resolution | 1920 × 1080 or higher |

---

## Installation (Windows 64-Bit)

### Step 1: Download the Official Installer
1. Navigate to the official [GitHub Releases](https://github.com/CodeRiot-Labs/audio-remaster-studio/releases) page or [https://audioremasterstudio.coderiotlabs.com/](https://audioremasterstudio.coderiotlabs.com/).
2. Download the latest Windows x64 executable (`AudioRemasterStudio-Setup-v1.0.0.exe`).

### Step 2: Verify SHA-256 File Integrity
Before running the installer, verify that the downloaded binary matches the official SHA-256 digest published on the release page and website. Open **PowerShell** in your download directory and run:

```powershell
Get-FileHash .\AudioRemasterStudio-Setup-v1.0.0.exe -Algorithm SHA256 | Format-List
```

Confirm that the 64-character hexadecimal `Hash` output matches the published checksum character-for-character.

### Step 3: Windows SmartScreen Notice (Unsigned Independent Build)
Because Audio Remaster Studio is distributed free of charge as an independent, non-commercial release without a commercial EV code-signing certificate, Windows Defender SmartScreen may display an **"Unknown publisher"** prompt on first launch:
1. Click **More info** on the SmartScreen dialog.
2. Verify that the application name is `AudioRemasterStudio-Setup-v1.0.0.exe` (matching your verified SHA-256 hash).
3. Click **Run anyway** to launch the setup wizard.

### Step 4: Complete Setup
1. Choose your destination directory (default: `C:\Program Files\CodeRiot Labs\Audio Remaster Studio` or a custom path such as `C:\AudioRemasterStudio`).
2. Complete the installation wizard and launch **Audio Remaster Studio** from the Start Menu or Desktop shortcut.

---

## User Interface & Menu Reference

### 1. File & Queue Menu
* **Add Audio Files (`Ctrl+O`):** Import single or multiple audio files into the active workspace.
* **Add Folder (`Ctrl+Shift+O`):** Recursively scan a directory for supported lossless and compressed audio files.
* **Set Output Directory:** Choose a custom export path or enable *Export next to source file* inside a dedicated `_Remastered` subfolder.
* **Clear Completed / Clear Queue:** Manage pending and finished batch jobs without deleting source files.

### 2. Separation & Restoration Engine Menu
* **Processing Mode:**
  * *Full Remaster + Stems:* Separates stems, applies restoration DSP, rebalances mix, and exports both individual stems and the final master.
  * *Stem Extraction Only:* Outputs isolated stems (`vocals`, `drums`, `bass`, `other` or `instrumental`) without altering tonal balance.
  * *Mastering & Restoration Only:* Applies de-noise, de-reverb, EQ, and loudness normalization directly to a stereo mix without stem splitting.
* **Stem Separation Model:** Select between *2-Stem (Vocals / Instrumental)* for speed and *4-Stem (Vocals / Drums / Bass / Other)* for granular remixing and rebalancing.
* **Restoration Controls:**
  * *De-Noise Strength (0–100%):* Controls broadband hiss and noise-floor attenuation.
  * *De-Reverb Amount (0–100%):* Reduces room tail and diffuse reflections.
  * *Spectral Clarity / Harmonic Exciter:* Restores dull high-end roll-off common in cassette and legacy recordings.

### 3. Mastering & Export Menu
* **Target Loudness (LUFS):** Set integrated loudness targets (`-14 LUFS` for streaming, `-11 LUFS` for dynamic rock/metal masters, or `Bypass / Original Dynamics`).
* **True-Peak Ceiling:** Configure output limiter ceiling (`-1.0 dBTP` recommended to prevent inter-sample clipping).
* **Output Format & Bit Depth:** Select `WAV (24-bit PCM)`, `WAV (16-bit PCM)`, `WAV (32-bit Float)`, `FLAC (Lossless)`, or `MP3 (320 kbps)`.
* **Sample Rate Conversion:** Keep *Original Sample Rate* or resample cleanly to `44.1 kHz`, `48 kHz`, or `96 kHz`.

### 4. Hardware & Performance Menu
* **Compute Device:** *Auto (Recommended)*, *Force GPU*, or *Force CPU*.
* **VRAM Protection Profile:** *Conservative (2 GB VRAM)*, *Balanced (4–6 GB VRAM)*, or *Maximum Throughput (8 GB+ VRAM)*.
* **Worker Threads:** Configure CPU thread allocation for FFmpeg decoding and post-processing.

### 5. Tools & Diagnostics Menu
* **Hardware Telemetry Inspector:** Displays real-time GPU model, total/free VRAM, system RAM, and active inference backend.
* **Open Processing Logs:** Opens the local execution log for troubleshooting decoding or memory warnings.
* **Verify Local Model Checksums:** Validates the integrity of installed local neural model weights.

---

## Supported Audio Formats & Export Specifications

| Category | Supported Formats & Codecs |
| :--- | :--- |
| **Lossless Input** | `.wav` (PCM 16/24/32-bit, IEEE Float), `.flac`, `.aiff` / `.aif`, `.alac` (`.m4a`) |
| **Lossy Input** | `.mp3`, `.ogg` (Vorbis), `.opus`, `.aac` / `.m4a`, `.wma` |
| **Video Container Audio Extraction** | `.mp4`, `.mkv`, `.avi`, `.mov` (automatically demuxes audio stream via bundled FFmpeg) |
| **Lossless Output** | `.wav` (16-bit, 24-bit, 32-bit Float), `.flac` (Compression Level 5–8) |
| **Compressed Output** | `.mp3` (CBR 320 kbps / VBR V0), `.ogg` (Quality 8–10) |
| **Sample Rates** | `44,100 Hz`, `48,000 Hz`, `88,200 Hz`, `96,000 Hz` |

---

## Real-World Use Cases

* **Analog Cassette & Reel-to-Reel Tape Digitization:** Remove constant tape hiss, azimuth high-frequency dullness, and low-end hum from digitized magnetic tape transfers while keeping natural vocal warmth intact.
* **Vinyl Record Restoration:** Suppress surface noise and rumble from turntable transfers and export crisp 24-bit/48 kHz or 96 kHz archival masters.
* **Live Concert & Bootleg Recording Remastering:** Separate buried vocals from stage wash, tame boomy room reverb, and rebalance drums and bass in audience or soundboard recordings.
* **Vocal & Instrumental Stem Extraction:** Generate clean acapellas or backing tracks for musician rehearsal, live performance backing tracks, or authorized remix production.
* **Spoken-Word, Podcast & Archival Interview Cleanup:** Isolate speech from background air-conditioner noise, street rumble, or echoey room acoustics.
* **Independent Catalog Remastering:** Process entire multi-track albums in batch mode with consistent loudness and tonal balance across every song.

---

## Best Practices & Restoration Workflow

Follow this non-destructive 6-stage workflow to achieve transparent restoration without over-processing:

1. **Preserve Original Masters:** Always keep untouched backups of your raw recordings in a read-only source folder (e.g., `D:\Masters\Raw\`) before processing.
2. **Start from Lossless Sources:** Whenever possible, feed uncompressed `.wav` or `.flac` captures into Audio Remaster Studio rather than low-bitrate MP3s, which already suffer from high-frequency quantization artifacts.
3. **Separate Stems Before Heavy Denoising:** For full musical mixes, run **4-Stem Separation** first. Applying de-noise and de-reverb selectively to the isolated `vocals` stem prevents dulling cymbal shimmer on the `drums` stem.
4. **Use Conservative Restoration Thresholds:** Start with **De-Noise between 20% and 40%** and **De-Reverb between 15% and 35%**. Excessive noise reduction introduces metallic "underwater" spectral artifacts.
5. **Maintain Headroom & True-Peak Safety:** Keep internal gain staging around `-6 dBFS` before final limiting and set the output limiter ceiling to **`-1.0 dBTP`** to avoid clipping when files are later played on mobile DACs or streamed.
6. **A/B Volume-Matched Comparison:** Always compare the processed output against the original file at matched perceived loudness to confirm that transient punch and stereo width were preserved.

---

## Troubleshooting & Diagnostics

| Symptom / Message | Cause | Resolution |
| :--- | :--- | :--- |
| **Processing switches to CPU automatically** | Free GPU VRAM was below `1.5 GB` or another GPU-heavy app (browser hardware acceleration, video editor, game) was active. | Close background GPU applications and select **Hardware → VRAM Protection Profile → Conservative (2 GB VRAM)**. |
| **Metallic or watery sound on cymbals/vocals** | De-noise or de-reverb strength is set too high for the signal-to-noise ratio of the track. | Lower **De-Noise** below `35%`, switch to **4-Stem** mode so drums are isolated, and re-run. |
| **Input file fails to decode** | Corrupted container header or unsupported proprietary DRM wrapper. | Re-mux the source file to standard 24-bit PCM `.wav` first, then load the `.wav` into Audio Remaster Studio. |
| **Windows SmartScreen blocks execution** | Standard Windows warning for unsigned independent open-source/freeware binaries. | Verify the SHA-256 hash in PowerShell, click **More info**, and select **Run anyway**. |

---

## Frequently Asked Questions (FAQ)

**Does Audio Remaster Studio require an internet connection?**  
No. Once installed, the application runs 100% offline. No audio files, metadata, or usage statistics are ever transmitted over the network.

**Do I need an NVIDIA graphics card to run the software?**  
No. While a dedicated GPU significantly accelerates neural stem separation, the built-in **Dynamic Hardware Detection** engine automatically runs on standard multi-core x64 CPUs when no compatible GPU is detected.

**Are there any limits on track duration or file size?**  
No. Because audio is processed locally using adaptive overlapping chunks with VRAM protection, you can process 3-minute singles or 2-hour live sets limited only by your local disk space.

**Does the app overwrite my original audio files?**  
Never. Audio Remaster Studio always writes newly rendered stems and masters to a separate output directory or a dedicated subfolder, leaving your source files untouched.

**Is Audio Remaster Studio free?**  
Yes. It is distributed completely free of charge with no subscriptions, locked features, watermarks, or advertisements.

---

## Privacy & Security Guarantee

* **Zero Cloud Processing:** Your unreleased masters, stems, and private recordings never leave your local hard drive.
* **Zero Telemetry or Tracking:** Audio Remaster Studio contains no analytics SDKs, crash-reporting beacons, license-check servers, or advertising trackers.
* **Air-Gapped Environment Ready:** Fully operational on offline studio workstations disconnected from the internet.
* **Verifiable Binary Integrity:** Every official release is accompanied by a public **SHA-256 cryptographic digest** so you can mathematically verify that your installer has not been tampered with.

---

## Support the Project

Audio Remaster Studio is developed and maintained independently by **CodeRiot Labs** and distributed free of charge. If this tool saves you time or helps restore your audio archives, consider supporting ongoing research, neural model optimization, and code-signing certificates:

* **Support / Donations:** Visit [classicvideoenhancer.coderiotlabs.com](https://classicvideoenhancer.coderiotlabs.com) to contribute via PayPal.
* **Star & Share:** Star the official repository at [https://github.com/CodeRiot-Labs/audio-remaster-studio](https://github.com/CodeRiot-Labs/audio-remaster-studio) to help other audio restorers discover the project.
* **Report Bugs & Feature Requests:** Open an issue on [GitHub Issues](https://github.com/CodeRiot-Labs/audio-remaster-studio/issues) or submit feedback directly via [https://audioremasterstudio.coderiotlabs.com/#contact](https://audioremasterstudio.coderiotlabs.com/#contact).

---

## Disclaimer & Non-Commercial Notice

**Audio Remaster Studio** is an independent, non-commercial software project created by **CodeRiot Labs** for audio preservation, research, and technical exploration. The software is provided **"as-is"**, without warranties of any kind, express or implied. Users are solely responsible for ensuring they hold the appropriate rights or permissions for any audio recordings they process.