# AirScope Implementation Roadmap

## Phase 1 — OdinScope Remote ID ingest + ATAK markers
- Implement OdinScope serial ingest for RID JSON.
- Normalize RID reports and render drone/operator markers.
- Add freshness indicators for RID feed status.

## Phase 2 — ADS-B ingest/render
- Integrate RTL-SDR ADS-B decode pipeline.
- Normalize aircraft reports and render aircraft tracks.
- Expose ADS-B decode cadence and stale states in Status.

## Phase 3 — RF scanner events/alerts
- Integrate RTL-SDR RF scan pipeline.
- Normalize RF event reports.
- Add RF list view and threshold/watch-based alerts.
- Expose RF scan cycle cadence in Status.

## Phase 4 — Unified fused dashboard + alerting refinement
- Refine Air/Drone/RF/Status views into a cohesive operational workflow.
- Improve cross-source fusion and de-duplication handling.
- Tune alert severity, noise controls, and stale-data behavior.
- Prepare commercial hardening and rollout checklist.
