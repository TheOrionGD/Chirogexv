# UI/UX Design Documentation — Chirogexv

## 1. Design Philosophy and Principles

Chirogexv's interface is designed around a **dark spatial / glassmorphism** aesthetic ("Control Without Contact"), pairing high-contrast silver and gold accents with interactive 3D elements to provide immediate visual feedback for touchless desktop control.

## 2. Colour Palette and Typography

The project uses a consistent silver and gold visual identity across documentation, diagrams, and branding:

| Role | Hex | Usage |
|---|---|---|
| Charcoal Slate | `#414A4C` | Primary dark surface / diagram core nodes |
| Burnished Gold | `#C9A227` | Primary borders, badges, highlights |
| Warm Gold | `#D4AF77` | Secondary accents and technology badges |
| Silver | `#C0C0C0` | Status badges, secondary borders |
| Off-White / Ivory | `#F8F6F0` | High-contrast text and light UI nodes |

## 3. Spacing, Sizing, and Layout System

- **Styling Engine:** Tailwind CSS (`v3.4.19`) with PostCSS (`8.5.16`) and Autoprefixer (`10.5.2`), supplemented by component-level CSS files (`Dashboard.css`, `Settings.css`, `Trainer.css`, `VoiceController.css`, `CommandPalette.css`, `BackendOfflineModal.css`).
- **Layout:** `AppShell` wraps all `/app/*` routes with consistent navigation and global overlays.

## 4. Component Design and Reusable Patterns

Key components in `Frontend/src/components/`:
- `Landing.jsx` — Public landing page (`/`).
- `Dashboard.jsx` — Main control hub (`/app`).
- `Settings.jsx` — System and wake-word configuration (`/app/settings`).
- `Trainer.jsx` — Custom gesture recording and mapping (`/app/trainer`).
- `VoiceController.jsx` — Voice engine status and command view (`/app/voice`).
- `GesturesPage.jsx` — Built-in and custom gesture library (`/app/gestures`).
- `CommandPalette.jsx` — Global quick-navigation overlay.
- `BackendOfflineModal.jsx` — Error recovery modal when FastAPI (`:8000`) is unreachable.
- `MouseTailHUD.jsx`, `Section3DWelcome.jsx`, `SectionParticles.jsx` — Three.js (`0.185.1`) and Framer Motion (`12.42.2`) visual feedback layers.

## 5. Navigation and Page Layouts

```mermaid
flowchart LR
    classDef ui fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef core fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    Root["/ (Landing)"]:::ui --> App["/app (Dashboard)"]:::core
    App --> Settings["/app/settings"]:::core
    App --> Trainer["/app/trainer"]:::core
    App --> Voice["/app/voice"]:::core
    App --> Gestures["/app/gestures"]:::core
```

## 6. Responsive Design Behaviour

Tailwind utility classes and flexible CSS layouts adapt across desktop viewports. The application is primarily designed for desktop/laptop screens where webcam and microphone hardware are present.

## 7. Interaction Patterns and Animations

- **Framer Motion (`12.42.2`):** Page transitions and interactive UI state animations.
- **Three.js (`0.185.1`):** 3D welcome scene and particle backgrounds.
- **Toast Notifications:** Global `Toast` component in `Frontend/src/App.jsx` with `role="status"` and `aria-live="polite"`.

## 8. Accessibility Considerations

- Semantic `role="status"` and `aria-live="polite"` on toast notifications.
- Keyboard-accessible `CommandPalette` for rapid navigation.

## 9. Existing Screenshots and Design References

- [Social Preview](Deliverables/chirogexv_social_preview.png)
- [LinkedIn Post Graphic](Deliverables/chirogexv_linkedin_post.jpg)
- [Hero Asset](Frontend/src/assets/hero.png)
- [Gesture Target Tracker](Frontend/public/gesture_target_tracker.png)
- Interactive HTML Showcase: `Deliverables/chirogexv_showcase.html`

## 10. Known UI/UX Limitations

- Mobile/touch layouts are secondary since the core product targets desktop webcam/microphone automation.

---

*Related: [PRD.md](PRD.md) · [USER_FLOW.md](USER_FLOW.md) · [ARCHITECTURE.md](ARCHITECTURE.md)*
