# Architecture & Safety

Peblix is designed from the ground up to combine **native desktop efficiency** with **vision-guided precision** and **strict local safety guarantees**.

---

## System Architecture

```text
┌──────────────────────────────────────────────────────────┐
│                 Tauri v2 Native Shell (Rust)             │
│  • Transparent Always-on-Top Overlay (Windows WebView2)  │
│  • Global Hotkeys (Alt+Space, Alt+H, Esc)                │
│  • Windows System Tray & DPAPI Encrypted Key Storage     │
└──────────────────────────┬───────────────────────────────┘
                           │ Local IPC / HTTP
┌──────────────────────────▼───────────────────────────────┐
│              Python FastAPI Vision Sidecar               │
│  • Screen Capture (Multi-Monitor & High-DPI aware)       │
│  • Set-of-Mark (SoM) UIA Element Tagging (up to 85 tags) │
│  • Foreground Focus Guard & Atomic Input Execution       │
└──────────────────────────┬───────────────────────────────┘
                           │ Direct HTTPS / Localhost
┌──────────────────────────▼───────────────────────────────┐
│          User's Chosen LLM (BYOK — Zero Middleman)       │
│        Google Gemini  |  OpenAI  |  Local Ollama         │
└──────────────────────────────────────────────────────────┘
```

---

## The 4-Stage Autonomous Loop

Every command runs through a deterministic **Observe → Reason → Act → Verify** cycle:

1. **Observe:** Captures the active monitor while excluding the Peblix overlay itself, then scans the Windows UI Automation (UIA) tree and overlays up to **85 Set-of-Mark (SoM) numeric tags** on clickable controls.
2. **Reason:** Sends the annotated viewport and task state directly to your configured LLM to choose the next atomic action (click tag, coordinate fallback, type text, hotkey, or `ask_user`).
3. **Act:** Runs pre-execution safety checks (including foreground window verification) before dispatching native Windows mouse/keyboard input.
4. **Verify:** Inspects the resulting UI state, loops until the goal is complete, or pauses inline if human input is needed.

---

## Safety & Privacy Architecture

### 1. Hard Backend Safety Gate
- **Foreground Focus Guard:** Before typing sensitive text or running shortcuts, Peblix verifies that the intended target window is actually in focus.
- **Destructive Action Confirmation:** Risky actions (such as deleting files, submitting forms, or running system commands) trigger an explicit **Confirm / Cancel** prompt before proceeding.
- **Instant `Esc` Kill-Switch:** Pressing **`Esc`** at any time immediately pauses or aborts the running task.

### 2. Interactive Mid-Task Clarification (`ask_user`)
When a task is ambiguous (e.g., multiple matching files or missing recipient details), Peblix does not guess. It invokes `ask_user` and prompts you inline right from the floating micro-pill.

### 3. Local-First Privacy (Zero Peblix Servers)
- Peblix has **no cloud backend or telemetry servers**.
- API keys are encrypted locally using **Windows DPAPI** tied to your Windows user profile.
- Screen frames are sent strictly to the LLM provider you configure (or stay 100% offline with Local Ollama).
