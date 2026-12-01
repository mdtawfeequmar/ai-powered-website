# ResQ Agents — Agentic Disaster Assessment & Response System

> **Important Notice:** ResQ Agents is a decision-support tool for human responders. It does **not** replace official authorities or your local emergency number. Always contact your local emergency number in life-threatening situations.

**Live Deployment URL:** _[Add your deployed Cloud Run URL here after deployment]_

---

## Problem
During floods, cyclones, landslides, and other disasters, control rooms receive messy, multilingual citizen reports (text, photos, optional GPS). Responders lose critical minutes translating messages, estimating severity, verifying unclear photos, matching local resources, and drafting calm public safety alerts.

## Solution
**ResQ Agents** coordinates five specialized Google Gemini agents in a structured, explainable pipeline with a mandatory **Human-in-the-Loop (HITL)** approval gate before any public alert is generated or marked approved.

---

## Multi-Agent Pipeline

1. **Agent A — Intake Agent ([server/agents/intakeAgent.js](server/agents/intakeAgent.js))**
   - Normalizes messy English, Tamil (`தமிழ்`), and Hindi (`हिन्दी`) reports into structured JSON (`incident_type`, `location_text`, `people_affected_estimate`, `vulnerable_groups`, `needs`, `language_detected`, `english_summary`).
   - Preserves verbatim `original_text` and exact user-supplied GPS coordinates without fabricating missing coordinates.
2. **Agent B — Assessment Agent ([server/agents/assessmentAgent.js](server/agents/assessmentAgent.js))**
   - Evaluates text + optional uploaded photo (`JPEG`/`PNG`/`WebP`) via Gemini Vision (`v1beta` Interactions API).
   - Produces `severity` (1–5), `hazards`, `damage_description`, `access_blocked`, calibrated `confidence` (0–1), `photo_clarity`, and `reasoning`.
   - Deterministically forces `needs_human_review = true` whenever `confidence < 0.6` or `photo_clarity === "unclear"`.
3. **Agent C — Triage Agent ([server/agents/triageAgent.js](server/agents/triageAgent.js))**
   - Ranks all active assessed incidents by severity, vulnerable populations, blocked access, affected count, and elapsed time, returning `priority_rank`, `urgency_score`, and `why_ranked_here`.
   - Server validates 1-to-1 coverage of all active incident IDs and falls back to [triageMath.js](server/utils/triageMath.js) if any ID is omitted or hallucinated.
4. **Agent D — Resource Agent ([server/agents/resourceAgent.js](server/agents/resourceAgent.js))**
   - Matches ranked incidents against **simulated** local shelters, hospitals, rescue boats, and volunteer teams in [data/resources.json](data/resources.json) using server-computed haversine distances.
   - Strips any resource ID not present in `data/resources.json` and labels all recommendations **Simulated data** in the UI.
5. **Human Approval Gate → Agent E — Communication Agent ([server/agents/communicationAgent.js](server/agents/communicationAgent.js))**
   - Runs **only** when a responder clicks **Approve & Generate Alerts** on the Dashboard (`POST /api/incidents/:id/approve`).
   - Produces calm, plain-language alerts in English (`alert_en`), Tamil (`alert_ta`), Hindi (`alert_hi`), and a `<= 160` character `short_sms_version` without inventing real phone numbers or official government orders.

### Architecture Diagram

```mermaid
flowchart TD
    Citizen["Citizen Report UI (EN/TA/HI + Photo + GPS)"] -->|"POST /api/reports"| Coord["Coordinator (coordinator.js)"]
    Coord -->|"Step A"| A["Intake Agent"]
    A -->|"Step B (Vision + Text)"| B["Assessment Agent"]
    B -->|"confidence < 0.6 or unclear"| Flag["needs_human_review = true"]
    B -->|"Step C"| C["Triage Agent (+ Deterministic Fallback)"]
    Flag --> C
    C -->|"Step D + /data/resources.json"| D["Resource Agent (Simulated Data)"]
    D -->|"Status: AWAITING_APPROVAL"| Dash["Responder Dashboard (Leaflet Map, Queue, Audit Trail)"]
    Coord -.->|"Error after retry/fallback"| Manual["Status: NEEDS_MANUAL_HANDLING"]
    Dash -->|"Edit / Reject"| Edit["Responder Override (Logged)"]
    Dash -->|"Approve (HITL Gate)"| E["Communication Agent"]
    E -->|"Status: APPROVED"| Alerts["EN / TA / HI / SMS Alerts + Copy"]
```

---

## Features
- **Citizen Report Page**: Language selector (Auto / English / Tamil / Hindi), privacy notice, GPS capture (`Use my location`), JPEG/PNG/WebP upload (5 MB max, magic-byte verified), and confirmation screen with reference ID and full agent breakdown.
- **Responder Dashboard**: Interactive Leaflet + OpenStreetMap severity map, ranked incident queue with filters, detailed review panel with photo preview and audit trail, **Edit / Approve / Reject** controls, and **Load Demo Data (7 Incidents)** button.
- **Multilingual Alert Panel**: English, Tamil, Hindi, and `<= 160`-char SMS alerts with 1-click Copy buttons.
- **About & Limits Section**: Transparent overview of all 5 agents, Responsible AI safeguards, and honest limitations.

---

## Tech Stack
- **Frontend:** React 18, Vite 6, Leaflet, responsive mobile-first CSS (WCAG AA contrast, icon + label severity badges)
- **Backend:** Node.js, Express 4, Helmet, CORS, Multer, `express-rate-limit`, Zod
- **AI:** Official `@google/genai` SDK (`client.interactions.create` on `v1beta` with `response_format` JSON Schema + Zod validation + fast fallback chain + 1x schema-repair retry)
- **Storage:** In-memory store backed by `data/store.json` + simulated `data/resources.json` and `data/demo-incidents.json`
- **Testing:** Built-in Node test runner (`node --test`)

---

## Running Locally

### Prerequisites
- Node.js 22+
- A Google Gemini API key (`GEMINI_API_KEY`)

### Setup & Start
```powershell
cd C:\Users\mdtaw\.gemini\antigravity\scratch\resq-agents
Copy-Item .env.example .env
# Edit .env and set GEMINI_API_KEY and GEMINI_MODEL (e.g. gemini-3.5-flash-lite or gemini-4-hydrogen)
npm run install:all
npm test
npm run dev
```

- Frontend (Vite dev server): `http://localhost:5173/`
- Backend API (+ built production static bundle): `http://localhost:8080/`

### Environment Variables (`.env`)
| Variable | Description | Example |
|---|---|---|
| `PORT` | Server port (`process.env.PORT` on Cloud Run) | `8080` |
| `NODE_ENV` | Runtime mode | `development` or `production` |
| `CORS_ORIGIN` | Comma-separated allowed cross-origin URLs | `http://localhost:5173` |
| `GEMINI_API_KEY` | Server-side Gemini API key (**never expose to client**) | `AIza...` / `AQ....` |
| `GEMINI_MODEL` | Primary Gemini model ID | `gemini-3.5-flash-lite` |

---

## Deploying to Google Cloud Run

```powershell
gcloud config set project YOUR_GCP_PROJECT_ID
gcloud config set run/region us-central1

gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com

gcloud run deploy resq-agents `
  --source . `
  --allow-unauthenticated `
  --port 8080 `
  --max-instances 1 `
  --set-env-vars "NODE_ENV=production,GEMINI_MODEL=gemini-3.5-flash-lite" `
  --set-secrets "GEMINI_API_KEY=GEMINI_API_KEY:latest"
```

### Final Deployment Checklist
- [ ] `GEMINI_API_KEY` is stored in Cloud Run Secrets / Env Vars and **never** committed or exposed to `client/`.
- [ ] `.env` and `data/store.json` are excluded in `.gitignore` and `.dockerignore`.
- [ ] `npm test` passes completely (`0` failures).
- [ ] `npm run build` succeeds and Express serves `client/dist` on `process.env.PORT`.
- [ ] `--max-instances 1` is set if keeping file-backed `data/store.json` without an external database.
- [ ] Smoke-check `/api/health`, `POST /api/demo/load`, and the full `Report → Approve → Alerts` workflow on the live URL.

---

## Security, Accessibility & Efficiency Highlights (Stage 9 Audit)
- **Strict Type & Bounds Validation:** Rejects out-of-range coordinates (`lat`/`lng`), oversized or spoofed image uploads (MIME + magic bytes), and non-string edit payloads (`400`).
- **Same-Origin Safe CORS & Helmet CSP:** Allows same-origin `module` assets (`localhost:8080` and Cloud Run) while blocking disallowed origins with `403`, and restricts map tiles to OpenStreetMap origins.
- **XSS-Safe Rendering & Leaflet Popups:** Zero `dangerouslySetInnerHTML`; Leaflet markers populate popups strictly via DOM `.textContent`.
- **Prompt-Injection Isolation:** Citizen input is wrapped in `<untrusted_citizen_report>` tags with explicit untrusted-data system instructions in all 5 agents.
- **Low-Bandwidth Photo Serving:** Uploaded photos are served via `GET /api/incidents/:id/photo` (`X-Content-Type-Options: nosniff`) instead of inlining megabytes of base64 into list JSON payloads.
- **Resilient AI Client:** Disables slow default SDK retry loops (`retries: { strategy: 'none' }`), applies a `20s` timeout, and fails fast from `config.geminiModel` to `gemini-3.5-flash-lite` / `gemini-3.1-flash-lite` on `429`/`503`.

## Known Limitations
- State is stored in-memory + local `data/store.json` (single-instance deployment only; resets if container storage is ephemeral).
- Resources (`data/resources.json`) and demo incidents (`data/demo-incidents.json`) are simulated data for demonstration.
- Rate limits on Free Tier Gemini keys may require `gemini-3.5-flash-lite` when high-tier models hit daily request caps.
#   a i - p o w e r e d - w e b s i t e  
 #   a i - p o w e r e d - w e b s i t e  
 #   n e w - a i - p o w e r e d - w e b s i t e  
 