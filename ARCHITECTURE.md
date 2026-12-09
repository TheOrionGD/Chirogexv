# System Architecture — Chirogexv

## 1. Architecture Overview

Chirogexv uses a **decoupled local client-server architecture**. A Python backend (`python/`) manages webcam capture, MediaPipe hand-landmark inference, PyTorch/Transformers voice recognition, and PyAutoGUI OS automation, while a React 19 + Three.js frontend (`Frontend/`) provides the interactive control dashboard over HTTP/JSON and WebSockets.

## 2. Architecture Style and Design Decisions

- **Local-First Processing:** All ML inference runs locally to eliminate cloud latency and protect user privacy.
- **Standby-First Boot:** `python/main.py --all` starts FastAPI on port `8000` in standby mode and waits for explicit frontend permission (`/api/engines/start`) before activating camera/microphone hardware.
- **JSON Persistence:** Settings and custom gestures are stored in local JSON files (`chirogexv_settings.json`, `chirogexv_custom_gestures.json`) for zero-setup portability.

## 3. System Architecture Diagram

```mermaid
flowchart LR
    classDef ui fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef core fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    UI["React 19 + Three.js (Frontend/)"]:::ui <-->|HTTP/JSON & WebSockets| API["FastAPI (python/gui_server.py)"]:::core
    API --> Vision["MediaPipe + OpenCV (camera.py, gesture_engine.py)"]:::core
    API --> Voice["PyTorch + Transformers (voice_engine.py)"]:::core
    Vision --> OS["PyAutoGUI (gesture_mouse.py)"]:::core
    Voice --> OS["PyAutoGUI (voice_commands.py)"]:::core
```

## 4. Frontend Architecture (`Frontend/src/`)

- **Entry & Routing:** `App.jsx` configures `BrowserRouter` with routes `/`, `/app`, `/app/settings`, `/app/trainer`, `/app/voice`, and `/app/gestures`.
- **Shell & Overlays:** `AppShell` wraps `/app/*` routes with `CommandPalette`, `MouseTailHUD`, `SectionParticles`, and `BackendOfflineModal`.

## 5. Backend Architecture (`python/`)

- `main.py` — CLI launcher (`--gui`, `--mouse`, `--voice`, `--all`) and interactive Rich menu.
- `gui_server.py` — FastAPI application, REST endpoints, WebSocket streams (`/trainer/stream`, `/voice/stream`), and static frontend mount.
- `camera.py` & `gesture_engine.py` — OpenCV capture and MediaPipe `hand_landmarker.task` processing.
- `gesture_mouse.py` & `gesture_mapping.py` — Translates hand landmarks into `pyautogui` cursor/click/shortcut actions.
- `voice_wakeword.py`, `voice_engine.py`, `voice_commands.py`, `voice_mapping.py` — Wake-word detection, local audio inference, and voice-to-OS-action execution.
- `config.py` & `metadata.py` — Configuration loading/saving and built-in gesture/action definitions.

## 6. Request-Response Lifecycle & Data Flow

1. Frontend sends HTTP/JSON requests to `http://localhost:8000` (e.g., `GET /api/system-status`, `POST /settings`, `POST /api/engines/start`).
2. FastAPI validates payloads with Pydantic v2 and delegates to `mouse_service`, `voice_service`, or `config.py`.
3. Live trainer and voice telemetry stream over WebSockets (`/trainer/stream`, `/voice/stream`).

## 7. Authentication and Authorization Flow

No authentication is required; the system is designed for trusted local `localhost` execution.

## 8. Deployment Architecture

- **Development:** `run_chirogexv.ps1` launches Vite (`http://localhost:5173`) and FastAPI (`http://localhost:8000`) in separate PowerShell windows.
- **Production/Static:** Building `Frontend/` (`npm run build`) allows `gui_server.py` to serve the compiled bundle directly at `http://localhost:8000`.

## 9. Known Architectural Limitations

- `pyautogui` is imported at module load time by `python/gesture_mapping.py`, requiring a display/GUI environment or mocking for headless CI tests.
- No TLS or token authentication on `0.0.0.0:8000`.

---

*Related: [TECH_STACK.md](TECH_STACK.md) · [API_DOCUMENTATION.md](API_DOCUMENTATION.md) · [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)*
