# AirScope Architecture Blueprint

## 1) Source responsibilities
- **OdinScope serial feed**: Remote ID JSON only.
- **RTL-SDR path**: ADS-B + RF scan data.
- **AirScope plugin**: single fusion/display/alerting layer for ATAK operators.

## 2) Source abstraction model
AirScope should treat both ingest paths as product-managed sources and avoid exposing low-level hardware naming in normal UX.

Recommended internal source IDs:
- `source.odinscope.remoteid`
- `source.odinscope.adsb`
- `source.odinscope.rfscan`

## 3) Data flow (logical)
1. Ingest adapters parse source-specific payloads.
2. Normalization layer maps payloads into typed domain reports.
3. Fusion layer updates active state, freshness, and alert candidates.
4. ATAK presentation layer renders markers, lists, and status indicators.

## 4) Freshness and cycle visibility
Each source/report type should publish:
- `last_update_time`
- `expected_cycle_ms`
- `stale_after_ms`
- `ingest_state` (healthy/degraded/stale/offline)

ADS-B and RF scanner processing should expose cycle/cadence status to support operator confidence in live awareness.

## 5) Product UX guardrails
- Operator UX label is **OdinScope** and **AirScope by 3rdEchelon.io**.
- Do not present raw implementation labels (e.g., RTL-SDR/Meshtastic) in normal workflows.
- Keep low-level hardware details limited to diagnostic/developer contexts only.
