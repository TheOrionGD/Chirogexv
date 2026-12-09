# Database Schema Documentation — Chirogexv

## 1. Database Technology and Configuration

Chirogexv does **not** use an external SQL or NoSQL database server. Instead, it uses **local JSON file persistence** managed by `python/config.py` and `python/gui_server.py`:
- `chirogexv_settings.json` — Application and engine configuration.
- `chirogexv_custom_gestures.json` — User-defined custom gesture mappings.

## 2. Entities and Field Specifications

### 2.1 Settings (`chirogexv_settings.json`)

| Field | Type | Required | Default / Sample Value | Purpose |
|---|---|---|---|---|
| `camera_index` | `integer` | Yes | `0` | OpenCV webcam device index |
| `cursor_smoothing` | `integer` | Yes | `5` | Smoothing factor for cursor movement |
| `click_threshold_px` | `integer` | Yes | `30` | Pixel threshold for click detection |
| `drag_hold_time_sec` | `float` | Yes | `0.6` | Hold duration (seconds) to trigger drag |
| `double_click_time_sec` | `float` | Yes | `0.35` | Max interval (seconds) for double-click |
| `cooldown_period_sec` | `float` | Yes | `0.3` | Cooldown (seconds) between gesture triggers |
| `voice_commands_enabled` | `boolean` | Yes | `true` | Enable/disable voice command engine |
| `gesture_trainer_enabled` | `boolean` | Yes | `true` | Enable/disable gesture trainer mode |
| `wakeword` | `string` | Yes | `"GD"` | Wake word for voice command activation |

### 2.2 Custom Gestures (`chirogexv_custom_gestures.json`)

Stored as a JSON array (`[]` by default when no custom gestures are registered). Managed via `GET /gestures`, `POST /gestures`, and `DELETE /gestures/{name}` in `python/gui_server.py`.

## 3. Validation Rules and Data Lifecycle

- **Validation:** Incoming settings and gesture payloads are validated by Pydantic v2 models in `python/gui_server.py`.
- **Lifecycle:** Loaded on startup, updated via `POST /settings` or `POST /gestures`, and persisted to disk as formatted JSON.
- **Migrations & Seed Data:** Default settings are shipped in `chirogexv_settings.json`; `chirogexv_custom_gestures.json` ships as `[]`.

## 4. Example Record (`chirogexv_settings.json`)

```json
{
  "camera_index": 0,
  "cursor_smoothing": 5,
  "click_threshold_px": 30,
  "drag_hold_time_sec": 0.6,
  "double_click_time_sec": 0.35,
  "cooldown_period_sec": 0.3,
  "voice_commands_enabled": true,
  "gesture_trainer_enabled": true,
  "wakeword": "GD"
}
```

---

*Related: [API_DOCUMENTATION.md](API_DOCUMENTATION.md) · [ARCHITECTURE.md](ARCHITECTURE.md)*
