# AirScope UX/UI Blueprint

## UX principles
1. Unified OdinScope experience.
2. Fast operational awareness first.
3. Explicit data freshness and update cycle visibility.
4. Minimal hardware implementation leakage in standard workflows.

## Primary views/tabs
- **Air**: Unified airborne picture (ADS-B aircraft + RID drones).
- **Drone**: Remote ID-focused details, identity, and operator context.
- **RF**: RF detections, activity list, and alerting.
- **Status**: Source health, ingest cadence, stale indicators, and scan cycle details.

## Header/status strip
Always show at least:
- Source health summary (OdinScope online/offline/degraded)
- Active counts (Air/Drone/RF)
- Last update age
- Cycle/cadence summary for ADS-B decode and RF scan

## Freshness presentation requirements
For each track/event/source, display:
- `Last update` (relative age)
- `Expected cycle` (e.g., decode/scan cadence)
- `State` (fresh/degraded/stale)

## UX naming policy
- Use **OdinScope** for hardware references in operator views.
- Avoid raw terms like `RTL-SDR`, `Meshtastic`, or board-level internals in standard UI text.
