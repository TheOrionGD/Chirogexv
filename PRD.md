# Product Requirements Document (PRD) — Chirogexv

**Chirogexv** (`v2.5.3`) is a multimodal hand-gesture and voice-controlled desktop automation system combining MediaPipe/OpenCV, PyTorch/Transformers, FastAPI, PyAutoGUI, and a React 19 + Three.js dashboard.

---

## 1. Product Overview and Vision

- **Product Name:** Chirogexv
- **Version:** `2.5.3`
- **Tagline:** Control Without Contact
- **Vision:** Provide a local-first, privacy-preserving desktop automation platform that unifies real-time hand-gesture tracking and local voice-command recognition under a modern web-based control panel.

## 2. Problem Statement and Objectives

Traditional desktop interaction relies on physical peripherals (mouse and keyboard). Existing touchless tools often operate as isolated single-modality utilities or depend on cloud speech APIs.

**Objectives:**
1. Deliver low-latency hand-landmark tracking and cursor control via MediaPipe (`hand_landmarker.task`) and OpenCV.
2. Provide local wake-word and voice-command inference using PyTorch and Hugging Face `transformers`.
3. Expose a unified FastAPI backend (`python/gui_server.py`) with Pydantic v2 validation and local JSON persistence.
4. Offer an interactive React 19 + Three.js dashboard (`Frontend/`) for live monitoring, custom gesture training, and configuration.

## 3. Target Users and User Personas

| Persona | Needs | Relevant Capabilities |
|---|---|---|
| Accessibility User | Hands-free cursor and OS shortcut control | Gesture mouse (`gesture_mouse.py`), voice commands (`voice_commands.py`) |
| Presenter / Educator | Remote slide and media control | Custom gesture/voice mappings (`Trainer.jsx`, `VoiceController.jsx`) |
| Developer / HCI Researcher | Extensible local multimodal pipeline | Modular Python services, FastAPI endpoints, React/Three.js UI |

## 4. Functional Requirements

- **FR-01 (Gesture Tracking):** Capture webcam frames (`camera.py`), detect 21-point hand landmarks (`gesture_engine.py`), and map gestures to `pyautogui` actions (`gesture_mouse.py`, `gesture_mapping.py`).
- **FR-02 (Voice Commands):** Monitor microphone audio (`voice_wakeword.py`), transcribe/classify commands locally (`voice_engine.py`), and execute mapped OS actions (`voice_commands.py`, `voice_mapping.py`).
- **FR-03 (Backend API):** Serve REST and WebSocket endpoints (`python/gui_server.py`) for settings, custom gestures, system status, and live streams.
- **FR-04 (Web Dashboard):** Provide routes `/`, `/app`, `/app/settings`, `/app/trainer`, `/app/voice`, and `/app/gestures` (`Frontend/src/App.jsx`).
- **FR-05 (Persistence):** Store user settings in `chirogexv_settings.json` and custom gestures in `chirogexv_custom_gestures.json`.

## 5. Non-Functional Requirements

- **NFR-01 (Privacy):** All vision and voice inference runs locally without external cloud APIs.
- **NFR-02 (Standby Safety):** Backend starts in standby mode (`python/main.py --all`) and waits for explicit frontend permission (`/api/engines/start`) before activating camera/microphone.
- **NFR-03 (Validation):** Request payloads are validated via Pydantic v2 (`pydantic>=2.0.0`).

## 6. User Stories and Use Cases

- *As a user*, I want to grant camera/microphone permissions from the dashboard so that hardware is only activated when I am ready.
- *As a user*, I want to bind custom gestures to keyboard or mouse actions in `/app/trainer` so I can tailor shortcuts to my workflow.
- *As a user*, I want to configure cursor smoothing, click thresholds, and wake words in `/app/settings`.

## 7. Product Scope and Limitations

- **In Scope:** Local Windows/desktop gesture & voice automation, FastAPI server, React 19 + Three.js UI, JSON persistence.
- **Out of Scope:** Cloud synchronization, multi-user authentication, mobile native apps.

## 8. Dependencies and Constraints

- Requires Python 3.10+ with `requirements.txt` (`mediapipe`, `opencv-python`, `pyautogui`, `fastapi`, `torch`, `transformers`, `sounddevice`, `librosa`).
- Requires Node.js 18+ for `Frontend/` (`package.json`).
- Requires a physical webcam and microphone for live multimodal operation.

## 9. Success Criteria

- Frontend unit tests (`cd Frontend && npm test`) pass (`6/6` tests verified).
- Backend API endpoints respond with valid JSON and Pydantic-validated schemas.
- Gestures and voice commands trigger the configured `pyautogui` actions.

## 10. Current Implementation Status vs. Planned Requirements

| Requirement | Status | Notes |
|---|---|---|
| Gesture & Voice Engines | Implemented | Source modules in `python/` |
| FastAPI Server & WebSockets | Implemented | `python/gui_server.py` |
| React 19 + Three.js UI | Implemented & Tested | `Frontend/src/`, `npm test` passes 6/6 |
| Automated CI/CD & Headless Python Tests | Planned | See [TASK.md](TASK.md) |

---

*Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [DESIGN.md](DESIGN.md) · [TECH_STACK.md](TECH_STACK.md) · [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md)*
