<p align="center"><img src="screenshots/logo.png" alt="Flipwheel" width="128"></p>

<h1 align="center">Flipwheel</h1>
<h3 align="center">Select. Press. Pick.</h3>
<p align="center">A Windows app that converts the file you have selected, from a wheel that opens at your cursor.</p>

> **This is a showcase.** The source code is private. The pictures show the app's real wheel over a drawn sample folder.

<p align="center"><img src="screenshots/wheel.jpg" alt="The Flipwheel radial menu open over a folder, offering seven formats for a PNG file" width="900"></p>

## How it works

1. Select one file or several, in a folder or on the Desktop.
2. Press the hotkey (Ctrl+Alt+C, changeable).
3. Point at a format, like tilting a controller stick, or press its number. The new file appears next to the original.

| Point and click | Only what that file can become | Done |
|---|---|---|
| ![Pointing at PDF](screenshots/pick-pdf.jpg) | ![A sound file offering MP3, M4A and FLAC](screenshots/audio.jpg) | ![The wheel saying the file was saved](screenshots/saved.jpg) |

## What converts

| From | To |
|---|---|
| JPG, PNG, WEBP, BMP, GIF, TIFF, ICO, HEIC | JPG, PNG, WEBP, BMP, GIF, TIFF, ICO, PDF |
| Several pictures | one PDF |
| PDF | a picture per page, or Word |
| Word, RTF, TXT, PowerPoint | PDF |
| Excel | PDF, CSV, JSON |
| CSV, JSON | Excel, CSV, JSON |
| Markdown | web page |
| Audio | MP3, WAV, M4A, FLAC |
| Video | MP4, MP3 |

## Private by design

- Files are converted on your own computer. Nothing is uploaded.
- No account, no server, no running cost.
- The original is never changed or overwritten.
- Account and phone numbers keep their leading zeros and every digit.

## How it fits together

```mermaid
flowchart LR
    K[Hotkey] --> S[Read the files selected<br>in Explorer or Desktop]
    S --> W[Glass wheel at the cursor]
    W --> C{Convert}
    C --> P[Pictures, PDF, tables<br>Rust]
    C --> M[Audio, video, PDF pages<br>built into Windows]
    C --> O[Documents<br>your own Microsoft Office]
```

## Facts

| | |
|---|---|
| Runs on | Windows 10 and 11 |
| Built with | Tauri, Rust, TypeScript |
| Installer | About 3 MB |
| Tested | Automated tests for pictures, PDF, tables, audio, video, Word and Excel |
| Status | Working app, used by its maker on one computer. PDF to Word, PowerPoint and HEIC not yet verified |
| Needs | Microsoft Office for Word, Excel and PowerPoint conversions |
| Does not | Edit or compress files, open password-protected files, or run on Mac or phones |
| Source | Private |

---

Copyright © 2027 Khushal. All rights reserved.
