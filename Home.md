# Welcome to the Peblix Wiki

**Peblix** is a free, open-source, ultra-lightweight (~45 MB RAM) vision-guided AI desktop companion for Windows 10 & 11, built with **Tauri v2 (Rust)** and a **Python FastAPI** Set-of-Mark vision sidecar.

---

## Quick Navigation

- **Official Website & Live Demo:** [peblix-dev.github.io/Peblix](https://peblix-dev.github.io/Peblix/)
- **Latest Windows Installer (`.exe`):** [GitHub Releases](https://github.com/peblix-dev/Peblix/releases/latest)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/peblix-dev/Peblix/issues)

---

## Getting Started (Users)

1. Download the latest `Peblix_*_x64-setup.exe` from [Releases](https://github.com/peblix-dev/Peblix/releases/latest).
2. Run the installer and open **Settings** from the Windows System Tray.
3. Configure your own API key (**Gemini**, **OpenAI**, or **Local Ollama**) — keys are stored locally and encrypted with **Windows DPAPI**.
4. Use global hotkeys anywhere on Windows:
   - `Alt + Space` — Toggle Voice / Command Bar
   - `Alt + H` — Show / Hide Floating Companion Overlay
   - `Esc` — Instantly Pause or Abort active agent tasks

---

## Architecture Overview

Peblix runs an autonomous **Observe → Reason → Act → Verify** loop:
1. **Observe:** Captures the active viewport and tags up to 85 UIA elements using Set-of-Mark (SoM).
2. **Reason:** Sends visual + structural context to your configured LLM to plan the next atomic step.
3. **Act:** Verifies foreground window focus and safety gates before executing clicks, typing, or hotkeys.
4. **Verify:** Confirms UI state changes or pauses inline with `ask_user` if clarification is needed.

---

## Roadmap

- [x] v1.0.0 — Initial Windows 10/11 release (4 characters × 8 live states, SoM Vision, DPAPI BYOK)
- [ ] Custom voice wake-word & offline Whisper STT option
- [ ] Community character & theme pack loader
- [ ] Multi-step workflow macros & task history viewer