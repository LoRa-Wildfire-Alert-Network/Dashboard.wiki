_Owner: Derek Knowlton | Last updated: 2026-03-02 | Status: Alpha Release_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones

---

### Milestone 1 — Winter Quarter Release (Target: 2025-03-09)

#### What's new
* Interactive map displaying all active LoRa mesh nodes with real-time location and status
* Node card list view with expandable cards showing detailed telemetry (temperature, humidity, smoke levels)
* Historical telemetry data storage and visualization per node
* Alert system: notifications sent to users subscribed to specific nodes when thresholds are exceeded (temp > 70°C, smoke detected, humidity < 15–20%)
* User authentication via Clerk.js (sign up, login, protected routes)
* Responsive mobile layout

#### How to try it
1. Visit the live dashboard and sign in or create an account
2. Browse the node list or map view — expand any node card to see detailed telemetry and historical data
3. Subscribe to a node to receive threshold alerts

#### Known issues
* Node status may take several seconds to refresh after a new telemetry reading is received
* Alert notifications may experience minor delays under high message volume
* Map clustering is not yet implemented — dense node areas may appear cluttered
* Historical data charts may render slowly for nodes with large telemetry histories

---

### Milestone 2 — Spring Quarter Release

#### What's new
* Alert history log: users can view past threshold events per node with timestamps and resolved status
* Acknowledge/dismiss alerts from the dashboard UI
* Map clustering for dense node deployments to reduce visual clutter
* Node health indicators: flag nodes that have gone offline or stopped reporting telemetry
* Admin panel for managing registered nodes, users, and subscription assignments
* Configurable alert thresholds per node (override global defaults per user or admin)

**How to try it**
1. TBD
2. TBD

**Known issues**
- TBD

## Demo readiness checklist (per milestone)
- [ ] Tests passing
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)

