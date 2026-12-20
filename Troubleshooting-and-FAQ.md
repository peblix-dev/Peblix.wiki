# Troubleshooting & FAQ

This guide covers common setup issues, local model configuration, security behavior, and frequently asked questions for **Peblix v1.0.0** on Windows 10 & 11.

---

## Troubleshooting

### 1. App Won't Launch / Blank Window (WebView2 Runtime)

Peblix uses **Tauri v2** with Microsoft Edge **WebView2** instead of bundling Chromium. Windows 11 includes WebView2 by default, but some Windows 10 machines or stripped LTSC builds may be missing it.

**Fix:**
1. Download and install the **Evergreen Standalone Installer (x64)** from Microsoft:  
   `https://developer.microsoft.com/en-us/microsoft-edge/webview2/`
2. Restart Peblix from the Start Menu or System Tray.
3. If the overlay still appears blank, right-click the **Peblix tray icon → Reload Overlay**, or update your GPU drivers.

---

### 2. Local Ollama Setup Not Connecting

1. Ensure you pulled a **vision-capable** model (text-only models cannot read Set-of-Mark annotated screenshots):
   ```powershell
   ollama pull llama3.2-vision
   ```
2. Verify Ollama is running locally:
   ```powershell
   curl http://localhost:11434/api/tags
   ```
3. In **Peblix Settings**, confirm:
   - **Base URL:** `http://localhost:11434/v1`
   - **Model Name:** exact model tag (e.g., `llama3.2-vision`)
   - **API Key:** `ollama`

---

### 3. API Key Issues & Windows DPAPI Storage

Peblix encrypts API keys locally using **Windows DPAPI** tied to your Windows user profile.
- **After switching Windows user accounts or reinstalling Windows:** Open **Settings**, re-enter your API key, and click **Save** to re-encrypt it under your current profile.
- **401 / 403 Unauthorized errors:** Check for extra spaces when pasting, verify billing/quota on your provider dashboard, and confirm the model name is valid.

---

### 4. `Esc` Abort or Hotkeys Not Triggering

- **Elevated (Administrator) Target Window:** Windows UIPI blocks non-admin apps from intercepting keys or sending input over an elevated Admin window (like Task Manager or Admin PowerShell). Switch focus to a standard window or click **Stop / Abort** on the Peblix micro-pill / System Tray menu.
- **Hotkey Conflict:** If PowerToys Run or another launcher already uses `Alt + Space`, rebind the conflicting shortcut in that app or in Peblix Settings.

---

### 5. Windows SmartScreen Warning on Installer

Because Peblix v1.0.0 is a free community open-source release without a paid EV code-signing certificate, Windows Defender SmartScreen may display *"Windows protected your PC"*.
1. Confirm you downloaded `Peblix_*_x64-setup.exe` directly from [GitHub Releases](https://github.com/peblix-dev/Peblix/releases/latest).
2. Click **More info → Run anyway** (or build from source via [[Installation & Setup|Installation-and-Setup]]).

---

### 6. Clicks Slightly Off on High-DPI / Multi-Monitor Setups

- Restart Peblix after changing Windows Display Scaling (e.g., 125% / 150%) or plugging/unplugging an external monitor.
- Keep the target window unminimized on the active monitor so Set-of-Mark UIA tagging maps coordinates accurately.

---

## Frequently Asked Questions (FAQ)

**Is Peblix really 100% free and open-source?**  
Yes. Peblix is released under the **MIT License** — no subscriptions, paywalls, or telemetry lock-in.

**Does Peblix send my screen to Peblix servers?**  
No. Peblix has no backend servers. Data goes strictly from your PC to the LLM provider you configure (or stays 100% offline with Ollama).

**Why is Peblix 10× lighter than Electron AI agents?**  
Peblix uses a native **Rust + Tauri v2** shell powered by Windows WebView2 instead of bundling Chromium, keeping idle usage around **~40–60 MB RAM** and **~0–1% CPU**.
