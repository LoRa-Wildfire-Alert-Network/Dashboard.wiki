_Owner: Derek Knowlton | Last updated: 2026-03-06 | Status: Alpha Release_

# Release Plan & Notes (milestones/demos)

## Milestones

---

### Milestone 1 — Winter Quarter Alpha Release (Target: 2026-03-09)

#### What's new
* Interactive map displaying LoRa sensor nodes with real-time status indicators
* Node list view with expandable cards showing detailed telemetry (temperature, humidity, battery level, smoke detection)
* Backend data ingestion pipeline that collects telemetry from LoRa nodes and stores it in the database
* Alert system: notifications sent to users subscribed to specific nodes when thresholds are exceeded (smoke detected, high temperature, low humidity)
* User authentication and account management
* Node subscription system allowing users to follow specific sensors
* Responsive dashboard interface for desktop and mobile browsers
* REST API providing access to telemetry, node data, subscriptions, and alert preferences

#### How to try it
1. Visit the live dashboard and sign in or create an account
2. Browse the node list or map view — expand any node card to see detailed telemetry and recent readings
3. Subscribe to a node to receive threshold alerts

#### Known issues
* Node status may take several seconds to refresh after new telemetry is ingested
* Alert notifications may experience minor delays depending on ingestion timing
* Map clustering is not yet implemented — dense node areas may appear cluttered
* Telemetry updates rely on periodic polling rather than real-time push updates

---

### Milestone 2 — Spring Quarter Release

#### What's new
* Alert history interface allowing users to view past alert events
* Ability to acknowledge or dismiss alerts from the dashboard UI
* Map clustering for dense sensor deployments
* Improved system monitoring for node connectivity and health
* Additional API improvements and backend validation
* Expanded automated testing and system logging

**How to try it**
1. TBD
2. TBD

**Known issues**
- TBD