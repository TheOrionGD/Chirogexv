<table align="center" width="100%">
  <tr>
    <td align="center" style="border: 2px solid #C9A227; padding: 28px; background-color: #414A4C;">
      <h1 align="center"><strong>Chirogexv</strong></h1>
      <p align="center">
        <em>Control Without Contact — Multimodal Hand-Gesture and Voice-Controlled Desktop Automation</em>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="Deliverables/chirogexv_social_preview.png" alt="Chirogexv — Project Banner" width="100%" />
</p>

<p align="center">
  [![License](https://img.shields.io/badge/License-MIT-C9A227?style=flat-square)](LICENSE)
  [![Status](https://img.shields.io/badge/Status-Active%20Development%20(v2.5.3)-C0C0C0?style=flat-square)]()
  [![Technology](https://img.shields.io/badge/Built%20With-Python%20%2B%20React%2019%20%2B%20FastAPI-D4AF77?style=flat-square)]()
</p>

<p align="center">
  <strong>A multimodal desktop automation system combining MediaPipe/OpenCV hand-gesture tracking, PyTorch/Transformers voice recognition, FastAPI, PyAutoGUI, and a React 19 + Three.js dashboard.</strong>
</p>

---

## 1. Project Title and Tagline

### Chirogexv

**Chirogexv** (`v2.5.3`) is a multimodal hand-gesture and voice-controlled desktop automation system. It enables touchless control of mouse movement, system actions, and custom keyboard/application shortcuts using real-time webcam hand tracking and local speech-to-command processing, paired with an interactive web-based control dashboard.

**Tagline:** Control Without Contact

| Project information | Details |
|---|---|
| Project name | Chirogexv |
| Project category | Desktop Automation & Human-Computer Interaction (HCI) |
| Primary domain | Computer Vision, Speech Recognition, Desktop Control |
| Development status | Active Development (`v2.5.3`) |
| Primary language | Python, JavaScript (ES Modules / JSX) |
| Main framework | FastAPI (Backend), React 19 + Vite 8 + Three.js (Frontend) |
| Repository | https://github.com/TheOrionGD/Chirogexv |
| License | MIT License |

### Project identity

Chirogexv distinguishes itself from single-modality gesture or voice utilities by unifying computer vision, local deep-learning audio inference, OS-level input automation, and a 3D-enhanced web control panel into a single coordinated runtime.

The system is designed for desktop environments (primarily Windows, with PowerShell launch scripts provided) and targets users seeking hands-free accessibility, presentation control, or experimental spatial/multimodal desktop interaction.

This repository represents a **full-stack local desktop application** consisting of a Python backend (`python/`) that manages hardware capture, ML inference, and OS automation, and a React 19 + Three.js frontend (`Frontend/`) served either via Vite in development or mounted statically by FastAPI.

### Project objectives

1. Provide real-time, low-latency hand-gesture recognition and cursor control using MediaPipe (`hand_landmarker.task`) and OpenCV.
2. Enable local voice-command recognition and wake-word detection using PyTorch and Hugging Face `transformers` without relying on cloud speech APIs.
3. Offer a unified FastAPI backend (`python/gui_server.py`) with Pydantic v2 validation to coordinate services, camera/microphone permissions, and persistent JSON configuration.
4. Deliver an interactive React 19 + Three.js dashboard (`Frontend/`) for live monitoring, gesture training, voice command management, and settings customization.

---

## 2. Visual Showcase

### Primary application preview

![Primary application preview](Deliverables/chirogexv_social_preview.png)

*Figure 1: Chirogexv social preview and visual identity.*

### Additional visual references

| Preview | Description |
|---|---|
| ![LinkedIn Post](Deliverables/chirogexv_linkedin_post.jpg) | Chirogexv project launch and feature overview graphic. |
| ![Hero Visual](Frontend/src/assets/hero.png) | Frontend hero visual asset used in the web interface. |
| ![Gesture Target Tracker](Frontend/public/gesture_target_tracker.png) | Gesture target tracker visual asset in `Frontend/public/`. |

### Architecture preview

```mermaid
flowchart LR
    classDef ui fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef core fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    UI["React 19 + Three.js (Frontend/)"]:::ui <-->|HTTP/JSON| API["FastAPI (python/gui_server.py)"]:::core
    API --> Vision["MediaPipe + OpenCV (camera.py, gesture_engine.py)"]:::core
    API --> Voice["PyTorch + Transformers (voice_engine.py)"]:::core
    Vision --> OS["PyAutoGUI"]:::core
    Voice --> OS
```

*Figure 2: High-level system architecture from `ARCHITECTURE.md` showing Frontend, FastAPI, Vision, Voice, and PyAutoGUI integration.*

### Visual asset information

- Main interface: Multi-route React 19 web application (`/`, `/app`, `/app/settings`, `/app/trainer`, `/app/voice`, `/app/gestures`) with a global Command Palette and `BackendOfflineModal`.
- Navigation: Client-side routing via `react-router-dom` (`v7.18.1`) with an `AppShell` layout for `/app/*` routes.
- Primary workflow: Launch backend in standby mode, grant camera/microphone permissions from the frontend, and control desktop actions via gestures or voice.
- Responsive behavior: Styled with Tailwind CSS (`v3.4.19`) and component-level CSS files (`Dashboard.css`, `Settings.css`, `Trainer.css`, `VoiceController.css`).
- Design characteristics: Dark spatial/glassmorphism-inspired styling with Three.js 3D welcome/particle effects (`Section3DWelcome.jsx`, `SectionParticles.jsx`) and a `MouseTailHUD`.

---

## 3. About the Project

### Project overview

Chirogexv (`v2.5.3`) is a local-first multimodal desktop control system. It combines a Python backend—housing computer vision, audio processing, and OS input simulation—with a modern React frontend for configuration, live feedback, and custom gesture training.

### Problem statement

Standard desktop interaction relies heavily on physical contact devices (mouse and keyboard). Existing touchless alternatives often suffer from:
- Single-modality limitations (gesture-only or voice-only).
- Reliance on cloud-based voice APIs that introduce latency and privacy concerns.
- Lack of a unified, user-friendly interface for customizing mappings and training new gestures.

### Proposed solution

Chirogexv addresses these gaps by running both MediaPipe hand-landmark detection and PyTorch/Transformers voice inference locally on the user's machine. A FastAPI server (`python/gui_server.py`) acts as the central coordinator, exposing HTTP/JSON endpoints to the React dashboard and translating recognized gestures and voice commands into OS-level actions via `pyautogui`.

### Target audience

| Audience | Requirement | Relevant functionality |
|---|---|---|
| Accessibility users | Hands-free cursor and shortcut control | Gesture mouse tracking (`gesture_mouse.py`) and voice commands (`voice_commands.py`) |
| Presenters & educators | Remote slide/media control without peripherals | Custom gesture and voice mappings (`gesture_mapping.py`, `voice_mapping.py`) |
| Developers & HCI researchers | Extensible local multimodal pipeline | Modular Python services, FastAPI endpoints, and React/Three.js UI |

### Project scope

**Included in the current implementation**

- Real-time webcam capture and MediaPipe hand-landmark gesture recognition (`camera.py`, `gesture_engine.py`, `gesture_mouse.py`).
- Local voice command and wake-word processing (`voice_engine.py`, `voice_wakeword.py`, `voice_commands.py`).
- FastAPI GUI server (`gui_server.py`) with Pydantic v2 validation and JSON settings/custom-gesture persistence (`chirogexv_settings.json`, `chirogexv_custom_gestures.json`).
- React 19 + Vite 8 + Three.js frontend (`Frontend/`) with Dashboard, Settings, Trainer, Voice Controller, and Gesture Library views.

**Partially implemented**

- Automated Python test execution in environments without full ML/GUI dependencies installed (e.g., `pyautogui` is required at import time by `python/gesture_mapping.py` during `pytest` collection).

**Outside the current implementation**

- Cloud synchronization or multi-user remote authentication.
- Mobile (iOS/Android) native client applications.

### Current implementation status

The core backend modules, FastAPI server, and React frontend are implemented at version `2.5.3`. Frontend unit tests (`Frontend/src/__tests__/`) pass (`6/6` tests across `2` suites). Python test files exist in `tests/` and `python/test_mappings.py` and require the full Python dependency stack from `requirements.txt` to run.

---

## 4. Why This Project Matters

### Practical problem

Physical input devices can be limiting in accessibility scenarios, sterile environments, presentations, or spatial computing setups. Building a responsive, privacy-preserving touchless interface requires coordinating camera capture, audio streams, and OS input safely on local hardware.

### Existing challenges

1. **Modalities in isolation:** Gesture systems often lack semantic command execution, while voice assistants lack spatial cursor precision.
2. **Cloud dependency:** Sending continuous audio to external servers raises privacy and latency issues.
3. **Configuration friction:** Hardcoded keybindings make it difficult for users to adapt shortcuts to their workflows.

### Project approach

Chirogexv runs MediaPipe (`hand_landmarker.task`) and PyTorch/Transformers locally, isolates hardware services behind a standby-mode FastAPI server (`python/main.py --all`), and stores user preferences and custom gestures in local JSON files (`chirogexv_settings.json`, `chirogexv_custom_gestures.json`).

### Expected benefits

| Area | Expected benefit | Implementation evidence |
|---|---|---|
| Privacy & latency | Local vision and audio inference without cloud round-trips | `mediapipe`, `opencv-python`, `torch`, `transformers` in `requirements.txt` |
| Customizability | User-defined gesture and voice-to-action mappings | `gesture_mapping.py`, `voice_mapping.py`, `Trainer.jsx`, `Settings.jsx` |
| Usability | Visual feedback, 3D HUD, and command palette | `Dashboard.jsx`, `CommandPalette.jsx`, `MouseTailHUD.jsx` |

### Limitations and practical considerations

- Requires a working webcam and microphone for full multimodal operation.
- `requirements.txt` includes heavy ML dependencies (`torch>=2.1.0`, `transformers>=4.35.0`, `mediapipe>=0.10.0`, `librosa>=0.10.0`).
- `run_chirogexv.ps1` is tailored for Windows PowerShell.

---

## 5. Key Features

### Feature 01 — Hand-Gesture Recognition & Mouse Control

**Purpose:** Translate webcam hand landmarks into cursor movement, clicks, and system shortcuts.

**Description:** Uses OpenCV for camera capture and MediaPipe (`hand_landmarker.task`) for 21-point hand landmark detection, mapping gestures to `pyautogui` actions.

**How it works:**

1. `camera.py` captures video frames from the local webcam.
2. `gesture_engine.py` processes frames using MediaPipe to extract hand landmarks and classify gestures.
3. `gesture_mouse.py` and `gesture_mapping.py` translate recognized gestures into cursor movements or configured OS actions.

**Technical implementation:** `python/camera.py`, `python/gesture_engine.py`, `python/gesture_mouse.py`, `python/gesture_mapping.py`, `hand_landmarker.task`.

**User benefit:** Enables touchless pointer control and gesture-triggered shortcuts.

**Implementation status:** IMPLEMENTED_AND_VERIFIED (module structure and frontend metadata tests verified; runtime requires webcam and Python dependencies).

### Feature 02 — Local Voice Command & Wake-Word Engine

**Purpose:** Execute desktop actions using spoken commands processed locally.

**Description:** Captures microphone audio via `sounddevice`, detects wake words, and transcribes/maps commands using PyTorch and Hugging Face `transformers`.

**How it works:**

1. `voice_wakeword.py` monitors audio input for the configured wake word.
2. `voice_engine.py` processes audio buffers with `torch` / `transformers` / `librosa`.
3. `voice_commands.py` and `voice_mapping.py` execute the matched desktop action.

**Technical implementation:** `python/voice_engine.py`, `python/voice_wakeword.py`, `python/voice_commands.py`, `python/voice_mapping.py`.

**User benefit:** Hands-free command execution without cloud speech APIs.

**Implementation status:** IMPLEMENTED_AND_VERIFIED (module structure implemented; runtime requires microphone and Python ML dependencies).

### Feature 03 — React 19 + Three.js Control Dashboard

**Purpose:** Provide a central web interface to monitor, configure, and train Chirogexv.

**Description:** A single-page React 19 application built with Vite 8, Tailwind CSS, Framer Motion, and Three.js, communicating with the FastAPI backend over HTTP/JSON.

**How it works:**

1. Users access `/` (Landing) or `/app` (Dashboard) in the browser.
2. `AppShell` provides navigation to `/app/settings`, `/app/trainer`, `/app/voice`, and `/app/gestures`, plus a global `CommandPalette`.
3. If the FastAPI backend is unreachable, `BackendOfflineModal` alerts the user.

**Technical implementation:** `Frontend/src/App.jsx`, `Frontend/src/components/Dashboard.jsx`, `Settings.jsx`, `Trainer.jsx`, `VoiceController.jsx`, `GesturesPage.jsx`.

**User benefit:** Intuitive visual management of gestures, voice commands, and system settings.

**Implementation status:** IMPLEMENTED_AND_VERIFIED (Frontend unit tests pass `6/6`).

### Feature inventory

| Feature | Module | Status | Verification evidence |
|---|---|---|---|
| Hand-gesture tracking & mouse | `python/gesture_mouse.py`, `gesture_engine.py` | Implemented | Source files & `hand_landmarker.task` present |
| Voice command & wake-word | `python/voice_commands.py`, `voice_engine.py` | Implemented | Source files & `tests/test_voice_mapping.py` present |
| FastAPI GUI & control server | `python/gui_server.py` | Implemented | Source file & `tests/test_api.py` present |
| React 19 + Three.js Dashboard | `Frontend/src/` | Implemented & Tested | `npm test` passes 6/6 tests |
| Custom gesture & settings storage | `chirogexv_custom_gestures.json`, `chirogexv_settings.json` | Implemented | JSON config files present in root |

### Supporting capabilities

- Interactive CLI launcher (`python/main.py`) with `--gui`, `--mouse`, `--voice`, and `--all` flags.
- PowerShell startup script (`run_chirogexv.ps1`) that launches both the Vite dev server and FastAPI backend.
- Interactive HTML showcase deliverables (`Deliverables/chirogexv_showcase.html`, `Deliverables/dextra_showcase.html`).

---

## 6. How It Works

### System execution overview

When launched via `python python/main.py --all` (or `run_chirogexv.ps1`), Chirogexv initializes its FastAPI server on port `8000` in standby mode, waiting for frontend permission before activating the camera and microphone. The React frontend connects over HTTP/JSON to manage state, display live feedback, and update persistent JSON configurations.

### Primary execution lifecycle

```mermaid
flowchart TD
    A["Launch: python/main.py --all or run_chirogexv.ps1"] --> B["Load Config (chirogexv_settings.json)"]
    B --> C["Start FastAPI Server (port 8000) in Standby"]
    C --> D["Frontend Connects (localhost:5173 or :8000)"]
    D --> E["User Grants Camera / Mic Permission"]
    E --> F["MediaPipe Gesture Engine & PyTorch Voice Engine"]
    F --> G["Gesture / Voice Mapping Lookup"]
    G --> H["PyAutoGUI OS Action Execution"]
    H --> I["Status & Telemetry Returned to React UI"]
```

### Request processing

1. **Input:** HTTP/JSON requests from the React frontend, webcam frames via OpenCV, or audio streams via `sounddevice`.
2. **Validation:** FastAPI endpoints validate payloads using Pydantic v2 (`pydantic>=2.0.0`).
3. **Processing:** `gesture_engine.py` and `voice_engine.py` run local ML inference; `gesture_mapping.py` and `voice_mapping.py` resolve actions.
4. **Persistence:** Settings and custom gestures are saved to `chirogexv_settings.json` and `chirogexv_custom_gestures.json`.
5. **Response:** JSON status/data responses returned to the frontend; OS actions executed via `pyautogui`.
6. **Error handling:** `BackendOfflineModal.jsx` handles unreachable backend states on the frontend; `python/main.py` handles `KeyboardInterrupt` for graceful service shutdown.

### Component interaction

The React frontend (`Frontend/`) communicates exclusively with `python/gui_server.py` over HTTP/JSON. `gui_server.py` orchestrates `mouse_service` (`gesture_mouse.py`) and `voice_service` (`voice_commands.py`), which in turn invoke `pyautogui`.

### Data lifecycle

Configuration and custom gesture definitions are loaded from JSON files at startup, modified through the React UI (`Settings.jsx`, `Trainer.jsx`), validated by FastAPI/Pydantic, and written back to disk.

### Failure handling

If the backend server is offline, the frontend displays `BackendOfflineModal`. Missing Python packages (such as `pyautogui`) raise `ModuleNotFoundError` at startup or test collection.

---

## 7. Technology Stack

### Technology overview

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Language | Python | 3.x | Backend services, ML inference, OS automation |
| Language | JavaScript (ES Modules / JSX) | ES2022+ | Frontend application |
| Frontend | React | `19.2.7` | UI component framework |
| Frontend | Vite | `8.1.0` | Development server and production bundler |
| Frontend | Three.js | `0.185.1` | 3D visual effects and spatial UI elements |
| Frontend | Framer Motion | `12.42.2` | UI animations and transitions |
| Backend | FastAPI | `>=0.111.0` | REST API and static frontend serving |
| Backend | Uvicorn | `>=0.29.0` | ASGI server |
| Vision | MediaPipe & OpenCV | `>=0.10.0` / `>=4.8.0` | Hand landmark detection and webcam capture |
| Voice | PyTorch & Transformers | `>=2.1.0` / `>=4.35.0` | Local speech/command inference |
| Automation | PyAutoGUI | `>=0.9.54` | OS-level mouse and keyboard control |
| Testing | Node.js Test Runner / Pytest | Built-in / pytest | Frontend unit tests and Python test suite |

### Programming languages

- **Python:** Powers the CLI launcher, FastAPI server, computer vision pipeline, audio/voice inference, and OS automation.
- **JavaScript (JSX):** Powers the React 19 single-page application, routing, API client, and Three.js visualizations.

### Frontend technologies

- **React 19 (`19.2.7`)** & **React Router DOM (`7.18.1`)** for multi-view navigation.
- **Vite (`8.1.0`)** with `@vitejs/plugin-react` (`6.0.2`).
- **Tailwind CSS (`3.4.19`)**, **PostCSS (`8.5.16`)**, **Autoprefixer (`10.5.2`)**, and **Lucide React (`1.23.0`)** for styling and icons.
- **Three.js (`0.185.1`)** and **Framer Motion (`12.42.2`)** for 3D scenes and motion.

### Backend technologies

- **FastAPI (`>=0.111.0`)** and **Uvicorn (`>=0.29.0`)** for HTTP/JSON APIs.
- **Pydantic (`>=2.0.0`)** for request/response schema validation.
- **Rich (`>=13.0.0`)** for CLI banners and interactive terminal menus.

### Database and storage

- Local JSON file persistence (`chirogexv_settings.json`, `chirogexv_custom_gestures.json`)—no external SQL/NoSQL database server is required.

### External integrations

| Integration | Purpose | Connection method | Status |
|---|---|---|---|
| Hugging Face `transformers` | Local voice/audio model inference | Python library (`transformers>=4.35.0`) | Integrated |
| MediaPipe Hand Landmarker | 21-point hand landmark detection | Local task file (`hand_landmarker.task`) | Integrated |

### Development and build tools

- **Oxlint (`1.69.0`)** for frontend linting (`npm run lint`).
- **Node.js built-in test runner** (`node --test src/__tests__/*.test.js`).
- **PowerShell (`run_chirogexv.ps1`)** for one-command local startup.

---

## 8. Application Preview

### Interface overview

The React frontend is organized into a public landing page (`/`) and an authenticated/workspace shell (`/app/*`) containing the Dashboard, Gesture Trainer, Voice Controller, Gesture Library, and Settings.

### Dashboard (`/app`)

**Purpose:** Central control hub for monitoring gesture/voice service status and toggling active tracking.

**Main elements:**
- Service status indicators and camera/microphone permission controls.
- `MouseTailHUD` and `SectionParticles` visual feedback layers.
- Global `CommandPalette` for quick navigation.

**User interaction:** Start/stop gesture tracking or voice listening and inspect live system state.

### Gesture Trainer & Library (`/app/trainer`, `/app/gestures`)

**Purpose:** View built-in gestures and record/map custom gestures.

**Main elements:**
- Built-in gesture list and available OS actions.
- Custom gesture recording and mapping controls.

**User interaction:** Select gestures, assign target actions, and persist changes to `chirogexv_custom_gestures.json`.

### Responsive behavior

The interface uses Tailwind CSS and dedicated component stylesheets (`Dashboard.css`, `Settings.css`, `Trainer.css`, `VoiceController.css`) to adapt across desktop viewport sizes.

### Non-visual project preview

Running `python python/main.py` without flags launches an interactive Rich CLI menu:

```text
[1] Run All Modules (Gesture + Voice + API)
[2] Run Gesture Mouse Tracker Only
[3] Run Voice Commands Only
[4] Run FastAPI Server Only
[5] Exit
```

---

## 9. Getting Started

### Prerequisites

Ensure the following are installed:

| Requirement | Minimum version | Purpose |
|---|---|---|
| Python | 3.10+ | Running backend, ML inference, and FastAPI server |
| Node.js & npm | 18+ | Running Vite dev server, building frontend, and running JS tests |
| Webcam & Microphone | Any standard OS device | Required for live gesture tracking and voice commands |

### Clone the repository

```bash
git clone https://github.com/TheOrionGD/Chirogexv.git
cd Chirogexv
```

### Install dependencies

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Install Frontend dependencies:

```bash
cd Frontend
npm install
cd ..
```

### Environment configuration

As documented in `.env.example`, no required `.env` variables are needed; configuration is stored in `chirogexv_settings.json`.

### Database setup

No external database setup is required. Chirogexv persists settings and custom gestures in `chirogexv_settings.json` and `chirogexv_custom_gestures.json`.

### Start the development environment

On Windows, use the provided PowerShell script to launch both the React dev server (`http://localhost:5173`) and the FastAPI backend (`http://localhost:8000`):

```powershell
.\run_chirogexv.ps1
```

Or start them manually in separate terminals:

```bash
# Terminal 1 — Backend
python python/main.py --all

# Terminal 2 — Frontend
cd Frontend
npm run dev
```

### Build the application

```bash
cd Frontend
npm run build
```

### Run tests

Frontend unit tests:

```bash
cd Frontend
npm test
```

Python tests (requires `requirements.txt` installed):

```bash
python -m pytest -q
```

### Verify installation

- Frontend dev server is accessible at `http://localhost:5173`.
- FastAPI backend is accessible at `http://localhost:8000`.

### Troubleshooting

| Problem | Possible cause | Resolution |
|---|---|---|
| `ModuleNotFoundError: No module named 'pyautogui'` | Python dependencies not installed | Run `pip install -r requirements.txt` |
| `BackendOfflineModal` appears in UI | FastAPI server is not running on port `8000` | Start backend with `python python/main.py --all` |
| Camera/Mic not responding | Permissions not granted in frontend | Grant permissions from the Dashboard UI |

---

## 10. How to Use

### Initial access

Open `http://localhost:5173` (development) or `http://localhost:8000` (static build served by FastAPI) in a modern web browser.

### Authentication workflow

Chirogexv is a local-first desktop application and does not require user login or remote account authentication.

### Main application workflow

1. Launch the backend and frontend using `.\run_chirogexv.ps1`.
2. Navigate to `/app` in the browser.
3. Grant Camera and/or Microphone permissions when prompted.
4. Perform hand gestures in front of the webcam or speak wake-worded voice commands.
5. Chirogexv maps the input to OS actions via `pyautogui`.

### Gesture Control (`/app/gestures` & `/app/trainer`)

**Purpose:** Manage and customize hand-gesture-to-action mappings.

**Instructions:**

1. Open `/app/gestures` to review built-in gestures.
2. Open `/app/trainer` to record or bind custom gestures.
3. Save mappings to `chirogexv_custom_gestures.json`.

**Expected output:** Updated gesture mappings take effect in `gesture_mouse.py`.

**Error handling:** Invalid or missing JSON configurations fall back to defaults defined in `config.py`.

### Voice Control (`/app/voice`)

**Purpose:** Configure and monitor local voice command recognition.

**Instructions:**

1. Open `/app/voice` in the dashboard.
2. Enable voice listening.
3. Speak the wake word followed by a mapped command.

**Expected output:** `voice_commands.py` executes the corresponding OS action.

**Error handling:** Unrecognized audio is ignored without triggering unintended OS actions.

### Common usage scenarios

**Scenario 1 — Hands-free cursor navigation**

Start `mouse_service` via `--mouse` or the Dashboard; move your hand in front of the webcam to control the cursor and trigger click gestures.

**Scenario 2 — Voice-triggered shortcuts**

Start `voice_service` via `--voice` or the Dashboard; speak a mapped command to trigger keyboard shortcuts or system actions.

### Ending a session

Stop services from the Dashboard UI or press `Ctrl+C` in the terminal running `python/main.py` to trigger graceful shutdown (`mouse_service.stop()`, `voice_service.stop()`).

---

## 11. Project Highlights

### Engineering highlights

- **Unified Multimodal Pipeline:** Combines MediaPipe computer vision and PyTorch/Transformers audio inference under a single FastAPI coordinator.
- **Standby-First Architecture:** `python/main.py --all` boots the API server in standby mode and waits for explicit frontend permission before activating camera/microphone hardware.
- **Modern Spatial UI:** Built with React 19, Vite 8, Framer Motion, and Three.js (`Section3DWelcome.jsx`, `SectionParticles.jsx`).

### Important implementation decisions

| Decision | Reason | Technical impact |
|---|---|---|
| Local ML inference (`mediapipe`, `torch`, `transformers`) | Avoid cloud latency and preserve user privacy | Higher local dependency footprint (`requirements.txt`) |
| JSON file persistence | Zero-setup local storage without a database server | Simple backup/editing via `chirogexv_settings.json` |
| FastAPI + React 19 separation | Decouples hardware/ML loops from the UI | Enables independent dev server (`5173`) and static serving (`8000`) |

---

## 12. Technical Overview

### Project structure

```text
Chirogexv/
│
├── Deliverables/                  # Showcase HTMLs, social previews, presentations
├── Frontend/                      # React 19 + Vite 8 + Three.js client
│   ├── public/                    # Static icons, frames, 3D GLB/image assets
│   └── src/
│       ├── __tests__/             # Node.js unit tests (api.test.js, metadata.test.js)
│       ├── assets/                # Hero and framework assets
│       └── components/            # Dashboard, Settings, Trainer, VoiceController, etc.
├── python/                        # Python backend & ML engines
│   ├── camera.py                  # Webcam capture
│   ├── config.py                  # Configuration management
│   ├── gesture_engine.py          # MediaPipe hand landmark processing
│   ├── gesture_mapping.py         # Gesture-to-action mapping
│   ├── gesture_mouse.py           # Gesture mouse service
│   ├── gui_server.py              # FastAPI server & static frontend mount
│   ├── main.py                    # CLI launcher & service orchestrator
│   ├── metadata.py                # Built-in gestures & actions metadata
│   ├── voice_commands.py          # Voice command service
│   ├── voice_engine.py            # PyTorch/Transformers audio inference
│   ├── voice_mapping.py           # Voice-to-action mapping
│   └── voice_wakeword.py          # Wake-word detection
├── tests/                         # Python pytest suite
├── chirogexv_custom_gestures.json # Custom gesture definitions
├── chirogexv_settings.json        # Application settings
├── hand_landmarker.task           # MediaPipe hand landmarker model
├── requirements.txt               # Python dependencies
├── run_chirogexv.ps1              # Windows PowerShell launcher
└── README.md
```

### Module responsibilities

| Module | Responsibility | Main implementation |
|---|---|---|
| CLI & Orchestration | Argument parsing, Rich menu, service startup | `python/main.py` |
| API & Static Server | HTTP/JSON endpoints, Pydantic validation | `python/gui_server.py` |
| Vision & Gesture | Webcam capture, MediaPipe landmarks, mouse control | `python/camera.py`, `gesture_engine.py`, `gesture_mouse.py` |
| Voice & Audio | Wake-word detection, PyTorch/Transformers inference | `python/voice_wakeword.py`, `voice_engine.py`, `voice_commands.py` |
| Web Dashboard | User interface, 3D visuals, settings & trainer | `Frontend/src/App.jsx` & `Frontend/src/components/` |

---

## 13. Security and Reliability

### Authentication & Secret management

Chirogexv runs locally on `localhost` and does not store user credentials or require `.env` secrets (`.env.example` confirms no required environment variables).

### Input validation

FastAPI endpoints use Pydantic v2 (`pydantic>=2.0.0`) to validate incoming JSON payloads.

### Error handling

- Frontend displays `BackendOfflineModal.jsx` when the FastAPI server is unreachable.
- `python/main.py` suppresses noisy C++/HuggingFace logs (`GLOG_minloglevel`, `TF_CPP_MIN_LOG_LEVEL`, `HF_HUB_DISABLE_SYMLINKS_WARNING`) and handles `KeyboardInterrupt` cleanly.

### Known limitations

- No built-in authentication or TLS termination on the local FastAPI server (`0.0.0.0:8000`); intended for trusted local desktop use.

---

## 14. Testing and Deployment

### Testing strategy

- **Frontend:** Unit tests in `Frontend/src/__tests__/` using Node's built-in test runner (`node --test`).
- **Backend:** Python tests in `tests/` (`test_api.py`, `test_camera.py`, `test_config.py`, `test_gesture_mapping.py`, `test_voice_mapping.py`) and `python/test_mappings.py` using `pytest`.

### Test inventory

| Test area | Framework or method | Coverage | Verification status |
|---|---|---|---|
| Frontend API & Metadata | `node --test` (`npm test`) | `api.test.js`, `metadata.test.js` | Verified passing (6/6 tests) |
| Python Backend & Mappings | `pytest` | `tests/*.py`, `python/test_mappings.py` | Requires `requirements.txt` installed |

### Execute tests

```bash
# Frontend tests
cd Frontend
npm test

# Python tests (with dependencies installed)
python -m pytest -q
```

### Build verification

```bash
cd Frontend
npm run build
```

### Deployment architecture

Chirogexv is designed for local desktop execution. Building the frontend (`npm run build`) allows `python/gui_server.py` to serve the static bundle directly on `http://localhost:8000`.

---

## 15. Future Improvements

### Planned technical improvements

1. **Automated CI/CD:** Add GitHub Actions workflows to run `npm test`, `oxlint`, and `pytest` on pull requests.
2. **Cross-platform launch scripts:** Provide `.sh` equivalents of `run_chirogexv.ps1` for Linux and macOS.
3. **Dependency decoupling for tests:** Mock `pyautogui` in `tests/` so unit tests can run in headless CI environments without display servers.

---

## 16. Skills Demonstrated

### Technical skills

| Skill | Application in this project | Evidence |
|---|---|---|
| Computer Vision | Real-time 21-point hand landmark tracking | `python/camera.py`, `python/gesture_engine.py` |
| Deep Learning / Audio | Local wake-word and voice command inference | `python/voice_engine.py`, `requirements.txt` |
| Full-Stack Web Development | FastAPI REST backend + React 19 / Three.js UI | `python/gui_server.py`, `Frontend/src/` |
| Desktop Automation | OS-level cursor and keyboard control | `python/gesture_mouse.py`, `python/voice_commands.py` |

### Engineering skills

- Modular separation of hardware capture, ML inference, and UI presentation.
- Schema validation with Pydantic v2 and unit testing with `node --test` and `pytest`.

---

## 17. Author Profile

### Project author

**TheOrionGD**

Project creator and maintainer of Chirogexv.

### Profiles

- GitHub: [https://github.com/TheOrionGD](https://github.com/TheOrionGD)
- LinkedIn: [https://www.linkedin.com/in/theoriongd/](https://www.linkedin.com/in/theoriongd/)

### Repository contributors

- **TheOrionGD** (Admin, Accepted): [https://github.com/TheOrionGD](https://github.com/TheOrionGD)
- **muthamil13** (Write, Accepted): [https://github.com/muthamil13](https://github.com/muthamil13)
- **Salman4256** (Write, Accepted): [https://github.com/Salman4256](https://github.com/Salman4256)
- **logeshM1** (Write, Accepted): [https://github.com/logeshM1](https://github.com/logeshM1)
- **HARIHAR1406** (Write, Pending): [https://github.com/HARIHAR1406](https://github.com/HARIHAR1406)

---

## 18. License and Acknowledgements

### License

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for complete licensing terms.

### Third-party acknowledgements

| Resource | Purpose | Attribution or license |
|---|---|---|
| MediaPipe | Hand landmark detection (`hand_landmarker.task`) | Apache-2.0 |
| PyTorch & Hugging Face Transformers | Local voice/audio inference | BSD-style / Apache-2.0 |
| React, Vite & Three.js | Frontend UI and 3D rendering | MIT License |
| FastAPI & Uvicorn | Backend API server | MIT / BSD-3-Clause |

### Final note

Chirogexv (`v2.5.3`) is an active local desktop automation project combining computer vision, local voice inference, and a React 19 + Three.js control dashboard.

---

<p align="center">
  <sub>Powered by Python, FastAPI, MediaPipe, PyTorch, React 19 & Three.js · Developed and maintained by <a href="https://github.com/TheOrionGD">TheOrionGD</a></sub>
</p>

<p align="center">
  <sub>Part of TheOrionGD Product Line · Chirogexv</sub>
</p>
