<div align="center">

<img src="milo.webp" alt="Milo Logo" width="160" />

# Milo

**A blazingly fast, lightweight, and minimal music player built with Rust.**

[![Built with Rust](https://img.shields.io/badge/Built%20with-Rust-F74C00?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Development-FF6B35?style=for-the-badge)](#roadmap)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20Android-222222?style=for-the-badge)](#installation)
<br />

[Features](#-features) •
[Why Milo?](#-why-milo) •
[Installation](#-installation) •
[Usage](#-usage) •
[Architecture](#-architecture) •
[Roadmap](#-roadmap) •
[Contributing](#-contributing)

</div>

---

## ✨ About

**Milo** is a native desktop music player engineered for people who love music but hate bloated Electron apps eating half their RAM. Written from the ground up in **Rust**, Milo delivers instant startup, buttery-smooth playback, and a clean, distraction-free interface — all wrapped around a cozy orange aesthetic.

> *No bloated webviews. No unnecessary background processes. Just pure music.*

---

## 🚀 Features

- **🪶 Ultra-Lightweight Footprint** — Minimal CPU and RAM usage so your games, editors, and browsers keep running at full speed.
- **⚡ Instant Startup** — Launches in milliseconds with zero lag.
- **🎧 Gapless Playback & Queue Management** — Smooth transitions between tracks with full shuffle, repeat, and queue control.
- **🎨 Warm Minimal UI** — Clean, distraction-free dark interface accented with Milo's signature warm orange (`#F74C00`).
- **⌨️ Keyboard-First Navigation** — Control playback, search tracks, and jump between playlists without ever leaving your keyboard.
- **🔊 Local & Streaming Ready** — Designed to play smoothly with responsive seek, volume normalization, and media key integration.
- **🖥️ Cross-Platform** — Built natively for Windows, Linux, and macOS.
- **🧩 System Tray & Media Keys** — Works seamlessly in the background with native OS media controls.

---

## 📊 Why Milo?

| Metric | Typical Web/Electron Player | **Milo (Rust)** |
| :--- | :---: | :---: |
| **Idle RAM Usage** | ~400 – 900 MB | **< 40 MB** *(target)* |
| **Startup Time** | 2 – 5 seconds | **< 200 ms** *(target)* |
| **Binary Size** | 150+ MB | **~15 MB** *(target)* |
| **CPU Usage (Idle)** | 2% – 6% | **~0.1%** |

*(Benchmarks are design targets during active development and will be updated with real-world measurements on release.)*

---

## 📦 Installation

### Build from Source

Make sure you have [Rust & Cargo](https://rustup.rs/) installed (1.80+ recommended).

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)
