# GrozzWhisper Desktop — Official Public Releases

**100% Offline AI Transcription — Your Audio. Your Words. Your Control.**

GrozzWhisper is a local-first Windows desktop application by **Grozzen Software** that transcribes audio, video, Zoom/meeting audio, and documents locally on your PC — **with zero cloud uploads and zero recurring subscription.**

---

## Install Now (Windows 10 / 11 x64)

### Option 1 — Microsoft Store (Recommended · Zero SmartScreen Prompt)
- **Official Microsoft Store Listing:** https://apps.microsoft.com/detail/9mz60w361hkw
- Signed directly by the Microsoft Store (`Imam.GrozzWhisperDesktop`), installs cleanly with automatic Store updates and zero Windows SmartScreen warnings.

### Option 2 — Direct Standalone Setup Installer (GitHub Releases)
- **Latest Release Page:** https://github.com/hellomockiva-cmd/grozzwhisper-releases/releases/latest
- **Direct Free Edition Installer (`v0.3.2-live`):** [GrozzWhisper_0.3.2-live_x64-setup.exe](https://github.com/hellomockiva-cmd/grozzwhisper-releases/releases/download/v0.3.2-live/GrozzWhisper_0.3.2-live_x64-setup.exe)
- **Bundled Offline Speech Model:** Includes `ggml-base.bin` (Multilingual Whisper Base) ready to use right after installation.

---

## Free Edition vs. GrozzWhisper Pro

- **Free Edition (Microsoft Store & Direct Installer):** Core offline transcription (Whisper Tiny / Base), immutable Original & Clean editable layers, Digital PDF extraction, offline search, and local `TXT`, `SRT`, and `VTT` exports at no cost.
- **GrozzWhisper Pro (Paid One-Time License Key):** Unlocks Whisper Small & higher-accuracy models, Batch Processing & Folder Scanning, **System Audio Loopback (Zoom / Meeting / YouTube recording)**, Speaker Identification (Diarization), Document & Image OCR, all 8 exports (`Word .docx`, `PDF`, `Markdown`, `CSV`, `JSON`), AI Assistant / AI Connections (Ollama, LM Studio, BYOK), and the Video Workspace. Get the **Founder's Edition ($34.99 · limited to 25 seats)** at https://hellomockiva.gumroad.com/l/grozzwhisper-pro-founders — your offline `VOX1` license key arrives via checkout email within 24 hours and activates inside **Settings → License**.

---

### Verify Direct `.exe` Download Checksum (`SHA-256`)

After downloading `GrozzWhisper_0.3.2-live_x64-setup.exe`, verify its integrity in PowerShell:

```powershell
Get-FileHash .\GrozzWhisper_0.3.2-live_x64-setup.exe -Algorithm SHA256
```

Expected SHA-256 (`v0.3.2-live`):
`87FBDF0BFE63570EC87D0373187755A0B526CBA7F6E6E2B975B6B7F5212DE3D0`

### Note on Windows SmartScreen (Direct `.exe` Only)

Installing via the [Microsoft Store](https://apps.microsoft.com/detail/9mz60w361hkw) does **not** show a SmartScreen warning. On the direct GitHub `.exe` installer (currently unsigned), if Windows Defender SmartScreen displays *"Windows protected your PC"*:

1. Click **More info**
2. Click **Run anyway**

*(You can verify the exact SHA-256 checksum against `SHA256SUMS.txt` on the Releases page before running the standalone `.exe`.)*

---

## System Requirements

- Windows 10 (version 19041+) or Windows 11 (64-bit / `x64`)
- WebView2 Runtime (automatically verified during installation)

---

## Privacy & Open-Source Attribution

- All audio files, transcripts, and workspace databases (`%APPDATA%\com.voxora.desktop`) are stored strictly locally on your computer.
- See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for open-source licenses (`whisper.cpp`, `symphonia`, `tauri`, `rusqlite`, etc.).
