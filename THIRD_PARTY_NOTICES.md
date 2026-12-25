# Third-Party Open-Source Software Notices

**Product:** GrozzWhisper (`Grozzen Software`)  
**Applies to:** GrozzWhisper Windows Desktop & Core Libraries

GrozzWhisper incorporates and statically links open-source software components listed below. We gratefully acknowledge the authors and contributors of each project. Unless modified separately (none of these upstream components are relicensed as proprietary), each component remains governed by its respective license terms.

---

## 1. Media & Speech Recognition

### `symphonia` (`0.6.1`)
- **License:** Mozilla Public License 2.0 (`MPL-2.0`)
- **Role:** Pure-Rust audio container demuxing and codec decoding (`WAV`, `PCM`, `ADPCM`, `MP3`, `MP4`/`M4A` ISO-BMFF, `AAC`, `ALAC`, `FLAC`, `OGG` Vorbis).
- **MPL-2.0 Notice:** Source code for unmodified `symphonia` crates is available from upstream Rust crate repositories (`crates.io` / `github.com/pdeljanov/Symphonia`) under the Mozilla Public License, v. 2.0 (`https://mozilla.org/MPL/2.0/`). GrozzWhisper uses unmodified `symphonia 0.6.1` from crates.io.

### `whisper.cpp` & `ggml`
- **License:** MIT License (`Copyright (c) 2023-2026 The ggml authors`)
- **Role:** Offline speech-to-text inference engine using bundled Multilingual Whisper Base model.

### `hound` (`3.5.1`)
- **License:** Apache License 2.0 (`Apache-2.0`)
- **Role:** WAV PCM verification and audio fixture utilities.

---

## 2. Document, PDF & Office Export Libraries

### `pdf-extract` (`0.12.1`)
- **License:** MIT License
- **Role:** Local digital PDF text extraction.

### `lopdf` (`0.42.0`)
- **License:** MIT License
- **Role:** Local PDF object/page inspection and digital vs. scanned page classification.

### `zip` (`9.9.0`) & `quick-xml` (`0.42.0` / `0.41.0`)
- **License:** MIT License
- **Role:** Local Microsoft Word (`.docx`) archive and OpenXML generation.

---

## 3. Desktop Shell, Windows Runtime & Data Storage

### `tauri` (`2.13.1`) & `@tauri-apps/api` (`2.9.0`)
- **License:** `Apache-2.0 OR MIT`
- **Role:** Cross-platform WebView2 desktop host and typed IPC shell.

### `windows` (`0.62.2` — `windows-rs`)
- **License:** `MIT OR Apache-2.0`
- **Role:** Official Microsoft Rust bindings for Windows 11 APIs (`GetCurrentPackageFullName`, `SHGetKnownFolderPath`, DPAPI `CryptProtectData`/`CryptUnprotectData`, WinRT `Windows.Data.Pdf`, and WinRT `Windows.Media.Ocr`).

### `rusqlite` (`0.43.0`) & bundled SQLite
- **License:** MIT License (`rusqlite`) / Public Domain (`SQLite`)
- **Role:** Embedded local persistence database and FTS5 full-text search index.

### `rfd` (`0.17.2`)
- **License:** MIT License
- **Role:** Native Windows file open, folder browse, and export save dialogs.

### `tokio` (`1.54.2`), `reqwest` (`0.13.5`), `serde` (`1.0.230`), `serde_json` (`1.0.157`), `sha2` (`0.10.9` / `0.11.3`)
- **License:** `MIT` (`tokio`) and `MIT OR Apache-2.0` (`reqwest`, `serde`, `serde_json`, `sha2`)
- **Role:** Local async task scheduling, opt-in user-initiated provider HTTP client, structured serialization, and file SHA-256 verification.

---

## 4. License Text Summary

- **MIT License:** Permission is hereby granted, free of charge, to any person obtaining a copy of the software and associated documentation files to deal in the software without restriction, subject to retaining copyright and permission notices. Provided "AS IS", without warranty of any kind.
- **Apache License 2.0:** Licensed under Apache License, Version 2.0 (`https://www.apache.org/licenses/LICENSE-2.0`); distributed on an "AS IS" BASIS without warranties or conditions.
- **Mozilla Public License 2.0 (`MPL-2.0`):** Weak file-level copyleft (`https://www.mozilla.org/en-US/MPL/2.0/`); larger proprietary works may include unmodified `MPL-2.0` files provided attribution and `MPL-2.0` notice obligations are preserved.
