# Nyxon Launcher

**Cross-platform desktop automation launcher** — free, local, no account required.

Organize files, clean your system, convert PDFs, extract text from images, find duplicates, generate passwords, and more — all from one dark, fast desktop app.

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-blue)
![Version](https://img.shields.io/badge/version-1.2.0-purple)
![License](https://img.shields.io/badge/license-Free%20to%20use-green)

---

## Download

Get the latest release from GitHub:

**[→ Download Nyxon Launcher v1.2.0](https://github.com/nyxonhello-hue/Nyxon-Launcher/releases/latest)**

| Platform | File |
|----------|------|
| Windows  | `Nyxon-Launcher-Setup-1.2.0.exe` (installer) or `.exe` (portable) |
| Linux    | `Nyxon-Launcher-1.2.0.AppImage` or `.deb` |

macOS support is planned.

---

## What it does

Nyxon Launcher ships with **31 automations**, all unlocked:

### File Management
- **File Organizer** — Sort a messy folder into Images, Documents, Videos, etc.
- **Bulk Renamer** — Rename many files at once with a pattern
- **Duplicate Detector** — Find (and optionally remove) exact duplicate files
- **Auto Backup** — Backup to local folder, external drive, Google Drive, or Dropbox
- **PDF ↔ Image** — Convert between PDF and images
- **PDF Merge / Protect** — Merge PDFs or add watermark + password
- **Image to Text (OCR)** — Extract text from photos offline
- **Large File Finder** — See what’s actually eating your disk space
- **File Splitter / Compressor** — Split or compress files

### System
- **System Flush** — Clear temp files, cache, and trash
- **Startup Manager** — See and control startup apps
- **DNS Cleaner** — Flush DNS cache
- **Clipboard History** — Keep a searchable clipboard history

### Network & Web
- **Internet Checker** — Quick connectivity + latency check
- **Web Scraper** — Pull data from pages with CSS selectors
- **Launch Workspace** — Open a set of URLs in one click
- **Password Generator** — Strong passwords, local only

### Business & extras
- Invoice helper, expense tracker, QR codes, media converter, video compressor, feedback & contact tools, and more.

Everything runs **locally** on your machine. No account. No subscription.

---

## Quick start

1. Download the installer or AppImage for your OS  
2. Run it  
3. Use **Quick Launch** on the dashboard, or browse categories  
4. Press `Ctrl+K` anytime to search automations  

---

## Run from source

```bash
git clone https://github.com/nyxonhello-hue/Nyxon-Launcher.git
cd Nyxon-Launcher
npm install
npm start
```

Requires **Node.js 20+**.

### Build installers

```bash
npm run build:win     # Windows
npm run build:linux   # Linux AppImage + deb
npm run build:mac     # macOS (when supported)
```

---

## Privacy

- Automations run on your device  
- No account or sign-in required  
- Optional cloud backups (Google Drive / Dropbox) only after you connect them  
- Basic anonymous usage events may be sent to improve the app; the app works fully offline for core tools  

---

## Roadmap

- macOS builds  
- More automations based on feedback  
- Optional plugins / custom scripts  

---

## Feedback & contact

Use **Contact Nyxon** or **Rate Nyxon** inside the app, or open an issue on this repository.

---

**Nyxon** — Built in the dark. Ready for the future.
