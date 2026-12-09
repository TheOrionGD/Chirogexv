# Security Policy — Chirogexv

## 1. Supported Versions

| Version | Supported |
|---|---|
| `2.5.3` | Yes |

## 2. Security Architecture Overview

- **Local-First Execution:** Chirogexv runs locally on `localhost` (`127.0.0.1` / `0.0.0.0:8000`) and does not transmit webcam frames or microphone audio to external cloud servers.
- **Standby Hardware Activation:** `python/main.py --all` starts in standby mode and waits for explicit frontend permission (`POST /api/engines/start`) before activating camera/microphone devices.
- **Input Validation:** FastAPI endpoints validate payloads using Pydantic v2 (`pydantic>=2.0.0`).
- **Secret Management:** No `.env` secrets or external API keys are required (`.env.example`).

## 3. Known Security Limitations

- The local FastAPI server does not implement user authentication or TLS; it is intended strictly for trusted local desktop environments.

## 4. Reporting a Vulnerability

Please report security vulnerabilities privately to the repository maintainer via GitHub ([TheOrionGD](https://github.com/TheOrionGD)) rather than opening a public issue.

---

*Related: [ARCHITECTURE.md](ARCHITECTURE.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)*
