# ATAK-AirScope

**AirScope by 3rdEchelon.io** is a commercial ATAK plugin experience that unifies air and RF awareness behind the **OdinScope** hardware product surface.

## Product positioning
- Repository/project: `ATAK-AirScope`
- Operator-facing plugin branding: **AirScope by 3rdEchelon.io**
- Hardware presented to operators: **OdinScope**
- Internal implementation details (RTL-SDR, Meshtastic/serial board specifics) are intentionally hidden from normal operator workflows.

## High-level architecture
- **OdinScope serial JSON feed**: Remote ID ingest
- **RTL-SDR pipeline**: ADS-B ingest and RF scan ingest
- **AirScope ATAK plugin**: normalization, fusion, display, and alerting

## Operator UX baseline
Primary operator-facing views:
- **Air** (aircraft + drone tracks)
- **Drone** (Remote ID specific details and operator context)
- **RF** (scanner detections/alerts)
- **Status** (source health, freshness, update cadence)

The UX emphasizes a unified OdinScope experience and explicit data freshness/cycle awareness.

## Documentation index
- [Architecture](docs/architecture.md)
- [UX/UI Plan](docs/ux-ui.md)
- [Data Models](docs/data-models.md)
- [Roadmap](docs/roadmap.md)

## Scope of this blueprint PR
This repository stage is documentation-first and defines the initial implementation plan for continued development.
