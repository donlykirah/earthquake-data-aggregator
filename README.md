EarthQuake Data Aggregator is a full-stack real-time seismic monitoring platform that fetches live earthquake data from USGS and EMSC geological APIs, normalizes magnitude scales across all seismic measurement types, classifies severity levels, calculates composite risk scores, and detects historical seismic patterns. The frontend is a Next.js dashboard with a Leaflet map, live event feed, and analysis panel; the backend is a Node.js/Express API with Socket.io real-time broadcasting, MongoDB storage, and a 4-job cron pipeline.

The product is the intelligence, not the catalog. EarthQuake Data Aggregator does not collect or store personal data. It demonstrates end-to-end multi-source seismic data aggregation with magnitude normalization, risk scoring, pattern detection, and real-time WebSocket delivery.

## Live Architecture

| Artifact | Value |
|---|---|
| Frontend | Next.js 14 + React 18 (localhost:3000 / Vercel) |
| Backend | Node.js + Express + Socket.io (localhost:3001 / Render) |
| Database | MongoDB via Mongoose |
| Cache | Redis (optional — runs without it) |
| Sources | USGS FDSN API, EMSC SeismicPortal API |
| Data | Live global seismic events — no API key required |

Every event flows through the same pipeline: multi-source fetch → magnitude normalization → severity classification → risk scoring → MongoDB upsert → Socket.io broadcast.

## Architecture

EarthQuake Data Aggregator runs as two services. The backend (Node.js/Express) hosts the API layer, data processing engine, multi-source ingestion pipeline, cron job scheduler, and Socket.io real-time layer. The frontend (Next.js) serves the dashboard — live event feed, interactive map, and analysis panel.

```
┌──────────────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 14)                          │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │  Events Tab  │  │   Map Tab    │  │   Analysis Tab        │  │
│  │  Live feed   │  │  Leaflet map │  │  Severity chart       │  │
│  │  Detail panel│  │  Mag circles │  │  Hourly distribution  │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬────────────┘  │
│         └─────────────────┴──────────────────────┘               │
│                            │ fetch() + Socket.io                  │
└────────────────────────────┼─────────────────────────────────────┘
                             │
                   ┌─────────▼──────────┐
                   │    Express API      │
                   │    :3001            │
                   └─────────┬───────────┘
                             │
          ┌──────────────────┼──────────────────────┐
          │                  │                       │
   ┌──────▼──────┐   ┌───────▼────────┐   ┌────────▼────────┐
   │   Fetch     │   │   Processing   │   │   Cron Jobs     │
   │   Layer     │   │   Engine       │   │   Scheduler     │
   └──────┬──────┘   └───────┬────────┘   └────────┬────────┘
          │                  │                       │
   ┌──────▼──────┐   ┌───────▼────────┐   ┌────────▼────────┐
   │ USGS FDSN   │   │ Mag Normalizer │   │ JOB-1: 5min poll│
   │ EMSC Portal │   │ Severity Class │   │ JOB-2: 1h analy │
   │ Promise.all │   │ Risk Scoring   │   │ JOB-3: Daily dig│
   │ Settled     │   │ Pattern Detect │   │ JOB-4: 15m alert│
   └─────────────┘   └────────────────┘   └─────────────────┘
                             │
                   ┌─────────▼──────────────────────┐
                   │           Data Layer             │
                   │                                  │
                   │  MongoDB (Mongoose)               │
                   │  earthquake_db                    │
                   │  Collection: earthquakes          │
                   │  2dsphere geospatial index        │
                   │  ── + ──                          │
                   │  Redis (optional)                 │
                   │  API response caching (60–600s)   │
                   └──────────────────────────────────┘
```

### Layer Responsibilities

**Fetch Layer** — Hits USGS FDSN and EMSC SeismicPortal APIs concurrently via `Promise.allSettled()`. Both return standard GeoJSON FeatureCollections. Each source has its own normalizer that maps the raw feature properties to a unified internal schema. Upserts to MongoDB by `eventId` — existing records only update if the source reports a newer timestamp.

**Processing Engine** — A custom zero-dependency seismic processing library (`process.js`). Implements magnitude scale conversion across 12+ seismic scales (ML, mb, Ms, Mw, mww, md, mwp, etc.) to a normalized Mw equivalent using empirical seismological formulas. Classifies severity across 7 tiers (micro → great). Computes composite risk scores (0–100) from magnitude, depth, tsunami flag, PAGER alert level, felt reports, and USGS significance score.

**Pattern Detection** — Analyzes rolling time windows (1h, 24h, 7d) to identify seismic patterns: frequency surges (daily rate vs 7-day average), magnitude escalation (recent vs earlier average), earthquake swarms (10+ events in 1h), and unusual quiet periods. Emits pattern alerts to connected Socket.io clients and sends email notifications for high-severity findings.

**Cron Scheduler** — Four background jobs running on independent schedules. JOB-1 runs every 5 minutes to keep the database current. JOB-2 runs hourly for a wider 6h window fetch plus pattern analysis. JOB-3 runs at 00:05 UTC daily to send digest emails and log Redis key counts. JOB-4 runs every 15 minutes to check M6+ or high-risk events and send per-event email alerts.

**Socket.io Layer** — Broadcasts `new_earthquakes` events when M4+ events are inserted, `major_alert` events for M6+, `pattern_analysis` results after each hourly job, and `fetch_complete` stats after each rapid poll. Clients can subscribe with a minimum magnitude preference.

**Frontend Dashboard** — A Next.js App Router SPA with three tabs. Events tab: filterable live feed with severity badges, magnitude circles, and a detail panel. Map tab: Leaflet dark map (CartoDB) with magnitude-scaled colored circle markers and popup cards. Analysis tab: severity distribution bar chart, 24-hour activity histogram, and a significant events list.

## Data Models

### earthquakes (MongoDB)

```
{
  eventId,                          // USGS event ID or emsc-{unid}
  source: enum(USGS | EMSC),
  time, updatedAt,
  place,                            // Human-readable location string
  location: {                       // GeoJSON Point — 2dsphere indexed
    type: 'Point',
    coordinates: [lng, lat]
  },
  depth,                            // km below surface
  magnitude,                        // Normalized Mw equivalent
  magnitudeRaw,                     // Original reported value
  magnitudeType,                    // ML | mb | Ms | Mw | mww | md | mwp | ...
  severity: enum(micro | minor | light | moderate | strong | major | great),
  riskScore,                        // Composite 0–100
  felt,                             // Community felt reports
  cdi,                              // Community Decimal Intensity (1–12)
  mmi,                              // Max Instrumental Intensity
  alert: enum(green | yellow | orange | red),  // PAGER alert
  tsunami,                          // 0 | 1
  sig,                              // USGS significance score (0–1000+)
  url,                              // USGS event page
  rawData                           // Original API properties
}
```

### Indexes

```
eventId         — unique
time            — descending
{ time, magnitude } — compound
{ time, severity }  — compound
{ riskScore, time } — compound
location        — 2dsphere (geospatial)
```

## API Surface

| Route | Method | Purpose |
|---|---|---|
| `/api/health` | GET | Server status, MongoDB state, Redis state, uptime |
| `/api/earthquakes` | GET | Paginated earthquake records with full filter support |
| `/api/earthquakes/:eventId` | GET | Single earthquake by event ID |
| `/api/stats` | GET | Aggregated statistics for a time window |
| `/api/heatmap` | GET | Lightweight coordinate list for map visualization |
| `/api/magnitude-distribution` | GET | Histogram buckets for distribution charts |
| `/api/recent` | GET | Most recent N earthquakes (bypasses cache) |
| `/api/significant` | GET | Historical M6+ events for a given period |

### Filter Parameters (`/api/earthquakes`)

| Param | Type | Example |
|---|---|---|
| `minMag` | number | `4.0` |
| `maxMag` | number | `9.0` |
| `severity` | string | `strong,major,great` |
| `hours` | number | `24` (max 720) |
| `limit` | number | `50` (max 500) |
| `page` | number | `2` |
| `lat, lng, radius` | numbers | `37.7,-122.4,500` (km) |
| `sortBy` | string | `magnitude` |
| `order` | string | `desc` |
| `source` | string | `USGS` |
| `tsunami` | number | `1` |

## Processing Engine

The core of EarthQuake Data Aggregator is a custom seismic processing library with no external dependencies:

| Function | Description |
|---|---|
| `normalizeMagnitude(mag, type)` | Converts ML, mb, Ms, md, mwp, mww → Mw equivalent via empirical formulas |
| `classifySeverity(magnitude)` | Returns severity label, color, and description from USGS/Richter thresholds |
| `calculateRiskScore(params)` | Composite 0–100 score from magnitude, depth, tsunami, PAGER alert, CDI, significance |
| `analyzePatterns(earthquakes)` | Detects surges, swarms, escalation, and lull patterns across time windows |
| `depthMod(depthKm)` | Depth modifier — shallow (<10km) = 1.0×, deep (>300km) = 0.25× surface impact |

### Magnitude Normalization

12+ seismic scale conversions to approximate Mw equivalent:

| Scale | Formula | Source |
|---|---|---|
| ML (Local/Richter) | `m ≤ 3: m, else 0.835m + 0.5` | Hutton & Boore, 1987 |
| mb (Body wave) | `1.084m − 0.142` | Nuttli, 1973 / ISC |
| Ms (Surface wave) | `m ≤ 6: 0.65m + 2.45, else 0.5m + 3.3` | Kanamori, 1977 |
| md (Duration) | `0.87m + 0.37` | Coda length empirical |
| Mw / mww / mwb | `m` (already moment magnitude) | — |

### Severity Classification (USGS Standard)

| Magnitude | Label | Description |
|---|---|---|
| ≥ 8.0 | Great | Devastating — affects large regions |
| ≥ 7.0 | Major | Serious damage over large areas |
| ≥ 6.0 | Strong | Damaging in populated areas |
| ≥ 5.0 | Moderate | Widely felt, slight to moderate damage |
| ≥ 4.0 | Light | Often felt, rarely damages |
| ≥ 2.5 | Minor | Usually felt but no damage |
| < 2.5 | Micro | Not felt except by seismographs |

### Risk Score Breakdown (0–100)

| Component | Max Points | Logic |
|---|---|---|
| Magnitude × Depth modifier | 50 | Exponential magnitude curve × depth factor |
| Tsunami flag | 20 | +20 if tsunami warning issued |
| PAGER alert | 30 | Red=30, Orange=20, Yellow=10, Green=0 |
| Community intensity (CDI) | 10 | Proportional to CDI/12 |
| USGS significance | 10 | Capped at sig/100 |

## Frontend Pages

**Events Tab** — Filterable live event feed with severity filter buttons, time window selector (1h–168h), and minimum magnitude dropdown. Each row shows a magnitude circle (color-coded, size-scaled), severity badge, depth, source, and time-ago. Clicking a row opens a detail panel with full stats, risk score bar, Google Maps link, and USGS link. New events inject at the top via Socket.io without a page refresh.

**Map Tab** — Leaflet map with dark CartoDB tile layer. Each earthquake renders as a `circleMarker` scaled exponentially by magnitude and colored by severity. Selected events highlight with a white border and enlarged radius. Popup cards show magnitude, location, time, depth, risk score, and tsunami warning if applicable.

**Analysis Tab** — Severity distribution chart with colored bars per tier. 24-hour activity histogram showing event count per UTC hour (color shifts red for high-activity hours). Significant events list (M5+) with magnitude circles, place names, and timestamps.

## Project Structure

```
EarthQuake Data Aggregator/
│
├── backend/
│   └── scr/
│       ├── .env                    # PORT, MONGODB_URI, REDIS_URL, SMTP, alert thresholds
│       ├── package.json            # express, mongoose, ioredis, socket.io, node-cron, nodemailer, winston
│       ├── server.js               # Express entry, Socket.io, Mongoose schema, REST routes, rate limiting
│       ├── process.js              # Magnitude normalization, severity classification, risk scoring, pattern detection
│       ├── fetch.js                # USGS + EMSC fetchers, normalizers, fetchAndStore(), backfill()
│       ├── job.js                  # 4 cron jobs — rapid poll, hourly analysis, daily digest, alert checker
│       └── email.js                # Nodemailer — per-event alerts, daily digest, pattern alerts, HTML templates
│
└── frontend/
    ├── package.json                # next, react, socket.io-client, leaflet, react-leaflet
    ├── next.config.js              # NEXT_PUBLIC_API_URL env, security headers
    └── app/
        ├── layout.js               # Root layout — Google Fonts (Syne + Space Mono), Leaflet CSS
        ├── globals.css             # Design system — CSS variables, severity classes, animations
        ├── page.js                 # Main dashboard — stats cards, tabs, filter bar, Socket.io client
        └── EarthquakeMap.js        # Leaflet map component (dynamic, no SSR)
```

## Quick Start

### Prerequisites

- Node.js 18+
- npm 9+
- MongoDB (required)
- Redis (optional — app runs without it)

### Setup

```bash
git clone https://github.com/donlykirah/Earthquake-Data-Aggregator.git
cd Earthquake-Data-Aggregator
```

**Start MongoDB:**
```bash
# Windows
net start MongoDB

# Mac
brew services start mongodb-community

# Ubuntu
sudo systemctl start mongod
```

**Backend:**
```bash
cd backend/scr
npm install
npm run dev
```

You should see:
```
✅ MongoDB connected
⚠️  Redis unavailable — running without cache
⏱  Starting background jobs...
✅ 4 jobs scheduled
🌍 Server ready → http://localhost:3001
📡 Socket.io  → ws://localhost:3001
[STARTUP] Running initial data fetch...
[STARTUP] Seeded DB — inserted:487 updated:0
```

**Frontend (separate terminal):**
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000`. The dashboard connects to the backend automatically, fetches live USGS and EMSC data, and begins streaming real-time earthquake events with no configuration required.

### Two Terminals Required

| Terminal | Command | Keep Open |
|---|---|---|
| 1 | `cd backend/scr && npm run dev` | Always |
| 2 | `cd frontend && npm run dev` | Always |

No API keys needed. USGS and EMSC are free public APIs with no authentication.

## Configuration

All configuration via environment variables in `backend/scr/.env`:

| Variable | Default | Effect |
|---|---|---|
| `PORT` | `3001` | Express server port |
| `MONGODB_URI` | `mongodb://localhost:27017/earthquake_db` | MongoDB connection string |
| `REDIS_URL` | `redis://localhost:6379` | Redis connection (optional) |
| `FRONTEND_URL` | `http://localhost:3000` | CORS allowed origin |
| `MIN_MAGNITUDE` | `1.0` | Minimum magnitude stored in DB |
| `FETCH_WINDOW_HOURS` | `2` | Hours back per periodic fetch |
| `ALERT_MAGNITUDE_THRESHOLD` | `6.0` | Minimum magnitude for email alert |
| `ALERT_RISK_THRESHOLD` | `70` | Minimum risk score for email alert |
| `SMTP_HOST` | — | Email server (optional) |
| `SMTP_USER` | — | Email credentials (optional) |
| `ALERT_RECIPIENTS` | — | Comma-separated alert emails (optional) |

Frontend configuration via `frontend/.env`:

| Variable | Default | Effect |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `http://localhost:3001` | Backend API base URL |

## Data Sources

| Source | API | Auth | Coverage |
|---|---|---|---|
| USGS FDSN | `earthquake.usgs.gov/fdsnws/event/1/query` | None — free public API | Global |
| EMSC SeismicPortal | `seismicportal.eu/fdsnws/event/1/query` | None — free public API | Europe / Mediterranean focus |

Both APIs return standard FDSN GeoJSON FeatureCollections. USGS updates within minutes of event detection. EMSC provides supplementary coverage especially for European seismic zones.

## Background Jobs

| Job | Schedule | Purpose |
|---|---|---|
| JOB-1 Rapid Poll | Every 5 min | Fetch last 2h from USGS + EMSC, upsert, broadcast new events |
| JOB-2 Hourly Analysis | :02 past every hour | Fetch last 6h window, run pattern detection, emit analysis |
| JOB-3 Daily Digest | 00:05 UTC | Aggregate 24h stats, send digest email, log Redis key count |
| JOB-4 Alert Checker | Every 15 min | Scan M6+ / high-risk events, send per-event email alerts |

JOB-1 also runs immediately on server startup to seed the database with the last 24 hours of global seismic data.

## Real-Time Events (Socket.io)

| Event | Direction | Payload |
|---|---|---|
| `welcome` | Server → Client | Connection confirmation and timestamp |
| `subscribe` | Client → Server | `{ minMagnitude }` — filter preference |
| `new_earthquakes` | Server → Client | `{ count, events }` — M4+ new insertions |
| `major_alert` | Server → Client | Single earthquake object — M6+ events |
| `pattern_analysis` | Server → Client | Pattern analysis result from JOB-2 |
| `fetch_complete` | Server → Client | `{ job, elapsed, result }` — after each JOB-1 |

## Email Alerts

Three alert types sent via Nodemailer with dark-themed HTML templates:

**Per-Event Alert** — Triggered for any earthquake meeting `ALERT_MAGNITUDE_THRESHOLD` (default M6.0) or `ALERT_RISK_THRESHOLD` (default 70/100). Includes magnitude badge, severity, coordinates, depth, tsunami warning, PAGER level, risk score bar, Google Maps link, and USGS event link.

**Daily Digest** — Sent at 00:05 UTC with 24h totals, average magnitude, max event, and severity breakdown table.

**Pattern Alert** — Sent when JOB-2 detects a high-severity pattern (swarm, surge, or magnitude escalation). Includes pattern type, description, and severity.

Email alerts are fully optional. The application runs without SMTP configuration — alerts are skipped with a logged warning.

## Production Deployment

### Backend → Render

1. Push to GitHub
2. Create a new Web Service on [Render](https://render.com)
3. Connect the repo, set root directory to `backend/scr`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add environment variables:
   - `NODE_ENV=production`
   - `MONGODB_URI=<your Atlas connection string>`
   - `FRONTEND_URL=https://your-vercel-url.vercel.app`

### Frontend → Vercel

1. Create a new project on [Vercel](https://vercel.com)
2. Connect the repo, set root directory to `frontend`
3. Framework preset: Next.js
4. Add environment variable:
   - `NEXT_PUBLIC_API_URL=https://your-render-url.onrender.com`

### MongoDB → Atlas (Production)

1. Create a free cluster at [mongodb.com/atlas](https://mongodb.com/atlas)
2. Create a database user and whitelist Render's IP range (or allow all: `0.0.0.0/0`)
3. Copy the connection string into `MONGODB_URI` on Render
4. The application creates indexes automatically on first boot

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, React 18, App Router |
| Map | Leaflet 1.9, react-leaflet |
| Real-time | Socket.io client 4.7 |
| Backend | Node.js, Express 4.18, ES Modules |
| Real-time | Socket.io 4.7 |
| Database | MongoDB via Mongoose 8 |
| Cache | Redis via ioredis 5 (optional) |
| Jobs | node-cron 3 |
| Email | Nodemailer 6 |
| Logging | Winston 3 |
| Typography | Syne (UI), Space Mono (data) |

## Key Engineering Decisions

**Promise.allSettled for dual-source fetching** — USGS and EMSC are fetched concurrently. `allSettled` ensures one API failure never blocks the other — partial data is always better than no data. Each source failure is logged and reported in the fetch summary without crashing the job.

**Upsert by eventId, update by timestamp** — Every event has a stable `eventId` (USGS event ID or `emsc-{unid}`). MongoDB upserts deduplicate across sources and fetch windows. Existing records only update when the source reports a newer `updatedAt` timestamp, preventing stale data from overwriting correct records.

**Empirical magnitude normalization** — Raw magnitude values from different networks use different scales (ML, mb, Ms). Comparing them directly produces misleading statistics. Conversion to Mw equivalent using published seismological formulas (Hutton & Boore 1987, Kanamori 1977, Nuttli 1973) makes all magnitude comparisons meaningful.

**Composite risk score over magnitude alone** — Magnitude alone is insufficient for hazard communication. A shallow M5.5 near a city is more dangerous than a deep M6.5 under the ocean. The risk score combines magnitude, depth modifier (exponential surface-impact decay), tsunami flag, PAGER alert level, and community intensity to produce a single actionable 0–100 score.

**Redis as optional cache layer** — All API responses are cached in Redis with TTLs matched to data freshness requirements (60s for live queries, 600s for historical stats). The application detects Redis unavailability at boot and falls back to direct MongoDB queries with a logged warning — no configuration required, no crashes.

**Dynamic Leaflet import** — Leaflet requires `window` and `document` at import time, which crash Next.js SSR. The map component is loaded via `next/dynamic` with `ssr: false`, preventing the SSR error entirely without any custom webpack configuration.

## Author

([@donlykirah](https://github.com/donlykirah)) — architecture, seismic processing engine, backend API, real-time pipeline, frontend dashboard, deployment

## License

MIT
