# User Flow Documentation — Chirogexv

## 1. User Roles and Permissions

Chirogexv is a single-user local desktop application. There are no remote accounts or role-based access tiers; all users have full local access to the dashboard, settings, trainer, and voice controls.

## 2. Onboarding & Startup Journey

1. User runs `.\run_chirogexv.ps1` (or starts `python python/main.py --all` and `npm run dev` in `Frontend/`).
2. Backend boots FastAPI on `http://localhost:8000` in **standby mode**.
3. User opens `http://localhost:5173` (or `http://localhost:8000`) and navigates from `/` (Landing) to `/app` (Dashboard).
4. User grants Camera/Microphone permission, triggering `POST /api/engines/start`.

## 3. Main Navigation Flow

```mermaid
flowchart TD
    classDef ui fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef core fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    Start["Landing Page (/)"]:::ui --> Dash["Dashboard (/app)"]:::core
    Dash --> Gestures["Gesture Library (/app/gestures)"]:::core
    Dash --> Trainer["Gesture Trainer (/app/trainer)"]:::core
    Dash --> Voice["Voice Controller (/app/voice)"]:::core
    Dash --> Settings["Settings (/app/settings)"]:::core
    Dash -.->|Backend Unreachable| Offline["BackendOfflineModal"]:::ui
```

## 4. Feature-Specific Journeys

### Gesture Training (`/app/trainer`)
1. User opens `/app/trainer` and connects to `WS /trainer/stream`.
2. User records a custom hand gesture and selects a target OS action.
3. Frontend submits `POST /gestures`; backend persists it to `chirogexv_custom_gestures.json`.

### Settings Configuration (`/app/settings`)
1. User adjusts `camera_index`, `cursor_smoothing`, `click_threshold_px`, or `wakeword`.
2. Frontend submits `POST /settings`; backend validates via Pydantic and saves to `chirogexv_settings.json`.

### Error & Session Handling
- If the backend is offline, `BackendOfflineModal.jsx` informs the user.
- Pressing `Ctrl+C` in the backend terminal triggers `mouse_service.stop()` and `voice_service.stop()`.

---

*Related: [DESIGN.md](DESIGN.md) · [API_DOCUMENTATION.md](API_DOCUMENTATION.md) · [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md)*
