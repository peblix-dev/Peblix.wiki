<p align="center">
  <img src="https://peblix-dev.github.io/Peblix/Peblix-Website-Assets/peblix-hero-banner.jpg" alt="Peblix — Free & Open-Source Windows AI Desktop Companion" width="100%" />
</p>

# Welcome to the Peblix Wiki

**Peblix** is a 100% free, open-source, ultra-lightweight AI desktop companion built specifically for **Windows 10 & 11**. Powered by a native **Tauri v2 (Rust)** shell and a **Python FastAPI** vision sidecar, Peblix lets you control your PC using natural voice or text — while idling at **~40–60 MB RAM** and **~0–1% CPU**.

---

## Core Highlights

| Feature | Details |
| :--- | :--- |
| **Native Footprint** | ~40–60 MB idle RAM, ~0–1% idle CPU via Windows WebView2 (10× lighter than Electron agents) |
| **Vision-Guided Engine** | Set-of-Mark (SoM) tags up to 85 viewport-prioritized UIA elements with normalized coordinate fallback |
| **Safety-First Control** | Foreground focus guard, destructive action confirmation gate, and instant `Esc` abort |
| **Local-First Privacy (BYOK)** | Bring your own **Gemini**, **OpenAI**, or **Local Ollama** endpoint — encrypted locally via Windows DPAPI |
| **Interactive Replies** | Pauses and asks you inline via `ask_user` instead of guessing blindly |
| **Expressive Companions** | 4 desktop characters (`Pearl Bot`, `Aero Orb`, `Cyber Cat`, `Mini Dot`) × 8 live reactive states |

---

## Documentation Index

1. **[[Installation & Setup|Installation-and-Setup]]** — Installing the Windows `.exe`, configuring Gemini/OpenAI/Ollama, and building from source.
2. **[[Architecture & Safety|Architecture-and-Safety]]** — Deep dive into Tauri v2, Set-of-Mark Vision, the Observe → Reason → Act → Verify loop, and DPAPI encryption.
3. **[[Characters & Shortcuts|Characters-and-Shortcuts]]** — Switching characters, understanding all 8 live states, and mastering global hotkeys.
4. **[[Troubleshooting & FAQ|Troubleshooting-and-FAQ]]** — Fixing WebView2, Ollama connections, DPAPI keys, SmartScreen warnings, and multi-monitor DPI scaling.
5. **[[Contributing & Roadmap|Contributing-and-Roadmap]]** — How to contribute PRs, report bugs, and view upcoming milestones.

---

## Official Links

- **Live Website & Interactive Demo:** [peblix-dev.github.io/Peblix](https://peblix-dev.github.io/Peblix/)
- **Download Latest Installer:** [GitHub Releases](https://github.com/peblix-dev/Peblix/releases/latest)
- **Source Code:** [peblix-dev/Peblix](https://github.com/peblix-dev/Peblix)
