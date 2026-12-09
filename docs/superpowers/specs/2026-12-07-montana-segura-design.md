# Montaña Segura + Helada Alerta Áncash — Design

Date: 2026-12-07 · Status: draft, pending approval

## Intent

Hackathon product built on our climate downscaling model (GFS ~27 km → WRF 3 km, Cordillera Blanca).
The pitch: *"El GFS ve la montaña entera como un solo número; nosotros vemos tu ruta."*

- **Montaña Segura** (main tab): a climber, guide or porter picks a route and the app tells them
  which time of day is best to climb and which days to avoid, using wind chill / hypothermia risk
  (wind U,V + temperature) and fog / snowfall risk (humidity).
- **Helada Alerta Áncash** (second tab): frost alerts for farmers in Huaraz, Carhuaz, Yungay and
  Recuay, telling white frost (helada blanca) from black frost (helada negra) via the dew point.

Target users named by the team: Casa de Guías de Huaraz, Parque Nacional Huascarán (SERNANP), tourists.

## Goals

1. Route picker: Huascarán, Laguna 69, Santa Cruz, Pastoruri.
2. Per route and per day: risk per 3-hour slot, best slot to climb, and "days to avoid".
3. Frost tab: per town and per night: frost yes/no, white vs black, minimum temperature.
4. Data comes from the model's existing predictions (`submission.csv`), behind a data-provider
   seam so a later live pipeline (GFS API + model inference) replaces **one module only**.

## Non-goals (for now)

- Live forecasts, GFS download, running the model (PyTorch/ONNX) — later phase.
- Full-grid map / heatmap (approach B) — possible second stage if time allows.
- Accounts, push notifications, mobile app, i18n.

## Anti-goals

- Presenting 2024 data as today's real forecast without saying so. The UI always shows a visible
  "Datos de demostración: predicciones del modelo para jul–ago 2024" notice.
- Sounding like an official safety authority. Show a short disclaimer: guidance only, check
  SENAMHI / Casa de Guías before going out.

## Constraints and facts about the data

- Source: `submission.csv` (outside the repo, user's Downloads; 646,800 rows, ~30 MB).
  Columns `id,RH,T,U,V`; `id = YYYYMMDDHH_row_col`.
  - Period: 2024-07-02 00 UTC → 2024-08-04 21 UTC, **every 3 hours** (00,03,…,21 UTC) = 264 slots, 33 days.
  - Grid 70 × 35; **row 0 = south, col 0 = west**.
  - Units: RH %, T K, U/V m/s (U = east-west, V = north-south).
- Grid coordinates and elevation come from `static_bundle.npz` inside `bundle (1).zip`:
  `wrf_lats (70,)` -10.264 → -8.403, `wrf_lons (35,)` -78.033 → -77.104, `dem (70,35)` metres.
  All 4 routes and 4 towns fall inside the grid.
- Peru is UTC-5, no DST. Slots in local time: 19, 22, 01, 04, 07, 10, 13, 16 h.
- Stack already in repo: Next.js **16.5.1** (App Router, `app/`), React 19.3, Tailwind 4, TypeScript, bun.
  This Next.js has breaking changes vs. older versions: read `node_modules/next/dist/docs/` before
  writing Next-specific code (per `AGENTS.md`).
- Must deploy as a static/serverless Next app (e.g. Vercel) with no Python at runtime.
- Language: UI copy in Spanish (Peruvian users); code, identifiers and comments in English.

## Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (picked)** | Python script preprocesses the CSV into a small JSON with only the points of interest; Next.js reads it through `getForecast(pointId)`; indices computed in TypeScript. | Fast, no backend, robust for the pitch. No full-grid map. |
| B | A + export the full grid for a heatmap. | Best pitch visual; MBs of data and map library work. Kept as a later stage. |
| C | FastAPI backend serving the CSV now. | Matches final architecture; two services to deploy and no demo benefit today. |

Picked A because the value is in the per-route recommendation, and A leaves B open.

## Design

### 1. Data build step (offline, Python)

`scripts/build_forecast_data.py` — run manually, output committed.

- Input: path to `submission.csv` and `static_bundle.npz` (CLI args; files stay out of git).
- Points of interest defined in the script (or a small `scripts/points.json`), each with
  `id, name, kind (route|town), lat, lon, altitude_m`, plus route waypoints (see §4).
- For each point: nearest grid cell (argmin over `wrf_lats` / `wrf_lons`), its `dem` elevation,
  and the full 264-slot series of RH, T, U, V.
- Output: `data/forecast.json` (target < 1 MB):
  ```json
  {
    "source": "model-ensemble-v1 (submission.csv)",
    "period": {"start": "2024-07-02T00:00Z", "end": "2024-08-04T21:00Z", "step_hours": 3},
    "times": ["2024-07-02T00:00Z", "..."],
    "points": {
      "huascaran-summit": {"cell": [42, 16], "cell_elevation_m": 5649,
                           "rh": [...], "t_k": [...], "u": [...], "v": [...]}
    }
  }
  ```
- Self-check (asserts in the script): 264 times; each point's cell row/col matches the id parsing
  (row 0 = south); a cell's values equal the raw CSV row for one sampled id.

### 2. Data-provider seam (TypeScript)

`lib/forecast/provider.ts`

```ts
type Slot = { time: string /* ISO UTC */; tC: number; rh: number; u: number; v: number };
getForecast(pointId: string): Promise<Slot[]>   // cell-level values, T already in °C
listPoints(): PointMeta[]
```

Today it reads `data/forecast.json`. Later the live pipeline implements the same functions;
nothing in the UI or index logic changes.

### 3. Index logic (pure TypeScript, unit-tested)

`lib/indices/*` — pure functions, no I/O.

- Temperature °C = K − 273.15.
- Altitude correction (my call): `T_point = T_cell − 6.5 °C/km × (altitude_point − cell_elevation)/1000`.
  Matters: Huascarán summit 6768 m vs its cell's 5649 m ≈ −7 °C. RH and wind used as-is (shortcut,
  noted in the UI "about this data" text).
- Wind speed km/h = √(U² + V²) × 3.6.
- Wind chill (Environment Canada / NWS formula), applied when T ≤ 10 °C and wind ≥ 4.8 km/h,
  otherwise wind chill = T.
- Dew point: Magnus formula (a = 17.62, b = 243.12 °C).
- **Hike risk per slot** (my call, thresholds to validate with Casa de Guías):

  | Factor | Verde | Ámbar | Rojo |
  |---|---|---|---|
  | Wind chill | > −10 °C | −10 to −27 °C | ≤ −28 °C (frostbite risk in < 30 min) |
  | Wind speed | < 40 km/h | 40–60 km/h | > 60 km/h |
  | RH | < 85 % | ≥ 85 % → "neblina" if T > 1 °C, "posible nevada" if T ≤ 1 °C | — |

  Slot level = worst factor. Each slot carries the list of reasons for display.
- **Best time to climb**: among daylight slots (local 07, 10, 13, 16 h), the lowest risk level,
  tie → coldest-safe earliest (climbers start early). Show it per day.
- **Days to avoid**: any daylight slot Rojo, or all daylight slots Ámbar.
- **Frost** (per town, per night = local 19 h of day D → 07 h of D+1):
  - Helada if min T ≤ 0 °C.
  - Blanca if, at the coldest slot, T − Td ≤ 2 °C (air near saturation → frost deposits);
    otherwise Negra (dry air: no visible frost, more damage to crops). (My call; validate with
    SENAMHI's definition.)
  - Intensity by min T: leve 0 to −3, moderada −3 to −6, fuerte < −6 °C (my call).

### 4. Points (my call; builder must verify coordinates and altitudes)

| id | Route / town | Waypoints (lat, lon, alt m) |
|---|---|---|
| huascaran | Huascarán | Musho base camp (~4200), Campo 1 (~5300), summit (-9.1219, -77.6044, 6768) |
| laguna-69 | Laguna 69 | Cebollapampa (-9.0453, -77.6047, 3900), laguna (-9.0117, -77.6111, 4600) |
| santa-cruz | Santa Cruz trek | Cashapampa (-8.5600, -77.6500, 2900), Punta Unión (-8.9006, -77.6106, 4750), Vaquería (~3700) |
| pastoruri | Pastoruri | parking/base (~4800), glacier front (-9.9136, -77.1878, 5000) |
| huaraz / carhuaz / yungay / recuay | towns | town centre, real altitude |

Route risk for a slot = worst waypoint. The UI can show per-waypoint detail.

### 5. UI (Next.js App Router)

- `/` → **Montaña Segura**: route selector, day selector over the 33 demo days (default
  2024-07-02), per-day card with the recommended slot and an 8-slot strip (colour + reason),
  a "días a evitar" list for the next 7 days from the selected day.
- `/heladas` → **Helada Alerta Áncash**: town selector, 7-night outlook from the selected day with
  helada sí/no, blanca/negra, intensity, min T.
- Shared header with the two tabs, demo-data notice and disclaimer.
- Server Components read the provider; no client fetches needed. No chart library unless the
  builder finds it necessary — a coloured slot strip is enough.

### 6. Tests

- `bun test` for `lib/indices` (wind chill known values, dew point known values, risk thresholds,
  best-slot and days-to-avoid rules, frost blanca/negra) and the provider against a small fixture.
- Python script self-check via asserts (above).

## Left to the builder

- Exact visual design, components, Tailwind styling (mobile-first: guides use phones).
- Verifying waypoint coordinates and altitudes against a reliable source.
- Whether points live in the Python script or a shared JSON both sides read.
