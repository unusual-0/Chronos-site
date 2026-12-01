# Chronos

> Clock, Timer, Pomodoro Focus & Music Player — a fast, offline-ready PWA. Pure static HTML, no build step.

[![Live Demo](https://img.shields.io/badge/Demo-Live%20Website-brightgreen?style=for-the-badge&logo=googlechrome)](https://unusual-0.github.io/clock/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center"><img src="icons/icon-512.png" width="128" alt="Chronos icon"></p>

## Features
- **World Clock** — analog + digital, searchable time zones
- **Alarms** — repeat days, toggles, Web Audio alerts
- **Stopwatch** — drift-free timing with lap tracking
- **Timer** — quick presets and a live progress ring
- **Focus (Pomodoro)** — work / break / long-break cycles
- **Music player** — local playback with a floating mini widget
- **Mini / Picture-in-Picture mode**, light & dark themes
- **Installable PWA** with offline support

## Run locally
```bash
python -m http.server 8000
# open http://localhost:8000
```
(Serve it — opening the file directly disables the service worker.)

## Deploy to GitHub Pages
1. Upload all files to the repo root.
2. Settings → Pages → Source: **GitHub Actions** (workflow included) or **Deploy from branch** → `main` / root.

## Project structure
```
index.html          app (HTML, CSS, JS in one file)
manifest.json       PWA manifest
sw.js               service worker (offline cache)
favicon.*, icons/   app icons
```

## Credits
- **Design & development:** [Minhaz (Unusual)](https://github.com/unusual-0)
- **AI assistance:** built with AI-assisted tools — [Claude](https://claude.ai) by Anthropic (packaging, GitHub Pages setup, PWA fixes) and Google Gemini / Antigravity
- **App icon:** AI-generated with Google Gemini
- **Fonts:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) — SIL Open Font License

## Legal
- [License (MIT)](LICENSE)
- [Privacy Policy](PRIVACY.md)
- [Terms of Service](TERMS.md)

© 2026 Minhaz (Unusual)
