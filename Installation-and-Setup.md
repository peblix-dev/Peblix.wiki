# Installation & Setup

Get **Peblix v1.0.0** running on Windows 10 or Windows 11 in under 60 seconds.

---

## System Requirements

- **OS:** Windows 10 (64-bit, build 1903+) or Windows 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11; [download here](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) if missing on Windows 10)*
- **AI Provider:** Any **Google Gemini**, **OpenAI**, or **Local Ollama** (vision-capable) endpoint

---

## Option 1: Windows Installer (Recommended)

1. Download the latest `Peblix_*_x64-setup.exe` from [GitHub Releases](https://github.com/peblix-dev/Peblix/releases/latest).
2. Run the installer. *(If Windows SmartScreen appears, click **More info â†’ Run anyway** â€” see [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] for details.)*
3. Launch **Peblix** from the Start Menu. Its icon will appear in your **Windows System Tray**.
4. Right-click the tray icon â†’ **Settings** and configure your AI provider.

---

## Configuring Your AI Provider (BYOK)

Peblix does not lock you into any subscription or proxy server. Your API keys are encrypted locally on your PC using **Windows DPAPI**.

### Google Gemini
- **Provider:** `Gemini`
- **API Key:** Paste your Gemini API key from Google AI Studio
- **Recommended Model:** Vision-capable Gemini Flash or Pro model

### OpenAI
- **Provider:** `OpenAI`
- **API Key:** Paste your OpenAI API key (`sk-...`)
- **Recommended Model:** Vision-capable GPT-4o / GPT-4.1 series model

### Local Ollama (100% Offline & Free)
1. Install Ollama for Windows and pull a vision-capable model:
   ```powershell
   ollama pull llama3.2-vision
   ```
2. Verify Ollama is running:
   ```powershell
   curl http://localhost:11434/api/tags
   ```
3. In **Peblix Settings**:
   - **Provider:** `Ollama / OpenAI-Compatible`
   - **Base URL:** `http://localhost:11434/v1`
   - **Model Name:** `llama3.2-vision` *(or your installed vision model tag)*
   - **API Key:** `ollama` *(non-empty placeholder)*

---

## Option 2: Build & Run from Source (Developers)

### Prerequisites
- **Node.js** (v18+ LTS)
- **Rust & Cargo** (`rustup`)
- **Python** (3.10+)

### Steps
```powershell
# 1. Clone the repository
git clone https://github.com/peblix-dev/Peblix.git
cd Peblix

# 2. Set up the Python FastAPI vision sidecar
cd agent_sidecar
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
cd ..

# 3. Install frontend dependencies & run Tauri v2 dev mode
npm install
npm run tauri:dev
```

### Building the Production Installer
```powershell
# 1. Bundle the Python sidecar with PyInstaller
cd agent_sidecar
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\pyinstaller.exe --noconfirm --clean sidecar.spec
cd ..

# 2. Build the Tauri v2 release binary & installers
npm run tauri:build
```
The NSIS `.exe` installer will be generated inside `src-tauri/target/release/bundle/nsis/`.
