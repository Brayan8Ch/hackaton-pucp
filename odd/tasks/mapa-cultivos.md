Objective: responsive web app with an interactive map of the model's climate forecast (Cordillera Blanca, Áncash), crop suitability, and urgent alerts for the local community.
Branch: feat/mapa-cultivos · Delivery: single-pr · Test runner: `bun test` (lib/), script self-check asserts.

## Specs

- S1 (user, verbatim): "quiero armar una página web responsive (mobile + desktop) que muestre un mapa interactivo con las predicciones del clima de la zona"
  - Data: `public/promedio4_v3_8semillas.zip` → CSV `id,RH,T,U,V`, `id = YYYYMMDDHH_row_col`, 264 slots every 3 h (2024-07-02 00Z → 2024-08-04 21Z), grid 70×35.
  - Assumption (from docs/superpowers/specs/2026-12-07-montana-segura-design.md): row 0 = south, col 0 = west; lats -10.264 → -8.403, lons -78.033 → -77.104, evenly spaced.
  - Acceptance: map with the grid coloured by a selectable variable (min temp, max temp, humidity, wind), day selector, cell click shows the cell's forecast; usable on phone and desktop.
- S2 (user, verbatim): "validar si es que se puede cultivar o no con esas condiciones climatológicas"
  - Assumption (my call): 6 Andean crops (papa, maíz, quinua, haba, cebada, kiwicha) with reference thresholds (frost damage, heat damage, optimal mean range); verde/ámbar/rojo per day, worst day of a 7-day window on the map; reasons shown. Only T, RH and wind exist in the data (no rain/soil).
- S3 (user, verbatim): "Además, envíe notificaciones en caso sea de suma urgencia."
  - Assumption (my call): urgent = helada (daily min ≤ -1 °C) in inhabited/agricultural cells (period mean T ≥ 4 °C, proxy without DEM) or wind ≥ 60 km/h, for the selected day and the next; plus the user's saved parcel. Browser notifications via service worker (works on Android; iOS only as installed web app) + in-page banner; one notification per alert.
- S4 (user, verbatim): "El objetivo es crear una herramienta/app que sirva a la comunidad de esa zona."
  - UI copy in Spanish; visible demo-data notice (2024 data) and disclaimer (check SENAMHI / Agencia Agraria).

## Tasks

- T1 · S1 · inline · data build script `scripts/build-forecast.ts` → `public/data/forecast.json` (daily per cell) with self-check · done
- T2 · S2,S3 · inline · pure logic `lib/` (grid, crops, alerts, colors) + `bun test` · done (RED: missing modules → GREEN 14/14)
- T3 · S1–S4 · inline · UI: Leaflet map, controls, detail panel, alerts, notifications · done (tsc, lint, build, browser drive: alert + SW notification + parcel, desktop + mobile screenshots)

## Log

- L1 (2026-12-08, user): "Quiero que revises el archivo @public/promedio4_v3_8semillas.zip con ese quiero armar una página web responsive (mobile + desktop) que muestre un mapa interactivo con las predicciones del clima de la zona y validar si es que se puede cultivar o no con esas condiciones climatológicas. Además, envíe notificaciones en caso sea de suma urgencia."
- L2 (2026-12-08, user): "Arranca directo con tu criterio. El  objetivo es crear una herramienta/app que sirva a la comunidad de esa zona."
- L3: data profile — town cells (Huaraz, Carhuaz, Yungay, Caraz, Recuay) never ≤ 0 °C; frost appears in cells with period mean 4–8 °C (high puna) and colder; wind ≥ 50 km/h is rare. Alert thresholds chosen from this.
- L4: route — all tasks inline (no writer trigger: single sequential feature, no parallel units).
- L5: T1 — source CSV has no 2024-07-31 UTC slots → 31 complete local days (07-02..07-29, 08-01..08-03). `forecast.json` 1.4 MB (375 KB gzip). Self-check asserts pass.
- L6: T2 — first thresholds (≤ 0 °C, ≥ 50 km/h) fired on 29 of 31 days → raised to ≤ -1 °C and ≥ 60 km/h: alerts only on the 18–22 Jul cold spell; no wind case in the data. Assessed T1: medium, under_budget.
- L7: T2 assessed medium, under_budget. T3 verified in headless Edge against `next start`: 18 Jul shows frost alert and a real SW notification; parcel saved to localStorage; no console errors; mobile 390px layout OK. Added @types/bun (next build type-checks tests/scripts).
