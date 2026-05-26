# cverse-frontend-app — reusability notes

**Type:** `template`

## What the consumer must change to use this elsewhere

The brand string 'CyberVerse' is hardcoded in `frontend/src/components/AppHeader.vue`. The `frontend/public/liukanshan/` directory contains specific character assets. The `frontend/src/pages/KanshanLandingPage.vue` is a specific landing page. `frontend/.env.production` contains hardcoded `VITE_WS_BASE=wss://www.cyberverse.cc`. These values need to be renamed/parameterized for reuse.

## Required environment variables

- `VITE_API_BASE`
- `VITE_WS_BASE`

## Invariants you must not break

- The UI must be responsive and accessible.
- Real-time chat and video must function correctly.
- Character data display must be consistent with backend API.
