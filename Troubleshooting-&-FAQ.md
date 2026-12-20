# Troubleshooting & FAQ

This guide covers common setup issues, local model configuration, security behavior, and frequently asked questions for **Peblix v1.0.0** on Windows 10 & 11.

---

## Troubleshooting

### 1. App Won't Launch / Blank Window (WebView2 Runtime)

Peblix uses **Tauri v2** with Microsoft Edge **WebView2** instead of bundling Chromium. Windows 11 includes WebView2 by default, but some Windows 10 machines or stripped LTSC builds may be missing it.

**Fix:**
1. Download and install the **Evergreen Standalone Installer (x64)** from the official Microsoft WebView2 page:  
   `https://developer.microsoft.com/en-us/microsoft-edge/webview2/`
2. Restart Peblix from the Start Menu or System Tray.
3. If the overlay still appears blank, right-click the **Peblix tray icon → Reload Overlay**, or confirm your GPU drivers are up to date.

---

### 2. Local Ollama Setup Not Connecting

Peblix supports local, offline LLMs via **Ollama**'s OpenAI-compatible API endpoint.

**Recommended Setup:**
1. Install Ollama for Windows and pull a vision-capable model (required for Set-of-Mark screen analysis), for example:
   ```powershell
   ollama pull llama3.2-vision