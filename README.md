# MedPocket

**Clinical medication intelligence that runs in your pocket — and mostly without a network.**

Scan a medicine box or search a drug by name, read a plain-language explanation of what it is and how it's dosed, and check whether two medicines interact — with your cabinet and history staying on your own device.

> ⚠️ **Educational tool, not medical advice.** Nothing here replaces a doctor or pharmacist. Doses, interactions and indications must be confirmed against the official product label before you act on them.

---

## What's inside

| Tab | What it does |
| --- | --- |
| **Search / Lookup** | Search a drug name and open its monograph — class, mechanism in plain English, typical dosing, cautions. |
| **Cabinet** | Your personal medication list: add a drug with dose and directions, tick off doses taken today, remove when done. Stored locally. |
| **Interaction Matrix** | Pairwise interaction checking across everything in your cabinet, graded by severity. |
| **Model Studio** | Pick the inference tier — a bundled offline clinical database by default, with heavier MedGemma tiers selectable. |
| **Privacy Vault** | See and control exactly what is stored locally and what is sent off-device. |

Plus a **camera scanner** (box/label → OCR → drug match), an **offline indicator**, and **PWA install** support so it works from a home-screen icon.

## Privacy model

- Default engine is `offline_db` — no request leaves the device for standard lookups.
- The cabinet, dose log and privacy settings live in `localStorage`, not in an account.
- AI features go through a small Express server that holds the API key **server-side**; the key is never shipped to the browser.
- The app asks for camera access only when you open the scanner.

## Stack

React 19 · TypeScript · Vite · Tailwind CSS v4 · Motion · lucide-react · Express (`tsx`) · `@google/genai` (Gemini) · `tesseract.js` (OCR) · `vite-plugin-pwa`

## Running it

```bash
bun install          # or npm install
cp .env.example .env # then set GEMINI_API_KEY
bun run dev          # http://localhost:3000
```

Other scripts: `bun run build` (Vite production build), `bun run start` (serve built app), `bun run lint` (`tsc --noEmit`).

`server.ts` exposes the API the front end talks to:

```
GET  /api/health
POST /api/medgemma/explain        # plain-language monograph
POST /api/medgemma/analyze-label  # read a label / box photo
POST /api/medgemma/interactions   # pairwise interaction check
```

## Layout

```
src/
  App.tsx                 tab shell and app state
  components/             TopBar, SearchLookup, Cabinet, InteractionMatrix,
                          LocalModelStudio, MedicineDetail, CameraScanner,
                          PrivacyVault, OfflineIndicator, PWAInstallButton
  data/clinicalDatabase.ts   bundled monograph data used by the offline tier
  services/               interaction engine, local model tiers, storage
server.ts                 Express proxy for Gemini + static hosting
public/                   PWA icons and manifest assets
```

## Origin

Built in **Google AI Studio** (the `.aistudio/` artifacts and `metadata.json` are its traces), then extended into a proper Vite + Express app. Source files carry `Apache-2.0` SPDX headers.
