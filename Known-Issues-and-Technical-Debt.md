_Owner: Zachary Speiser | Last updated: 2026-02-09 | Status: Alpha Release_

# Known Issues and Technical Debt

This section documents known technical debt in the LoRa Wildfire Alert Network. These are shortcuts or temporary decisions that work for now but should be improved as the system grows.

Identifying these early helps maintain long-term reliability, especially for a wildfire monitoring system where uptime and data integrity matter.

---

## Known Issues (Alpha)

These are current system limitations observed in the Alpha release.

### Alert Notification Delay
Alert emails may take several seconds to process due to background worker timing.

### Map Rendering with Many Nodes
If many nodes exist in the same area, the map may appear cluttered because clustering is not yet implemented.

### Telemetry History Limit
The dashboard currently displays the most recent 50 telemetry records per node.

### Status Refresh Delay
Node status updates may take several seconds after new telemetry is received.

---

## Medium Priority

### SQLite Used for Development
SQLite works well for development but is not ideal for scaling in production.

**Plan:** Migrate to PostgreSQL before final deployment.

---

### Limited Inline Documentation
Some ingestion and backend logic lacks clear comments explaining how it works.

**Plan:** Improve documentation during cleanup cycles.

---

## Low Priority

### Inconsistent Naming Conventions
Some variable and route names are inconsistent between backend modules.

**Plan:** Standardize naming during future refactors.

---

## Management Strategy

We will:
- Review this page during sprint planning  
- Prioritize high-risk reliability issues first  
- Gradually fix lower-priority items during feature development  
- Update this page as items are resolved