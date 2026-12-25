# GrozzWhisper Desktop — Official Public Releases

**100% Offline AI Transcription — Your Audio. Your Words. Your Control.**

GrozzWhisper is a local-first Windows desktop application that transcribes audio, video, Zoom/meeting audio, and documents using bundled Whisper AI — **completely offline, with zero cloud uploads and zero subscription fees.**

---

## Download (Windows 10 / 11 x64)

- **Latest Release Page:** https://github.com/hellomockiva-cmd/grozzwhisper-releases/releases/latest
- **Direct Installer (`v0.3.2-live`):** [GrozzWhisper_0.3.2-live_x64-setup.exe](https://github.com/hellomockiva-cmd/grozzwhisper-releases/releases/download/v0.3.2-live/GrozzWhisper_0.3.2-live_x64-setup.exe)
- **Bundled Offline Speech Model:** Includes `ggml-base.bin` (Multilingual Whisper Base) ready to use right after installation.

### Verify Download Checksum (`SHA-256`)

After downloading `GrozzWhisper_0.3.2-live_x64-setup.exe`, verify its integrity in PowerShell:

```powershell
Get-FileHash .\GrozzWhisper_0.3.2-live_x64-setup.exe -Algorithm SHA256
```

Expected SHA-256 (`v0.3.2-live`):
`87FBDF0BFE63570EC87D0373187755A0B526CBA7F6E6E2B975B6B7F5212DE3D0`

### Note on Windows SmartScreen

This direct NSIS installer is currently **unsigned** while the Microsoft Store public release completes Store certification. If Windows Defender SmartScreen displays *"Windows protected your PC"*:

1. Click **More info**
2. Click **Run anyway**

*(You can verify the exact SHA-256 checksum against `SHA256SUMS.txt` on the Releases page before running the installer.)*

---

## Key Features (`v0.3.2-live`)

- **100% Offline Whisper Transcription:** Audio and video stay strictly on your machine.
- **Live Transcription (Mic & System/YouTube/Zoom Audio):** Speech preprocessing + Silero VAD gating, `480ms` overlap context, duplicate-prefix cleanup, non-speech hallucination filtering, and stable auto-detected language locking.
- **Video Theater:** Built-in video player with synchronized scrolling transcript/subtitles.
- **Zoom & Meeting Conversation View:** Organized speaker/dialogue layout for recorded meetings.
- **Documents & OCR:** Local PDF text extraction and Windows OCR support, searchable via embedded SQLite FTS5.

---

## System Requirements

- Windows 10 (version 19041+) or Windows 11 (64-bit / `x64`)
- WebView2 Runtime (automatically verified during installation)

---

## Privacy & Open-Source Attribution

- All audio files, transcripts, and workspace databases (`%APPDATA%\com.voxora.desktop`) are stored strictly locally on your computer.
- See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for open-source licenses (`whisper.cpp`, `symphonia`, `tauri`, `rusqlite`, etc.).
