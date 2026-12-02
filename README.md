# TerraWaltz — NISAR SAR Change-Detection Explorer

> A full-stack web app for exploring how Earth's surface "dances" under radar — monsoon floods, mangrove loss, coastal erosion and earthquake slip — using the NASA–ISRO **NISAR** mission's 12-day repeat-pass SAR observations.
>
> Built for the **NASA Space Apps Challenge 2026** · *Dancing with the SARs*

---

## ⚠️ Project status: demo / prototype

TerraWaltz is a **simulation-backed prototype**. The UI, REST API and radar-math engine are real and working, but:

- Scan results, time series and granule listings are **generated deterministically from curated hotspot data** (`src/data/hotspots.ts`, `src/services/radarEngine.ts`). No live NISAR data is downloaded or processed.
- There is **no database, no authentication and no live NASA Earthdata / ASF connection**. Scan jobs are held in an in-memory `Map` and are lost on restart.
- The `s3://…` URIs shown in the app and API are illustrative placeholders of where production data would live.

The goal is to demonstrate the product experience and the correctness of the underlying radar mathematics, with a clear path to wiring in real data (see [Roadmap](#roadmap)).

---

## Features

| Tab | What it does |
| :-- | :-- |
| **GIS Workspace** | Leaflet map with curated study areas, before/after split-screen backscatter comparator, layer controls, and a **Run AI Radar Scan** tool |
| **Story Chapters** | Guided narrative walkthroughs of each hotspot (e.g. embankment breaches, mangrove loss, coseismic rupture) |
| **12-Day Cycles** | Time-series view of backscatter and water fraction across NISAR's 12-day orbital repeat, with the mission data gap annotated |
| **Math & Physics Lab** | Interactive radar equations plus an automated **numerical test-vector runner** |
| **Cloud & API Hub** | In-app documentation of the API and the intended cloud architecture |

Cross-cutting features:

- **Audience Lens** — switch between *Scientist · Manager · Educator · Public* to change the language and units used in explanations.
- **Waltz Mode** — time-lapse player across the 12-day cycles with 1×/2×/4× tempo.
- **Quality & Tiers panel** — surfaces quality gates, warnings and product maturity for each scan.

### Study areas

Estuary Islands (Sagar/Ghoramara/Lothian), Matla Belt, Gosaba Belt (Indian Sundarbans) · Venezuela Northern Coast (2026 earthquake) · Brahmaputra Floodplain (Majuli & Kaziranga) · Chilika Coastal Lagoon · Gangotri Glacier Terminus

---

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Leaflet, Motion, Lucide icons
- **Backend:** Node.js + Express (`server.ts`), run with `tsx`; Vite is mounted as middleware in dev
- **Single process, single port** (default `3000`) serving both the API and the UI

---

## Getting started

### Prerequisites
- Node.js 20+
- npm (a `bun.lock` is also included if you prefer Bun)

### Install and run

```bash
npm install
npm run dev
```

Then open <http://localhost:3000>.

### Environment variables

Copy `.env.example` to `.env` if you want to override defaults:

| Variable | Purpose | Required |
| :-- | :-- | :-- |
| `PORT` | Server port (default `3000`) | No |
| `NODE_ENV` | Set to `production` to serve the built `dist/` instead of Vite middleware | No |
| `GEMINI_API_KEY`, `APP_URL` | Present in `.env.example` from the AI Studio template; **not currently used by the code** | No |

### Scripts

| Command | Description |
| :-- | :-- |
| `npm run dev` | Start Express + Vite dev server |
| `npm run build` | Build the frontend into `dist/` |
| `npm run start` | Start the server (use with `NODE_ENV=production` after building) |
| `npm run preview` | Preview the Vite build |
| `npm run lint` | Type-check with `tsc --noEmit` |
| `npm run clean` | Remove `dist/` and `server.js` |

---

## REST API

Base path: `/api/v1`

| Method | Endpoint | Description |
| :-- | :-- | :-- |
| `GET` | `/hotspots` | Curated study areas, bounding boxes and story chapters |
| `POST` | `/search` | List NISAR granules for the curated areas (simulated catalogue) |
| `POST` | `/scans` | Start a multi-temporal scan — requires `start` and `end` in the body; returns **202** with a `scan_id` |
| `GET` | `/scans/:id` | Job status, stage, progress and quality summary |
| `GET` | `/scans/:id/result` | Full result: layers, statistics, quality gates, provenance |
| `GET` | `/scans/:id/export` | Reproducible STAC-style JSON package for a scan |
| `GET` | `/timeseries?hotspot_id=…` | 12-day cycle backscatter and water-fraction series |
| `GET` | `/math/verify` | Runs all numerical test vectors and reports pass/fail |

Example:

```bash
curl -X POST http://localhost:3000/api/v1/scans \
  -H "Content-Type: application/json" \
  -d '{"start":"2026-07-01T00:00:00Z","end":"2026-09-30T00:00:00Z"}'
```

---

## Radar science engine

All physics lives in `src/science/radarMath.ts` and is exercised by `/api/v1/math/verify` and the Math & Physics Lab tab.

**Radiometry**
- β⁰ = |DN|² = I² + Q²; σ⁰ = β⁰ / LUT²; dB = 10·log₁₀(power)

**Linear-power averaging (critical rule)**
Spatial/temporal averaging is done on **linear power**, then converted to dB. Averaging in dB is biased: for powers 1 and 100 the correct mean is 50.5 → **17.03 dB**, while averaging dB values gives 10 dB.

**InSAR phase → line-of-sight displacement**
- d_LOS = s_φ · (λ / 4π) · Δφ_unw
- One 2π cycle = λ/2 of range change (12 cm at L-band, λ = 0.24 m)
- LOS displacement is **not** vertical displacement

**Coherence and precision bound**
- γ = |Σ S₁S₂*| / √(Σ|S₁|² · Σ|S₂|²)
- σ_φ = (1/√(2N)) · √(1−γ²) / γ

**Robust statistics and indices**
- Robust z-score: z_r = 0.6745 · (x − median) / MAD
- Anomaly Index: A = mean of clip(|z_r| / 3.5, 0, 1)
- Surface Change Evidence Index (SCEI): weighted, clipped 0–100 combination of normalised evidence terms

### Test vectors

The built-in runner checks cases such as:

| Check | Input | Expected |
| :-- | :-- | :-- |
| β⁰ from DN | 3 + 4j | 25 (13.98 dB) |
| σ⁰ from β⁰ and LUT | β⁰ = 25, LUT = 0.5 | 100 (20 dB) |
| Linear mean | 1 and 100 | 50.5 (17.03 dB) |
| Phase → LOS | Δφ = 2π, λ = 0.24 m | 0.12 m |
| Robust z-score | baseline (1…5), x = 6 | m = 3, MAD = 1, z = 2.02 |
| Anomaly index | z = (2.02, 7, null) | A = 0.79, K = 2 |
| Speckle (N = 16) | 16 looks | 1.09 dB |

Run them any time: `curl http://localhost:3000/api/v1/math/verify`

---

## Design system

- **Canvas (70%)** — Deep slate `#121418`
- **Surfaces (20%)** — Dark grey `#1E222A` with glassmorphic blur
- **Text** — Sand `#F2EFE9`, muted taupe `#9E9A90`, monospace tabular numerals for data
- **Accent (10%)** — Radar orange `#FF6B00`, reserved for the primary scan CTA, active tabs and risk thresholds

---

## Project structure

```
├── server.ts                  # Express API + Vite middleware
├── src/
│   ├── App.tsx                # Tab shell, audience lens, scan state
│   ├── components/            # GisMapCanvas, StoryMode, TimeSlider, ScanModal,
│   │                          # TimeSeriesCyclesView, MathPhysicsLab, ApiAndCloudDocs, ...
│   ├── science/radarMath.ts   # Radar equations + numerical test vectors
│   ├── services/
│   │   ├── radarEngine.ts     # Simulated scan + time-series generation
│   │   └── apiClient.ts       # Frontend API client
│   └── data/                  # Hotspots, story chapters, GeoJSON features
├── public/assets/aistudio/    # Source specification PDFs
├── .env.example
└── package.json
```

The three PDFs in `public/assets/aistudio/` are the design/architecture/physics specs the app was built from: **DANCE_IN_STYLE** (visual design), **LETS_DANCE_MARK-7** (architecture and study areas), **DANCE_WITH_ME_MARK-4** (radar mathematics).

---

## Roadmap

To move from prototype to a real data pipeline:

1. Authenticate with NASA Earthdata Login and replace the simulated `/search` with real CMR / ASF DAAC queries
2. Read GCOV/GUNW HDF5 subsets from NASA's S3 bucket (`us-west-2`) via byte-range requests
3. Produce Cloud-Optimized GeoTIFFs and serve them to the map with HTTP Range requests
4. Persist scans, AOIs and STAC items in PostgreSQL/PostGIS and move jobs to a real async queue
5. Add automated unit tests for `radarMath.ts` in CI

---

## References

- NASA/JPL — *NISAR Level-2 GCOV Product Specification* (JPL D-102274)
- Alaska Satellite Facility (ASF DAAC) — NISAR Data User Guide
- ISRO/NRSC Bhoonidhi — NISAR S-band data products
- ESA Copernicus GLO-30 DEM
- Global Mangrove Watch v3.0

---
