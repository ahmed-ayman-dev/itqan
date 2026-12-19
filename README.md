# Itqan (إتقان) — Offline-First Spaced Repetition & Study Notes App

**Itqan** (*"From Mistake to Mastery"*) is a 100% offline, RTL-first Android study companion built with **Flutter**, **Native Kotlin (`MethodChannel`)**, and **SQLite v7**. Students log mistakes, attach photos/audio/PDFs, split exam PDFs straight into flashcards, review with an **SM-2 Spaced Repetition engine**, and generate structured **AI study-plan prompts**—all with **zero network access**.

![Flutter](https://img.shields.io/badge/Flutter-3.x%20%2F%20Dart-02569B?logo=flutter&logoColor=white)
![Kotlin](https://img.shields.io/badge/Native-Kotlin%20MethodChannel-7F52FF?logo=kotlin&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite%20v7-003B57?logo=sqlite&logoColor=white)
![Network](https://img.shields.io/badge/INTERNET%20Permission-0%20(100%25%20Offline)-00C853)
![Android](https://img.shields.io/badge/Android%2016%20(API%2036)-16%20KB%20Ready-3DDC84?logo=android&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-106%20Passing-brightgreen)

---

## Engineering Highlights

- **Zero-Network Privacy (`0 INTERNET` & Zero Broad Media Permissions)**
  - Verified via `aapt2 dump permissions`: **`0`** `INTERNET`, **`0`** `READ_MEDIA_IMAGES`, **`0`** `READ_MEDIA_AUDIO`, and **`0`** legacy external-storage permissions.
  - Uses Android's **Photo Picker** and **Storage Access Framework (`ACTION_OPEN_DOCUMENT`)** exclusively, with `android:allowBackup="false"` and `android:usesCleartextTraffic="false"`.
- **Native Kotlin `PdfRenderer` Engine (`0 KB` Third-Party `.so` Bloat)**
  - Built directly on `android.graphics.pdf.PdfRenderer` over a dedicated `MethodChannel` (`com.daftar.akhtai/pdf_renderer`)—guaranteed **16 KB page-size alignment** for Android 16 (API 36).
  - Serializes rendering per document via a single-thread `ExecutorService` + `ReentrantLock`, renders onto a white canvas with strict `try / finally` recycling, and enforces a bounded **20-file LRU disk cache**.
  - Isolates password-protected PDF support inside an `@RequiresApi(35)` helper (`android.graphics.pdf.LoadParams`) with graceful fallback messaging on API 24–34. Passwords remain strictly in RAM.
- **2-Mode PDF-to-Questions Splitter**
  - **Batch Page-per-Question**: Lazy thumbnail grid with range selection (`1-5, 8, 12-14`) and sequential high-res (`≤ 2048 px`) export with live progress and cancel support.
  - **Rapid Multi-Crop**: Interactive crop rectangle overlay with live extracted-question counter and optional pairing as an answer image to the previous question.
- **Offline AI Performance Report Generator**
  - Generates structured bilingual Markdown study prompts locally combining SM-2 mastery stats, mistake reasons, struggling tags, **personal study notes** (scoped to one or all subjects), and optional **attachment summaries** (image counts & PDF filenames).
- **Cross-Device Atomic `.ZIP` Backup & Restore**
  - Uses `PRAGMA wal_checkpoint(TRUNCATE)` before snapshotting SQLite, runs compression/extraction in background isolates, and guards against **Zip Slip** path traversal, **Zip Bombs**, invalid SQLite headers, and disallowed file extensions.
  - Stores and normalizes all media paths as **relative paths** under `media/` (`media/images/`, `media/audio/`, `media/pdfs/`) via `MediaPathResolver`, seamlessly migrating legacy absolute paths when restoring on a different Android device.
- **Release Hardening**
  - Built with **R8 minification**, **resource shrinking**, `@Keep` rules for native `MethodChannel` bridges, and Dart **`--obfuscate --split-debug-info`**.
  - **SM-2 Spaced Repetition**, auto-directional **RTL/LTR** Arabic/English/German text detection, distraction-free Note Read Mode with full-screen 5× zoom gallery, and **106 passing unit/security tests**.

---

## Screenshots Gallery

| Home Dashboard | Clean Note Read Mode + PDF | Native PDF Viewer | PDF-to-Questions Splitter | Offline AI Report |
| :---: | :---: | :---: | :---: | :---: |
| ![Home Dashboard](docs/screenshots/01_home_dashboard.png) | ![Note Viewer with PDF](docs/screenshots/02_note_viewer_pdf.png) | ![Native PDF Viewer](docs/screenshots/03_pdf_viewer.png) | ![PDF Question Importer](docs/screenshots/04_pdf_question_importer.png) | ![Offline AI Report](docs/screenshots/05_ai_report.png) |

---

## Architecture Overview

```text
lib/
├── core/          # SM-2 engine, RTL/LTR detection, image processing, focus timer, logger, reminders
├── data/          # AppDatabase (SQLite v7), BackupService, MediaPathResolver, MediaService, PdfService, AiReportService
├── state/         # Provider-based AppState (theme, tracks, full-image mode, stats)
└── ui/            # RTL Material 3 screens (Home, Subjects/Tabs, Notes Viewer/Editor, PDF Viewer, Question Importer, Review, AI Report, Settings)
android/.../kotlin/
├── MainActivity.kt        # Registers MethodChannel bridge lifecycle
├── PdfRendererBridge.kt   # Serialized native PdfRenderer + LRU cache + crop exporter (@Keep)
└── PdfPasswordHelper.kt   # @RequiresApi(35) LoadParams password isolation (@Keep)
```

---

## Download & Try

Pre-built obfuscated Android Release APKs (`v2.4.4`, `versionCode 2102`, Android 7.0 – Android 16) are distributed via **GitHub Releases**:

- **Lean Phone Build (`arm64-v8a`)**: `itqan-2.4.4-arm64-v8a.apk` — recommended for modern Android phones.
- **Universal Build (All ABIs)**: `itqan-2.4.4.apk` — compatible with all physical devices and x86_64 emulators.

### Build from Source

```bash
flutter pub get
flutter analyze --fatal-infos --fatal-warnings
flutter test
flutter build apk --release --obfuscate --split-debug-info=build/app/outputs/symbols
```

---

## License

Copyright (c) 2026 Ahmed Ayman. **All Rights Reserved.** See [LICENSE](LICENSE) for details.
