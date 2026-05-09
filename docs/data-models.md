# AirScope Data Model Blueprint

## Normalized domain report types

### 1) ADS-B aircraft report
Represents aircraft tracks from the RTL-SDR ADS-B pipeline.

Core fields:
- `track_id`
- `timestamp`
- `position` (lat/lon/alt)
- `kinematics` (heading, speed, vertical rate)
- `identity` (icao/callsign when available)
- `source_meta` (source id, confidence, freshness)

### 2) Remote ID drone report
Represents drone/operator Remote ID data from OdinScope serial JSON.

Core fields:
- `track_id` (RID UAS id)
- `timestamp`
- `drone_position` and motion
- `operator_position` (if available)
- `identity` (UAS/operator identifiers)
- `decode_quality` (crc/fragments/errors)
- `source_meta`

### 3) RF scan event report
Represents RF detections from the RTL-SDR scanner pipeline.

Core fields:
- `event_id`
- `timestamp`
- `frequency_mhz`
- `strength_dbm`
- `snr_db`
- `modulation` / `band`
- `activity_status`
- `source_meta`

### 4) Source/system status report
Represents ingest and hardware/system health.

Core fields:
- `source_id`
- `timestamp`
- `ingest_state` (healthy/degraded/stale/offline)
- `last_update_time`
- `expected_cycle_ms`
- `stale_after_ms`
- `error_summary`

## Normalization and typing notes
- Use explicit report typing in ingest pipeline and internal transport.
- Normalize all timestamps to ISO-8601 UTC.
- Keep source-specific fields in optional extension maps; avoid polluting core normalized schema.
- Preserve provenance (`source_id`, parser version, decode confidence) for auditability.
