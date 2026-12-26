# Chai ☕

An autonomous personal AI assistant and engineering cockpit for Linux, macOS, and Windows, featuring a modern **ChatGPT/Claude-style Web UI & Mobile PWA (Chai-T)** alongside a native **Telegram Bot**, powered by local LLMs (**Ollama: Qwen 3.5 4B & 2B**), **Faster-Whisper STT**, and **Google Antigravity (`agy`)**.

Chai allows you to manage software repositories, dispatch agentic coding tasks with persistent session continuation, monitor real-time host telemetry, compile professional styled PDF reports, query local git histories with zero hallucinations, and converse via voice or text—from your desktop browser, mobile phone (over local Wi-Fi PWA), or Telegram.

---

## 🌟 Key Capabilities

### 💻 Chai-T Multi-Session Web Interface & Mobile PWA
- **Modern Responsive Web UI**: Built with Next.js 16.4.6, React 19, Lucide Icons, and vanilla CSS variables matching modern Claude / ChatGPT dark styling.
- **Progressive Web App (PWA)**: Includes an offline service worker and web manifest. Installable as a standalone app on iOS, Android, macOS, Windows, and Linux directly from the browser.
- **Mobile Access over Local Wi-Fi**: Automatically discovers your local LAN IP on launch. Open `http://<LOCAL_IP>:3000` on your phone to code and talk with Chai from anywhere on your home or office network.
- **Real-Time SSE Streaming**: Server-Sent Events (`/api/chat/stream`) stream live agent thoughts, tool execution statuses, and replies to the interface in real time.
- **In-Browser Voice Memos**: Tap the microphone button in the browser to record voice notes using the MediaRecorder API, with automatic offline transcription powered by local Faster-Whisper (`/api/audio/transcribe`).
- **Multi-Session Chat Management**: Create new chats, rename threads, delete conversations, auto-title sessions from initial prompts, and search conversation history.
- **Interactive Workspace Switcher Modal**: Browse discovered projects in `PROJECTS_ROOT`, inspect tech stacks, and switch active repositories with a single click.
- **Live UI Control Center (`SystemModal`)**:
  - **Overview**: Real-time CPU, RAM, and Disk telemetry, active local model configuration, and Ollama connection status.
  - **In-Browser Diagnostics Suite**: One-click execution of the 7-subsystem test suite directly inside the modal with visual PASS, WARN, and FAIL badges.
  - **Live Logs Viewer**: Real-time log inspector streaming backend output (`data/logs/chai.log`) without opening a terminal.
  - **Antigravity Controller**: Live tracking of running `agy` PID, active prompt, duration, and an emergency **"Stop / Kill Active Task"** button.
- **Rich Code & Document Cards**: GitHub Flavored Markdown (GFM) rendering with code syntax highlighting, one-click clipboard copy, and download cards for generated `.pdf` and `.docx` artifacts.

### 🧠 Dedicated Local LLM Architecture (Qwen 3.5 Tiering)
Chai enforces a strict, cost-effective, and low-latency local model architecture:
- **Lighter Tasks (Memory Retrieval, Pronoun Resolution, Triage)**: Handled by `qwen3.5:2b` (with automatic fallback to `qwen3.5:4b` when 2b is not installed) for sub-150ms resolution of ambiguous follow-ups (*"fix it"*, *"why did that happen?"*, *"retry the error"*).
- **Heavier Tasks (Conversational Chat, Task Synthesis, Document Generation)**: Handled by `qwen3.5:4b` via local Ollama with automatic thought token separation.
- **Agentic Coding & Deep Tool Work**: Dispatched directly to Google Antigravity (`agy`) in headless mode with live streaming callbacks directly to the UI.

### 🚀 Universal Zero-Terminal Launcher (`launcher.py`)
- **Zero Terminal Dependency**: Launches the backend core and Next.js web server as detached background processes, verifies port availability, and automatically opens [http://localhost:3000](http://localhost:3000) in your default browser.
- **Cross-Platform**: Operates uniformly across Linux, macOS, and Windows with zero platform-specific batch scripts.
- **Headless In-UI Antigravity**: Antigravity runs headless (`AGY_SPAWN_TERMINAL=false`) by default, streaming actions directly into the Web UI rather than spawning external terminal emulator windows.

### 🤖 Native Telegram Bot (Remote & Headless)
- **Zero Open Ports**: Pure Python asynchronous client (`python-telegram-bot` v21+) operating via long-polling. No port forwarding, reverse proxies, webhooks, or public URLs required.
- **In-Place Status Updates (`InPlaceStatusTracker`)**: Progress indicators update a single Telegram status bubble in-place and clean it up upon completion, avoiding notification spam and chat clutter.
- **Offline Voice Notes**: Download and transcribe Telegram voice notes locally using `faster-whisper` (`base.en` or custom model size) on CPU or CUDA.
- **Autonomous Task Synthesizer**: Converts informal voice notes and casual messages into crisp, structured engineering specifications with goals, scope, and safety constraints.

### 💻 Antigravity CLI (`agy`) Runner & Session Continuer
- **Persistent Session Continuation**: Associates the Antigravity conversation UUID (`agy_conversation_id`) with each chat session in SQLite. When you ask follow-up coding questions, `agy` continues the active conversation thread rather than restarting from scratch.
- **Dynamic Binary Discovery**: Automatically detects `agy` in your `PATH`, `~/.gemini/bin/agy`, or `~/.local/bin/agy` across platforms.
- **Live Stream & Process Tracking**: Streams execution logs directly into the Web UI SSE stream and diagnostics dashboard.

### 📄 Automatic Document Detection & Delivery (`FileDetector`)
- **Automatic Document Capture**: When Antigravity or compiler tools generate or edit `.pdf` or `.docx` files, Chai snapshots the filesystem before and after execution, extracts file paths from the output text, and delivers the files.
- **Dual Delivery**: Uploads documents directly to Telegram as native file attachments and provides instant download cards in the Chai-T Web UI.
- **Instant Document Fetching**: Retrieve documents (*"send me the pdf"*, *"return me the docx"*, *"send report.pdf"*) in < 0.1ms via Tier-0 fast-path without invoking LLM inference.

### 🔍 Instant Zero-Hallucination Git Inspector (`RepoInspector`)
- Zero-overhead (< 10ms) local git inspector that resolves natural language repository mentions (e.g. *"what was the last commit on chai?"*, *"show git status"*, *"list my repos"*).
- Fetches branches, commit logs, uncommitted changes, remotes, and detects tech stacks directly without model hallucinations.

### 📄 Styled PDF Document Compiler (`PDFCompiler`)
- Generates formatted academic essays, technical reports, and assignment summaries using ReportLab (custom palettes, running headers, pagination, styled code blocks and tables).

---

## 🏗️ System Architecture

```
                    ┌─────────────────────────────────────────┐
                    │      Clients & Interfaces               │
                    ├────────────────────┬────────────────────┤
                    │   Chai-T Web UI    │    Telegram App    │
                    │   & Mobile PWA     │  (Mobile & Desktop)│
                    │(http://<LAN>:3000) │                    │
                    └─────────┬──────────┴─────────┬──────────┘
                              │                    │
              HTTP / REST / SSE Rewrites           │ HTTPS Long Polling
                              │                    │ (No open ports)
                              ▼                    ▼
                    ┌─────────────────────────────────────────┐
                    │       Chai Core Backend (main.py)       │
                    │      aiohttp (0.0.0.0:5055) + PTB       │
                    └─────────────────────┬───────────────────┘
                                          │
            ┌─────────────────────────────┼─────────────────────────────┐
            ▼                             ▼                             ▼
┌──────────────────────────┐  ┌───────────────────────┐  ┌─────────────────────────┐
│    Fast Triage Engine    │  │     Web REST & SSE    │  │   DebugRouter & System  │
│ Tier 0: Regex (<0.1ms)   │  │   (/api/chat/stream,  │  │ (/status, /ping, /debug,│
│ Tier 1: Micro-Classifier │  │   /api/sessions, etc.)│  │  /projects, /cd, /mode) │
└───────────┬──────────────┘  └───────────┬───────────┘  └─────────────────────────┘
            │                             │
            ├─────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                            Dispatcher Orchestrator                           │
└───────┬──────────────┬──────────────┬──────────────┬──────────────┬──────────┘
        │              │              │              │              │
        ▼              ▼              ▼              ▼              ▼
┌──────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────────┐
│    Voice     │ │   Smart    │ │    Repo    │ │   File     │ │   Context      │
│ Transcriber  │ │   Memory   │ │ Inspector  │ │  Detector  │ │    Engine      │
│   (Faster-   │ │ (Sessions, │ │ (Git logs, │ │ (PDF/DOCX  │ │  (Autonomous   │
│   Whisper)   │ │  Facts, Qwen)│ status)    │ │  delivery) │ │Task Synthesizer│
└──────────────┘ └────────────┘ └────────────┘ └────────────┘ └───────┬────────┘
                                                                      │
                               ┌──────────────────────────────────────┴────────┐
                               ▼                                               ▼
                ┌──────────────────────────────┐                ┌──────────────────────────────┐
                │       Ollama Local LLMs      │                │      Antigravity Runner      │
                │ • qwen3.5:2b (Memory/Triage) │                │          (`agy` CLI)         │
                │ • qwen3.5:4b (Chat/Synthesis)│                │ • Session Continuation       │
                └──────────────┬───────────────┘                │ • Headless Live Stream       │
                               │                                │ • UI Emergency Kill Switch   │
                               ▼                                └──────────────────────────────┘
                ┌──────────────────────────────┐
                │     ReportLab Compiler       │
                │   (Styled Academic PDFs)     │
                └──────────────────────────────┘
```

---

## 🚀 Quick Start

### 1. Prerequisites

- **OS**: Linux, macOS, or Windows
- **Python**: 3.10+ (Python 3.11 recommended)
- **Node.js**: 18+ and npm (for the Next.js Chai-T Web UI)
- **[Ollama](https://ollama.com/)** running locally:
  ```bash
  ollama serve
  ```
  Pull the local models:
  ```bash
  ollama pull qwen3.5:4b
  ollama pull qwen3.5:2b
  ```
  *(Note: If only `qwen3.5:4b` is available, Chai automatically falls back to 4B for memory retrieval as well).*
- **[Antigravity CLI (`agy`)](https://github.com/google/antigravity)** installed and in your `PATH` or home directories.
- *(Optional for Telegram)*: A bot token from [@BotFather](https://t.me/BotFather).

---

### 2. Clone and Setup Environment

```bash
git clone https://github.com/Imad-81/chai.git
cd chai

# 1. Setup Python virtual environment & backend dependencies
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 2. Setup Web UI dependencies
cd web
npm install
cd ..
```

---

### 3. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Default configuration in `.env`:

```env
# Telegram Bot Configuration (Optional if using Web UI exclusively)
TELEGRAM_BOT_TOKEN=
TELEGRAM_ALLOWED_USERS=

# Network Ports
PYTHON_WEBHOOK_PORT=5055

# Ollama & Local Models
OLLAMA_HOST=http://127.0.0.1:11434
DISPATCHER_MODEL=qwen3.5:4b
MEMORY_RESOLVER_MODEL=qwen3.5:4b
TASK_SYNTHESIZER_MODEL=qwen3.5:4b
MEMORY_SESSION_TIMEOUT_MINUTES=30
MEMORY_AUTO_SUMMARIZE=true

# Whisper Voice Transcription
WHISPER_MODEL_SIZE=base.en
WHISPER_DEVICE=cpu

# Antigravity CLI & UI Execution
AGY_BINARY=
AGY_SPAWN_TERMINAL=false
AGY_UI_MODE=print
PROJECTS_ROOT=
```

---

### 4. Run Offline Diagnostics & Verification

Validate your local setup against all 7 subsystems:

```bash
python3 scripts/test_pipeline.py
```

Expected output:
```text
============================================================
🔬 CHAI ASSISTANT SYSTEM DIAGNOSTICS & TEST SUITE
============================================================
• Database:         [PASS] (Active workspace: 'chai')
• Ollama LLM:       [PASS] (qwen3.5:4b online)
• Whisper Engine:   [PASS] (base.en on cpu)
• PDF Compiler:     [PASS] (ReportLab compiled successfully)
• Antigravity CLI:  [PASS] (v1.5.13 verified)
• Telegram Bot:     [PASS] (Optional when using Web UI)
• Debug Router:     [PASS] (5/5 debug commands validated)
============================================================
📊 SUMMARY: 7/7 checks passed.
============================================================
```

---

### 5. Launch Chai (Zero Terminal Mode)

To start Chai and automatically open the UI in your default browser:

```bash
python3 launcher.py
```

Pass `--foreground` to keep both services attached to the current terminal (press `Ctrl+C` to stop them cleanly).

Or run the shell script (pass `--dev` to run Next.js in development mode):

```bash
./run.sh        # Production build & start
./run.sh --dev  # Development server mode
```

Terminal output:
```text
===============================================================
☕ CHAI MULTI-SESSION AI PLATFORM (WEB & PWA)
===============================================================
💻 Host UI:        http://localhost:3000
📱 Mobile (Wi-Fi): http://192.168.1.50:3000
⚙️ Backend Core:   http://127.0.0.1:5055
===============================================================
```

- **Desktop Browser**: Automatically launches at [http://localhost:3000](http://localhost:3000).
- **Desktop App (PWA)**: Click **Install Chai** in the browser's address bar for an independent native app window.
- **Mobile Device**: Open `http://<YOUR_LOCAL_IP>:3000` while connected to the same Wi-Fi network. Tap **Add to Home Screen** to install as a mobile PWA.
- **Telegram**: Search for your bot username on Telegram and send `/start`.

---

## 🖥️ Chai-T Web UI Guide

| Feature | Description |
| :--- | :--- |
| **New Chat** | Click **+ New Chat** in the sidebar to start an isolated conversation thread. |
| **Session Continuation** | Consecutive coding prompts in the same chat session continue the existing Antigravity conversation thread without losing state. |
| **Workspace Modal** | Click the workspace button in the sidebar or top banner to view and switch between repositories found in `PROJECTS_ROOT`. |
| **Control Center Modal** | Click the activity icon to open the complete system dashboard: host telemetry, in-browser diagnostics runner, live log stream, and Antigravity process stop/kill control. |
| **Voice Dictation** | Click the microphone button in the composer to record audio directly from your browser. Click again to stop; Whisper transcribes the audio into the input field automatically. |
| **Code Block Copy** | Code snippets rendered in markdown feature language tags and a 1-click clipboard copy button. |
| **File Downloads** | Generated `.pdf` and `.docx` files render as download cards with direct file download links (`/api/files/download?path=...`). |
| **Keyboard Shortcuts** | Press `Enter` to send; press `Shift + Enter` for a new line. |

---

## 🛠️ Telegram In-Chat Commands Reference

| Category | Command | Description |
| :--- | :--- | :--- |
| **Workspaces** | `/projects` or `/ls` | List all discovered projects in `PROJECTS_ROOT` with detected tech stacks |
| | `/cd <project>` | Switch active workspace repository |
| **Memory & Sessions** | `/new` or `/reset` | Seal active session with summary & reset working memory for a fresh task |
| | `/session` | View active session ID, workspace, turn count, age, and idle countdown |
| | `/memory` | Inspect working memory turns, recent episodic summaries, and durable facts |
| | `/remember <fact>` | Persist a permanent technical preference or durable fact (e.g. `/remember Uses Python 3.12`) |
| | `/forget <id\|word>` | Delete a saved fact by ID or keyword search |
| **System & Health** | `/status` or `/sysinfo` | System overview: CPU, RAM, Disk, active workspace, Ollama, Antigravity status |
| | `/ping` | Test end-to-end bot responsiveness & Ollama round-trip inference latency |
| | `/debug logs [N]` | Tail the latest `N` lines of system logs (default: 20) |
| | `/debug memory` | Deep database record counts and session inspection |
| | `/debug agy` | Inspect Antigravity runner status, active PID, duration, and last task |
| | `/debug agy kill` | Immediately terminate a running Antigravity CLI task |
| | `/debug mode [on\|off]` | Toggle verbose execution timing and intent classification footers |
| **General** | `/start` | Display welcome banner and quick capabilities |
| | `/help` or `/commands` | Display complete in-chat command reference |

---

## 🔌 REST & SSE Web API Reference

The backend exposes an asynchronous REST and Server-Sent Events API on port `5055` (proxied by Next.js at `/api/chai/*`):

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check endpoint returning uptime and service states |
| `GET` | `/api/debug/state` | System telemetry JSON (CPU %, RAM, disk space, Ollama, Antigravity, active models) |
| `GET` | `/api/debug/logs?n=100` | Fetch recent log lines for in-UI display |
| `POST` | `/api/agy/kill` | Terminate active Antigravity CLI process directly from UI |
| `POST` | `/api/diagnostics/run` | Execute the 7-subsystem diagnostic suite asynchronously and return results to UI |
| `GET` | `/api/sessions` | List all conversation sessions ordered by last activity |
| `POST` | `/api/sessions` | Create a new conversation session (`{"title": "...", "workspace": "..."}`) |
| `GET` | `/api/sessions/{session_id}` | Retrieve session details and message history |
| `PATCH` | `/api/sessions/{session_id}` | Update session title, workspace, or Antigravity conversation UUID |
| `DELETE` | `/api/sessions/{session_id}` | Delete a conversation session and all its messages |
| `POST` | `/api/chat` | Send a message and receive the agent response (`{"text": "...", "session_id": "..."}`) |
| `GET` | `/api/chat/stream?session_id=...&text=...` | Server-Sent Events (SSE) streaming endpoint for real-time status and thoughts |
| `POST` | `/api/audio/transcribe` | Multipart audio file upload; transcribes speech using Faster-Whisper |
| `GET` | `/api/workspaces` | List discovered project directories and active workspace |
| `POST` | `/api/workspaces/select` | Switch active workspace repository (`{"workspace": "..."}`) |
| `GET` | `/api/files/download?path=...` | Download generated PDF reports and document artifacts |
| `GET` | `/debug/state` | Direct backend JSON diagnostic snapshot (no `/api` prefix) |
| `GET` | `/debug/logs?n=50` | Direct backend plain-text log tail (default: 50 lines) |
| `POST` | `/webhook` | Legacy webhook endpoint preserved for the archived WhatsApp bridge |

---

## 📂 Project Structure

```
chai/
├── config.py                  # Central configuration & cross-platform environment variables
├── launcher.py                # Universal zero-terminal background launcher
├── main.py                    # Unified daemon: HTTP API, Web API, and Telegram bot
├── requirements.txt           # Python backend dependencies
├── run.sh                     # Cross-platform startup script (socket IP detection & cleanup)
├── .env.example               # Template environment configuration
├── core/
│   ├── agy_runner.py          # Antigravity CLI runner (headless stream & continuation)
│   ├── context_engine.py      # Grounded developer persona & autonomous task synthesis
│   ├── db.py                  # SQLModel database models & SQLite WAL configuration
│   ├── debug_router.py        # Diagnostic suite (/status, /ping, /debug, etc.)
│   ├── dispatcher.py          # Intent routing & execution pipeline orchestrator
│   ├── file_detector.py       # Automatic .pdf/.docx detection, snapshotting & delivery
│   ├── logger.py              # Centralized rotating file and console logging
│   ├── memory.py              # Hierarchical memory manager (Working, Episodic, Durable)
│   ├── memory_agent.py        # Micro-agent (Qwen 2B/4B) for pronoun resolution & summarization
│   ├── pdf_compiler.py        # ReportLab styled PDF report generator
│   ├── repo_inspector.py      # Zero-overhead local git & workspace inspector
│   ├── telegram_bot.py        # Telegram client, in-place status tracker, command handlers
│   ├── transcriber.py         # Faster-Whisper offline voice-to-text pipeline
│   ├── triage.py              # Multi-tier low-latency intent classifier (Tier 0 & Tier 1)
│   ├── web_api.py             # REST & SSE Web API routes for Chai-T Web UI
│   └── workspace_manager.py   # Workspace context tracking & project discovery
├── web/                       # Chai-T Next.js Web Interface & Mobile PWA (v16.4.6)
│   ├── app/                   # Next.js App Router (layout, page, global styling)
│   ├── components/            # React UI components:
│   │   ├── Composer.tsx       # Message input, keyboard shortcuts & voice recording
│   │   ├── MessageList.tsx    # Markdown rendering, code highlighting & copy buttons
│   │   ├── Sidebar.tsx        # Multi-session navigation, search & modals
│   │   ├── SystemModal.tsx    # UI Control Center: telemetry, diagnostics, live logs & agy kill
│   │   └── WorkspaceModal.tsx # Project repository switcher modal
│   ├── public/                # PWA manifest, service worker (sw.js), icons & SVGs
│   ├── next.config.ts         # Next.js API rewrite proxy to Python backend (:5055)
│   ├── package.json           # Next.js 16.4.6, React 19, Lucide, remark-gfm dependencies
│   └── tsconfig.json          # TypeScript configuration
├── bridge/                    # Legacy Node.js Baileys WhatsApp bridge copy
├── data/                      # Local SQLite database, artifacts, voice notes, logs (gitignored)
│   ├── assistant.db           # SQLite database
│   ├── artifacts/             # Generated PDF documents
│   ├── audio_temp/            # Temporary voice note storage
│   └── logs/                  # Centralized chai.log & agy execution outputs
├── scripts/
│   └── test_pipeline.py       # Offline component validation suite (7 diagnostic checks)
└── archive/
    └── whatsapp_bridge/       # Preserved Node.js Baileys WhatsApp bridge (for reference)
```

---

## ⚙️ Configuration Reference

| Environment Variable | Default | Description |
| :--- | :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | *None* | HTTP API Token from [@BotFather](https://t.me/BotFather) (optional if using Web UI only) |
| `TELEGRAM_ALLOWED_USERS` | *Empty* | Comma-separated list of allowed numeric Telegram user IDs (from [@userinfobot](https://t.me/userinfobot)) |
| `PYTHON_WEBHOOK_PORT` | `5055` | Port for the local aiohttp REST & SSE backend API server |
| `BRIDGE_PORT` | `5056` | Port reserved for the legacy/archived WhatsApp bridge |
| `DATABASE_URL` | `sqlite:///.../data/assistant.db` | SQLAlchemy/SQLModel database connection URL |
| `OLLAMA_HOST` | `http://127.0.0.1:11434` | URL of the local Ollama API server |
| `DISPATCHER_MODEL` | `qwen3.5:4b` | Primary Ollama LLM for general conversation, task synthesis, and assignments |
| `MEMORY_RESOLVER_MODEL` | `qwen3.5:4b` | Lightweight Ollama model (`qwen3.5:2b` target with auto-fallback to `4b`) for rapid pronoun resolution & triage |
| `TASK_SYNTHESIZER_MODEL` | `qwen3.5:4b` | Ollama model used to synthesize user prompts into concise Antigravity instructions |
| `MEMORY_SESSION_TIMEOUT_MINUTES` | `30` | Minutes of user inactivity before an active session is auto-sealed and summarized |
| `MEMORY_AUTO_SUMMARIZE` | `true` | Enables background LLM generation of episodic session titles and summaries |
| `WHISPER_MODEL_SIZE` | `base.en` | Faster-Whisper model tag (`tiny.en`, `base.en`, `small.en`, `medium.en`) |
| `WHISPER_DEVICE` | `cpu` | Inference device for Whisper (`cpu` or `cuda`) |
| `AGY_BINARY` | *Auto-detected* | Path to Antigravity CLI (auto-discovers in PATH, `~/.gemini/bin/agy`, or `~/.local/bin/agy`) |
| `AGY_SPAWN_TERMINAL` | `false` | Whether to launch a visible GUI terminal window (set to `false` for seamless in-UI streaming) |
| `AGY_TERMINAL_EMULATOR` | *Empty* | Optional custom terminal emulator binary when `AGY_SPAWN_TERMINAL=true` |
| `AGY_UI_MODE` | `print` | Antigravity output mode (`print` for headless stream capture, `interactive` for TUI) |
| `PROJECTS_ROOT` | `~/projects` | Parent directory scanned for software projects and repositories |
| `DEBUG_MODE` | `false` | Enable verbose execution timing on responses by default |
| `ALLOWED_PHONE_NUMBERS` | *Empty* | Optional comma-separated allowed phone numbers for the archived WhatsApp bridge |

---

## 📦 Preserved WhatsApp Bridge (Archive)

The original Node.js Baileys WhatsApp bridge that powered earlier versions of Chai is preserved in [`archive/whatsapp_bridge/`](archive/whatsapp_bridge/README.md). If you wish to inspect or run the WhatsApp gateway alongside the Python orchestrator:

1. `cd archive/whatsapp_bridge`
2. `npm install`
3. `node bridge.js`

See [`archive/whatsapp_bridge/README.md`](archive/whatsapp_bridge/README.md) for further technical details.

---

## 📄 License

MIT License. Built with ❤️ for local, private, and autonomous AI-assisted development.
