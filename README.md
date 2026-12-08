# E.D.I.T.H. V8

### Even Dead I'm The Hero

**A local-first personal AI assistant for a Windows workstation, built around Ollama, deterministic tool routing, persistent memory, voice I/O, and system automation.**

E.D.I.T.H. (V8) is an experimental personal-assistant runtime designed to bring local language models and workstation-level tools into one interface. It combines a FastAPI service, a browser-based command HUD, a terminal interface, a voice listener, persistent conversation history, and a ChromaDB-backed knowledge store.

The central design idea is simple: **do not spend an LLM call on work that deterministic code can do.** EDITH checks for supported commands first, selects a local model for requests that need generation, retrieves relevant personal knowledge when available, and then assembles the final prompt.

> **Project status:** Experimental, single-user workstation software. It is not a hardened multi-user service and should not be exposed directly to the public internet. See [Security and operating boundaries](#security-and-operating-boundaries).

---

## Contents

- [What EDITH does](#what-edith-does)
- [Architecture](#architecture)
- [Request lifecycle](#request-lifecycle)
- [Technology stack](#technology-stack)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running EDITH](#running-edith)
- [Configuration](#configuration)
- [Core subsystems](#core-subsystems)
- [HTTP and WebSocket API](#http-and-websocket-api)
- [Optional integrations](#optional-integrations)
- [Testing](#testing)
- [Repository layout and maintenance notes](#repository-layout-and-maintenance-notes)
- [Limitations and roadmap](#limitations-and-roadmap)
- [Security and operating boundaries](#security-and-operating-boundaries)
- [Research note](#research-note)
- [License](#license)

---

## What EDITH does

EDITH is organized as a personal assistant rather than a single chat interface. The current codebase includes the following subsystems:

| Subsystem | Implementation | Responsibility |
|---|---|---|
| Request orchestration | `backend/agents/orchestrator.py` | Coordinates command routing, model selection, memory retrieval, and response generation |
| Deterministic command router | `backend/agents/intent.py` | Handles known commands without an LLM call |
| Local model client | `backend/agents/llm.py` | Calls Ollama for text generation and embeddings |
| Semantic memory | `backend/memory/brain.py` | Chunks, embeds, stores, and retrieves user-provided documents using ChromaDB |
| Conversation memory | `backend/memory/store.py` | Persists recent user/assistant messages in SQLite |
| Workstation tools | `backend/tools/system_control.py` | Uses WSL/Windows command and PowerShell bridges for supported local actions |
| Web tools | `backend/tools/web_tools.py` | Performs DuckDuckGo HTML search, weather lookup, page extraction, and RSS retrieval |
| Screen vision | `backend/tools/screen_vision.py` | Captures the Windows desktop and asks a local vision model to interpret it |
| Voice input | `backend/voice/listener.py` | Uses Whisper for microphone transcription and wake-word detection |
| Voice output | `backend/voice/tts.py` | Speaks responses using Piper, Kokoro, or `pyttsx3` fallback paths |
| Scheduling | `backend/automations/scheduler.py` | Runs scheduled briefing, evening reminder, and hourly due-task checks |
| Task storage | `backend/automations/task_manager.py` | Stores tasks and parses a small set of natural-language due-date patterns |
| Browser interface | `frontend/templates/index.html` | Provides the Stark-inspired command HUD |
| Terminal interface | `cli.py` | Offers text and voice interaction without the browser HUD |

### Supported interaction paths

- **Browser HUD:** chat with EDITH through a WebSocket connection.
- **Terminal:** use `python cli.py` for text interaction.
- **Terminal voice mode:** use `python cli.py --voice` for microphone input in the CLI process.
- **Standalone voice listener:** run `python -m backend.voice.listener` to connect a Whisper listener to the local WebSocket server.
- **REST API:** inspect status, conversation history, tasks, and notes, or ingest text into the second brain.

### What it is not

The current orchestrator is a **heuristic request router plus local LLM client**. It is not a general-purpose multi-agent framework, does not implement a fully autonomous planning loop, and does not give the language model unrestricted structured tool-calling authority. Supported commands are matched in deterministic Python code; other requests are sent to a selected Ollama model for text generation.

---

## Architecture

```mermaid
flowchart TD
    U[User] --> I[Interaction Layer]
    I -->|Browser| WS[FastAPI WebSocket]
    I -->|Terminal| CLI[CLI]
    I -->|Microphone| V[Whisper Voice Listener]
    V --> WS
    CLI --> O[Orchestrator]
    WS --> O

    O --> R{Request classification}
    R -->|Screen / visual request| SV[ScreenVision]
    R -->|Known command| T[IntentRouter]
    R -->|General language request| M[Heuristic model selector]

    T --> ST[SystemControl]
    T --> WT[WebTools]
    T --> B[SecondBrain ingestion]
    SV --> L[Ollama / LLaVA]
    M --> C[Context assembly]
    C --> H[(SQLite conversation history)]
    C --> Q[(ChromaDB knowledge base)]
    C --> L2[Ollama generation model]

    L --> O
    L2 --> O
    O --> OUT[Response]
    OUT --> WS
    OUT --> CLI
    OUT --> S[TTS Engine]

    SCH[APScheduler] --> BR[Briefing / reminder / task jobs]
    BR --> WT
    BR --> L2
    BR --> S
```

### Runtime components

**Application server** — FastAPI serves the HUD, REST endpoints, and `/ws` WebSocket endpoint. The server owns a shared orchestrator, memory store, TTS engine, and scheduler for the running process.

**Orchestrator** — `Orchestrator.handle()` applies the request pipeline: screen-vision detection, deterministic command routing, heuristic model selection, semantic retrieval, prompt construction, and response generation.

**Inference service** — Ollama runs as a separate local process, normally on `http://localhost:11434`. EDITH calls its generation, embeddings, and model-list endpoints over HTTP.

**Persistence** — ChromaDB stores embedded document chunks on disk. SQLite stores conversation messages and tasks. These are local application data stores, not a shared or replicated database service.

**Workstation bridge** — system operations are implemented for the Windows/WSL environment described by the configuration. Screen capture uses PowerShell and Windows Forms; application and system commands use Windows command-line/PowerShell helpers.

---

## Request lifecycle

A normal text request follows this sequence:

1. **Vision detection:** requests containing supported screen-understanding phrases are sent to `ScreenVision` and the configured vision model.
2. **Deterministic routing:** `IntentRouter` checks for supported commands such as time, system status, weather, web search, opening apps or URLs, volume changes, power actions, screenshots, file operations, notes, and other workstation utilities.
3. **Model selection:** unmatched requests are classified using keyword and query-length heuristics:
   - Code-related terms select `MODEL_CODE`.
   - Complex or longer requests select `MODEL_SMART`.
   - Other requests select `MODEL_FAST`.
4. **Knowledge retrieval:** EDITH embeds the query and retrieves relevant chunks from ChromaDB when the second brain contains documents.
5. **Prompt assembly:** the system prompt, retrieved knowledge, and recent conversation history are combined with the new request.
6. **Generation:** the selected model generates a response through Ollama.
7. **Persistence and delivery:** the user request and assistant response are saved to SQLite, returned to the client, and passed to the TTS engine in the server workflow.

The model selector is intentionally lightweight and rule-based. It does not evaluate model quality, estimate token cost, or dynamically benchmark hardware.

---

## Technology stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| API server | FastAPI, Uvicorn |
| Realtime transport | WebSockets |
| Async HTTP | `aiohttp` |
| Local model runtime | Ollama |
| Text generation | `llama3.2:3b`, `qwen2.5:7b`, `codellama:7b` (configured defaults) |
| Vision | `llava:7b` through Ollama |
| Embeddings | `nomic-embed-text` through Ollama |
| Vector store | ChromaDB PersistentClient |
| Conversation and tasks | SQLite |
| Speech recognition | OpenAI Whisper package, running locally |
| Speech synthesis | Piper / Kokoro / `pyttsx3` fallback paths |
| System telemetry | `psutil` |
| Scheduling | APScheduler |
| Web extraction | Beautiful Soup, lxml |
| Interface | HTML, CSS, JavaScript |

Local model inference and embedding generation are designed to run on the same machine as EDITH. Web search, weather lookup, page extraction, RSS retrieval, and model downloads require network access.

---

## Requirements

### Core environment

- Linux environment with Bash; the setup scripts target Ubuntu/WSL-style environments.
- Python 3.10 or newer.
- `pip` and Python virtual-environment support.
- Ollama installed and available on the local machine.
- Sufficient RAM and disk space for the Ollama models you choose. Model memory requirements depend on model size, quantization, and runtime settings.

### Windows / WSL workstation features

For the full workstation-control and screen-vision path, EDITH expects a Windows host accessed from WSL2. The default configuration references Windows executables under `/mnt/c/Windows/` and a Windows user profile under `C:\Users\...`.

If you run EDITH outside WSL2, local model inference and the CLI may still be usable, but Windows application control and screen capture need platform-specific replacements and configuration changes.

### Voice features

Microphone input requires the voice dependencies in `requirements.txt`, audio-device access, and FFmpeg for Whisper's audio processing. WSL audio may require additional host configuration. Piper also requires its executable, voice model, and an audio playback utility such as `aplay`; these are not downloaded by the setup script.

---

## Installation

The repository includes a first-run script for a Bash/Ubuntu/WSL environment.

```bash
git clone https://github.com/Aayushashsahu/EDITH.git
cd EDITH
bash scripts/setup.sh
```

The setup script currently:

1. Checks for Python 3.10+.
2. Creates `.venv` and installs `requirements.txt`.
3. Installs the Whisper/audio packages used by the voice listener.
4. Installs audio support packages through `apt-get` where possible.
5. Installs Ollama if it is not found.
6. Starts `ollama serve` in the background and pulls `llama3.2:3b` and `nomic-embed-text`.
7. Offers optional downloads for `qwen2.5:7b` and `llava:7b`.
8. Creates the local data directories.
9. Adds WSL audio environment variables to `~/.bashrc` when it detects WSL.

The setup script uses `sudo` for system packages and downloads model weights. Review the script before running it on a machine where you do not control the environment.

### Models used by the default configuration

| Config key | Default model | Purpose | Setup behavior |
|---|---|---|---|
| `MODEL_FAST` | `llama3.2:3b` | Default conversational responses | Pulled by setup/start scripts |
| `MODEL_SMART` | `qwen2.5:7b` | Longer or more complex requests | Optional during setup; pull manually if skipped |
| `MODEL_VISION` | `llava:7b` | Screen image understanding | Optional during setup; pull manually if skipped |
| `MODEL_CODE` | `codellama:7b` | Code-related requests | Not pulled by the current setup script; pull manually if needed |
| `MODEL_EMBED` | `nomic-embed-text` | Knowledge-base and query embeddings | Pulled by setup/start scripts |

Pull any configured model that the setup script did not install:

```bash
ollama pull qwen2.5:7b
ollama pull llava:7b
ollama pull codellama:7b
```

Only download the models you intend to use. The larger models can require substantially more memory and storage than the default 3B model.

---

## Running EDITH

### 1. Start the browser HUD and API server

From the repository root:

```bash
bash scripts/start.sh
```

Open the local interface:

```text
http://localhost:8888
```

The launcher checks Ollama, verifies the default chat and embedding models, activates `.venv` when it exists, and starts Uvicorn on port `8888`.

For manual startup:

```bash
source .venv/bin/activate
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8888
```

### 2. Run terminal mode

```bash
source .venv/bin/activate
python cli.py
```

### 3. Run terminal voice mode

```bash
source .venv/bin/activate
python cli.py --voice
```

### 4. Run the standalone WebSocket voice listener

Start the API server first, then open another terminal:

```bash
source .venv/bin/activate
python -m backend.voice.listener
```

The listener loads the configured Whisper model, records fixed-duration microphone windows, looks for the configured wake phrase, and sends recognized commands to the local `/ws` endpoint.

---

## Configuration

Most runtime settings live in `config/config.py`. Edit the configuration before using workstation-specific features.

| Setting | Default | Description |
|---|---|---|
| `USER_NAME` | `Astra` | Name used in the assistant prompt and CLI |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama API base URL |
| `OLLAMA_TIMEOUT` | `120` | Generation request timeout in seconds |
| `MODEL_FAST` | `llama3.2:3b` | Default response model |
| `MODEL_SMART` | `qwen2.5:7b` | Model for complex/long requests |
| `MODEL_VISION` | `llava:7b` | Model used for screen understanding |
| `MODEL_CODE` | `codellama:7b` | Model selected for code-related requests |
| `MODEL_EMBED` | `nomic-embed-text` | Embedding model for ChromaDB |
| `WHISPER_MODEL` | `base` | Whisper model size (`tiny`, `base`, `small`, etc.) |
| `WAKE_WORD` | `hey edith` | Voice activation phrase |
| `LISTEN_SECONDS` | `6` | Duration of each microphone capture window |
| `TTS_ENGINE` | `piper` | Preferred TTS backend (`piper`, `kokoro`, or fallback path) |
| `HOST` / `PORT` | `0.0.0.0` / `8888` | API server bind address and port |
| `CHUNK_SIZE` | `400` | Knowledge chunk size in words |
| `CHUNK_OVERLAP` | `50` | Word overlap between chunks |
| `RETRIEVAL_K` | `4` | Maximum number of semantic retrieval results |
| `RELEVANCE_CUTOFF` | `0.65` | Maximum Chroma cosine distance accepted for retrieval |
| `BRIEFING_TIME` | `08:00` | Daily morning briefing time |
| `WIND_DOWN_TIME` | `21:30` | Daily evening reminder time |
| `NEWS_RSS` | Hacker News RSS | Feed used by the morning briefing |
| `API_KEY` | empty | Optional API-key check; see security notes |
| `WIN_USER` | `Astra` | Windows account name used by screen capture |
| `WIN_CMD` / `WIN_PS` | WSL Windows executable paths | Windows command and PowerShell bridges |
| `TELEGRAM_ENABLED` | `False` | Telegram integration toggle |
| `ADB_ENABLED` | `False` | ADB integration toggle |

Paths for conversation memory, tasks, ChromaDB, logs, notes, and TTS models are also defined in this file. By default, application data is stored under the repository's `data/` directory, except `NOTES_FILE`, which defaults to `~/edith_notes.txt`.

Do not commit API keys, bot tokens, or other credentials. Prefer environment-based secret handling before using EDITH beyond a private development machine; the current configuration is Python-file based.

---

## Core subsystems

### 1. Deterministic intent routing

`backend/agents/intent.py` implements a regular-expression and keyword-based command router. When a query matches a supported command, the router calls the corresponding Python tool and returns a result without invoking a language model.

Current command families include:

- Time and date queries.
- CPU, memory, disk, and battery status.
- Weather lookup and DuckDuckGo search.
- YouTube search and opening HTTP/HTTPS URLs.
- Opening and closing a known set of Windows applications.
- Volume changes, mute/unmute, screen lock, sleep, shutdown, and restart.
- Screenshots, directory listing, file reading, and shell command execution.
- Notes, network details, process listing, and page scraping.
- Adding text to the second brain through supported phrases.

Matching is heuristic rather than semantic. A command that does not match one of the router patterns falls through to the LLM path.

### 2. Heuristic local model selection

The orchestrator selects a model using term lists and query length. It does not dynamically inspect GPU/CPU load or test the capabilities of installed models. If the selected model is missing from Ollama, the request will not automatically fall back to another model.

### 3. Second brain / RAG

`backend/memory/brain.py` implements a persistent semantic store using ChromaDB and embeddings generated by Ollama.

Current behavior:

- On startup, EDITH scans `data/second_brain/` recursively for `.txt`, `.md`, and `.pdf` files.
- Files not already represented by a matching source metadata entry are ingested.
- Text is split into overlapping word chunks using `CHUNK_SIZE` and `CHUNK_OVERLAP`.
- Each chunk is embedded with `MODEL_EMBED` and upserted into the `edith_brain` ChromaDB collection.
- Retrieval embeds the new query, asks ChromaDB for the nearest chunks, and keeps results below the configured cosine-distance cutoff.

PDF extraction is optional and uses PyMuPDF (`fitz`). Install it inside the virtual environment to enable PDF text extraction:

```bash
source .venv/bin/activate
pip install pymupdf
```

Drop supported files into `data/second_brain/` before starting EDITH, or send text through the HUD/API ingestion path.

**Important:** the current ingestion check is based on source-file name metadata. Replacing a file with different content but the same name does not automatically guarantee a full re-index. The current implementation is a lightweight personal knowledge store, not a document-versioning pipeline.

### 4. Conversation memory

`backend/memory/store.py` stores user and assistant messages in SQLite. The orchestrator adds recent messages to the prompt so that follow-up requests can use conversational context. The browser's history endpoint reads from this store.

This is a simple chronological message history, not a structured long-term memory graph or user-profile database.

### 5. Screen vision

`backend/tools/screen_vision.py` captures the primary Windows display using PowerShell / Windows Forms, reads the resulting image, base64-encodes it, and sends it to Ollama with the configured vision model.

Supported request types include describing the screen, extracting visible text, examining visible code, and describing visible error messages. This path depends on the Windows/WSL bridge and an installed vision model.

### 6. Voice input and output

**Input:** `backend/voice/listener.py` uses Whisper to transcribe fixed-length microphone recordings. It checks the transcription for `WAKE_WORD` and sends the remaining command to EDITH over WebSocket. CLI voice mode provides a similar loop directly through the orchestrator.

**Output:** `backend/voice/tts.py` supports these code paths:

- Piper, when the Piper executable and configured ONNX voice model are present.
- Kokoro, when its Python package and runtime dependencies are available.
- `pyttsx3` as a fallback speech engine.

The setup script installs `pyttsx3` but does not install the Piper executable or model. With the default `TTS_ENGINE="piper"`, install and configure Piper explicitly or change the setting to a working engine.

### 7. Scheduled automations

The FastAPI startup hook starts an APScheduler instance with three jobs:

- **Morning briefing:** fetches weather for the currently hard-coded city (Pune), reads the configured RSS feed, checks tasks due today, and asks the default Ollama model for a short briefing.
- **Evening reminder:** sends a fixed wind-down reminder at `WIND_DOWN_TIME`.
- **Task check:** runs hourly and broadcasts notifications for due tasks that have not yet been marked as notified.

The scheduler runs only while the EDITH server process is running. The current project does not install a Windows service, Linux systemd unit, process supervisor, or restart policy.

### 8. Task management

Tasks are stored in SQLite and can be created, listed, and marked complete through the task manager and REST endpoints. The current due-date parser recognizes a limited vocabulary: `today`, `tomorrow`, `next week`, weekday names, `in N days`, and ISO dates (`YYYY-MM-DD`). It is not a general natural-language date parser.

---

## HTTP and WebSocket API

The API is served by `backend/main.py` on the configured host and port.

### REST endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/status` | Server/model status, indexed chunk count, and machine statistics |
| `GET` | `/api/history` | Recent persisted conversation messages |
| `GET` | `/api/tasks` | List unfinished tasks |
| `POST` | `/api/tasks` | Create a task using `title`, optional `due`, and optional `priority` |
| `PATCH` | `/api/tasks/{task_id}` | Mark a task complete |
| `POST` | `/api/ingest` | Ingest text into the second brain |
| `GET` | `/api/notes` | Read the configured notes file |

Example task creation:

```bash
curl -X POST http://localhost:8888/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Review project notes","due":"tomorrow","priority":"high"}'
```

Example text ingestion:

```bash
curl -X POST http://localhost:8888/api/ingest \
  -H 'Content-Type: application/json' \
  -d '{"text":"EDITH is a local-first personal assistant.","source":"readme-example"}'
```

### WebSocket endpoint

Connect to:

```text
ws://localhost:8888/ws
```

Supported client messages are JSON objects:

```json
{"type":"query","content":"What is my system status?"}
{"type":"ingest","text":"Remember this note.","source":"manual"}
{"type":"ping"}
```

The server sends JSON events such as:

```json
{"type":"system","content":"E.D.I.T.H. V8 online. How can I assist you?"}
{"type":"user_message","content":"What is my system status?"}
{"type":"state","state":"processing"}
{"type":"edith_message","content":"..."}
{"type":"state","state":"standby","model":"llama3.2:3b"}
{"type":"pong"}
```

The current server keeps a process-wide list of WebSocket clients and broadcasts chat events to connected clients. It is designed for one trusted local user, not isolated multi-user sessions.

---

## Optional integrations

The repository contains additional integration modules, but they are not all started by the standard FastAPI startup path.

### Telegram

`backend/integrations/telegram_bot.py` contains a Telegram bot adapter using `python-telegram-bot`. It checks the incoming chat ID against `TELEGRAM_CHAT_ID` before accepting commands.

The package is not part of the default `requirements.txt`, and the standard `backend/main.py` startup hook does not currently launch `start_bot()`. Treat it as an integration module that needs dependency installation and explicit lifecycle wiring before use.

### Android Debug Bridge (ADB)

`backend/integrations/adb_phone.py` contains a wireless ADB adapter with phone-state inspection and operations such as answering/ending calls, querying battery state, and preparing an SMS intent. It is disabled by default and is not launched by the standard server startup path.

ADB access is highly privileged. Pair only a device you own, keep the integration disabled unless needed, and review every operation before enabling it.

---

## Testing

The repository contains unit tests for the LLM client, second-brain logic, FastAPI routes/CORS behavior, and selected system-control functions.

Activate the project environment and run the test suite with:

```bash
source .venv/bin/activate
python -m unittest discover -s tests -v
python -m unittest test_system_control -v
```

These tests use mocks for external services and host-specific operations. Passing unit tests do not establish that Ollama models, microphone/audio routing, Windows screen capture, Telegram, or ADB work on a particular machine. Validate those integrations separately on the target workstation.

---

## Repository layout and maintenance notes

The normal launcher runs the root-level `backend/` package:

```text
EDITH/
├── backend/
│   ├── agents/          # orchestration, intent router, Ollama client
│   ├── automations/     # scheduler and task manager
│   ├── integrations/   # Telegram and ADB adapters
│   ├── memory/          # ChromaDB second brain and SQLite history
│   ├── tools/           # system, web, and screen-vision tools
│   ├── voice/           # Whisper listener and TTS
│   └── main.py          # FastAPI application
├── config/
│   └── config.py        # Runtime configuration
├── frontend/
│   └── templates/       # Browser HUD
├── scripts/             # setup, startup, and audio helpers
├── tests/               # Unit tests
├── data/                # Runtime databases, models, and user documents
├── cli.py               # Terminal entry point
├── requirements.txt
└── EDITH_Research_Paper.md
```

**Mirrored package caveat:** the current repository also contains a nested `edith/` directory with a second copy of several application modules. The launcher and documented runtime commands use the root-level `backend/` package, while some existing unit tests import `edith.backend`. Until that duplication is consolidated, changes to shared modules should be checked against both copies; do not assume they are automatically synchronized.

Runtime data is expected under `data/` and should not be committed if it contains personal documents, conversation history, vector-store contents, logs, or model assets.

---

## Limitations and roadmap

The project is intentionally a work in progress. The following are current implementation boundaries, not claims of completed features:

- Model selection is keyword/length based rather than learned, benchmark-driven, or load-aware.
- The LLM path generates text; it does not provide a general autonomous tool-execution loop.
- The knowledge store does not yet provide document versioning, robust deduplication by content hash, or a full re-index workflow.
- Voice capture uses fixed-duration recordings and a simple wake-word substring check; it is not continuous streaming speech recognition.
- Windows-specific system control and screen capture are coupled to configured WSL/Windows paths.
- Telegram and ADB adapters need explicit lifecycle integration before they are part of the standard server run.
- The scheduler operates only while the server process is alive; process supervision and automatic restart are external concerns.
- The HTTP/WebSocket service is single-user oriented and not hardened for untrusted network access.
- Integration tests with live Ollama, real audio devices, Windows automation, and mobile devices must be run on the target hardware.

Potential engineering directions include consolidating the duplicated package tree, moving secrets to environment variables, adding structured tool contracts and approval gates, improving model selection, adding robust document re-indexing, and introducing a supervised background-service mode.

---

## Security and operating boundaries

EDITH can interact with the host operating system. Run it only in an environment you control.

**Important current defaults and implications:**

1. **API authentication is disabled by default.** `API_KEY` is an empty string in `config/config.py`. When empty, the REST API does not require a key.
2. **The server binds to all interfaces by default.** The launcher uses `0.0.0.0:8888`, which can make the service reachable from other devices on the network depending on firewall rules.
3. **The browser root and static assets are exempt from the REST API-key check.** The WebSocket endpoint has its own check when `API_KEY` is configured.
4. **The current WebSocket authentication uses a query-string key.** Query-string credentials can be retained in browser history, proxy logs, or diagnostics. The standalone voice listener also does not currently attach an API key, so enabling `API_KEY` requires updating that client path.
5. **Shell and power operations are privileged actions.** The deterministic router exposes commands that can execute shell instructions or change workstation power state. Do not make the API accessible to untrusted users.
6. **This is not multi-user authentication.** The application does not implement account isolation, role-based access control, or per-user data separation.

For local development, keep access restricted to the machine or a trusted private network and use host firewall rules. Do not port-forward the service or expose it directly to the internet. A non-empty `API_KEY` is only a basic guard in the current implementation; it is not a substitute for a proper authentication, authorization, and deployment-security model.

Before enabling Telegram or ADB, set the chat allowlist/device pairing deliberately and review the code paths that can trigger messages or phone actions.

---

## Research note

The repository includes [`EDITH_Research_Paper.md`](EDITH_Research_Paper.md), which documents the design motivation, resource-constrained routing approach, experimental methodology, reported measurements, and known limitations of the V8 system. Treat its performance figures as author-reported experimental results and consult the paper's methodology and limitations before using them as comparative benchmarks.

---

## License

EDITH is released under the [MIT License](LICENSE).

---

**Built by Aayush Sahu.**
