# Technology Stack — Chirogexv

## 1. Programming Languages

- **Python (3.x):** Backend services, computer vision, audio/voice ML inference, CLI launcher, and OS automation.
- **JavaScript (ES Modules / JSX):** React 19 frontend application, routing, API utilities, and unit tests.

## 2. Frontend Frameworks and Libraries (`Frontend/package.json`)

| Technology | Version | Purpose |
|---|---|---|
| React | `19.2.7` | UI component framework |
| React DOM | `19.2.7` | DOM rendering |
| React Router DOM | `7.18.1` | Client-side routing (`/`, `/app/*`) |
| Three.js | `0.185.1` | 3D scenes and particle effects |
| Framer Motion | `12.42.2` | UI animations and transitions |
| Lucide React | `1.23.0` | Icon library |
| Tailwind CSS | `3.4.19` | Utility-first styling |
| `@tailwindcss/vite` | `4.3.2` | Vite Tailwind integration |

## 3. Backend Frameworks and Runtime (`requirements.txt`)

| Technology | Version | Purpose |
|---|---|---|
| FastAPI | `>=0.111.0` | REST API and WebSocket server (`python/gui_server.py`) |
| Uvicorn | `>=0.29.0` | ASGI server |
| Pydantic | `>=2.0.0` | Request/response schema validation |
| Rich | `>=13.0.0` | CLI banners and interactive terminal menu (`python/main.py`) |
| PyAutoGUI | `>=0.9.54` | OS-level mouse and keyboard automation |
| NumPy | `>=1.24.0` | Numerical array processing |

## 4. Database Technologies

- **Local JSON Files:** `chirogexv_settings.json` and `chirogexv_custom_gestures.json` (no external SQL/NoSQL database server).

## 5. Authentication Technologies

- None. Chirogexv is a local-first desktop application running on `localhost`.

## 6. AI / ML Libraries

| Technology | Version | Purpose |
|---|---|---|
| MediaPipe | `>=0.10.0` | 21-point hand landmark detection (`hand_landmarker.task`) |
| OpenCV (`opencv-python`) | `>=4.8.0` | Webcam video capture and frame processing |
| PyTorch (`torch`) | `>=2.1.0` | Deep learning runtime for voice engine |
| Transformers | `>=4.35.0` | Hugging Face audio/speech inference |
| SoundDevice | `>=0.4.6` | Microphone audio capture |
| SoundFile | `>=0.12.1` | Audio file I/O |
| Librosa | `>=0.10.0` | Audio feature extraction |

## 7. Build Tools and Package Managers

- **Vite (`8.1.0`)** + `@vitejs/plugin-react` (`6.0.2`) for frontend dev server and bundling.
- **Oxlint (`1.69.0`)** for frontend linting (`npm run lint`).
- **Node.js Test Runner** (`node --test src/__tests__/*.test.js`) for frontend unit tests.
- **pip** (`requirements.txt`) and **npm** (`Frontend/package.json`) for dependency management.

## 8. Infrastructure and Deployment Tools

- **Windows PowerShell (`run_chirogexv.ps1`):** Launches both the Vite dev server (`:5173`) and FastAPI backend (`:8000`).
- **Static Serving:** FastAPI mounts the built `Frontend/dist` bundle at `http://localhost:8000`.

## 9. Configured vs. Operationally Verified Integrations

- **Verified in current session:** Frontend build/test tooling (`npm test` passed `6/6` tests).
- **Configured (requires full Python environment):** `pytest` suite (`tests/*.py`, `python/test_mappings.py`) and live MediaPipe/PyTorch/PyAutoGUI execution.

---

*Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [PRD.md](PRD.md) · [README.md](README.md)*
