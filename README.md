# 🚀 Bhopal.dev Apps Portal

[![Live Portal](https://img.shields.io/badge/Live-apps.bhopal.dev-6366F1?style=flat-square&logo=google-chrome&logoColor=white)](https://apps.bhopal.dev)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite 7](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Capacitor 8](https://img.shields.io/badge/Capacitor-8-119EFF?style=flat-square&logo=capacitor&logoColor=white)](https://capacitorjs.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

> **Central directory & multi-app monorepo for offline-first PWAs and community utilities built by the [Bhopal.dev](https://apps.bhopal.dev) collective.**

---

## Why This Repo Exists

Instead of scattering community-built web utilities across disconnected repositories and subdomains, **Bhopal.dev Apps** provides a unified portal (`index.html` + `apps.json`) and automated GitHub Pages build pipeline that ships multiple standalone React + Capacitor PWAs under a single custom domain: **`apps.bhopal.dev`**.

---

## Applications Catalog

| App | Route | Stack | Key Capabilities |
| --- | --- | --- | --- |
| **🎲 Tambola Master** | [`/tambola/`](https://apps.bhopal.dev/tambola/) | React 19 · Vite 7 · Tailwind 4 · Firebase · Capacitor 8 | Multiplayer Housie number caller, Firestore room sync & chat, QR room sharing, PDF ticket export, and a **20-language neural/Web Speech voice engine**. |
| **🌐 Timezone Master** | [`/timezone-master/`](https://apps.bhopal.dev/timezone-master/) | React 19 · Vite 7 · Tailwind 4 · `date-fns-tz` · Capacitor 8 | Offline-first global meeting planner with pinned Local & UTC tracks, Fast Tracks, Live Sync, Minimal Mode, Zone Swap, and 30-day DST change warnings. |

---

## Architecture & Deployment Flow

```mermaid
flowchart LR
    A["apps.json\n(App Registry)"] --> B["index.html\n(Portal Launcher)"]
    A --> C[".github/workflows/deploy.yml"]
    C --> D["Build /tambola/\n(Vite + React + PWA)"]
    C --> E["Build /timezone-master/\n(Vite + React + PWA)"]
    D --> F["deployment_prep/\n+ CNAME (apps.bhopal.dev)"]
    E --> F
    B --> F
    F --> G["gh-pages Branch\n(GitHub Pages)"]
```

Every push to `main` triggers [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which reads `apps.json` via `jq`, runs `npm ci && npm run build` inside each registered app directory, copies root portal assets (`index.html`, `apps.json`, `CNAME`), and publishes the combined bundle to `gh-pages`.

---

## Repository Structure

```text
apps.bhopal.dev/
├── .github/workflows/
│   ├── ci.yml                 # Build verification for Tambola Master
│   └── deploy.yml             # Multi-app build & GitHub Pages deployment
├── index.html                 # Dark glassmorphism apps portal UI
├── apps.json                  # Dynamic app registry consumed by portal & CI
├── CNAME                      # Custom domain: apps.bhopal.dev
├── ads.txt                    # AdMob / publisher verification
├── tambola/                   # Tambola Master (React + Firebase + Capacitor)
│   ├── src/                   # Board, Multiplayer, Tickets, Wallet, Prizes, Voice
│   ├── android/ & ios/        # Capacitor native shells
│   └── package.json
└── timezone-master/           # Timezone Master (React + date-fns-tz + PWA)
    ├── src/                   # Global Grid, DST alerts, Fast Tracks
    └── package.json
```

---

## Local Development

### 1. Run Tambola Master

```bash
cd tambola
npm ci
npm run dev
```

Optional native bundle build (relative base path for Capacitor):

```bash
npm run build:native
```

### 2. Run Timezone Master

```bash
cd timezone-master
npm ci
npm run dev
```

### 3. Preview Root Portal

Serve the repository root with any static HTTP server so `fetch('apps.json')` resolves cleanly:

```bash
python3 -m http.server 8080
```

---

## Adding a New App to the Portal

1. Create a subdirectory `<app-id>/` containing a Vite/web project with a `build` script outputting to `dist/`.
2. Register the app in `apps.json`:
   ```json
   {
     "id": "my-app",
     "name": "My App",
     "description": "Concise one-line value proposition.",
     "path": "/my-app/",
     "icon": "✨",
     "status": "Live",
     "tags": ["PWA", "Offline-First"]
   }
   ```
3. Push to `main` (or open a PR) — `deploy.yml` automatically discovers and builds every entry in `apps.json`.

---

## License

Released under the [MIT License](LICENSE). Built with ❤️ by the Bhopal.dev community.
