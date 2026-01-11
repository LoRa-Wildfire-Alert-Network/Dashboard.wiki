_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Requirements & Scope

> Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

## Condensed requirements
### Functional requirements
1. Real-time display of sensor data from LoRa nodes
2. Interactive map showing sensor location with status indicators
3. Alert system that triggers notifications when thresholds are exceeded
4. Mobile-responsive interface
5. System health monitoring showing online/offline node status

### Non-functional requirements (metrics)
- Responsiveness:
    - Map should render smoothly with up to 50 sensor nodes
    - UI must be fully functional on mobile devices
    - Alert notifications should be delivered within 10 seconds of threshold breach
    - Dashboard should load within 3 seconds on standard internet connections
- Reliability:
    - Graceful handling of LoRa gateway disconnections
    - Automatic reconnection for real-time data streams
    - Data persistence during temporary network outages
- Security baseline:
    - Encrypted password storage using industry-standard hashing
    - HTTPS/TLS for all data transmission
    - Role-based access control enforced on all API endpoints
    - Session management with automatic timeout

## Key user stories
- As a **TBD**, I want **TBD**, so that **TBD**.
- As a **TBD**, I want **TBD**, so that **TBD**.

## Scope
### In-scope (this term)
- Real-time sensor data display (temperature, humidity, AQI)
- Interactive map with sensor locations and status
- Alert generation based on configurable thresholds
- Alert notifications
- Organization structure
- User authentication
- System health monitoring
- Mobile-responsive interface
- LoRa gateway integration and data ingestion pipeline
- Database schema for sensors, readings, alerts, users, organizations
- REST API with real-time data connections
- Basic frontend framework with core components

### Out-of-scope
- Predictive analytics and fire risk scoring
- Historical data visualization and trend analysis
- Time-series graphs and charts
- Alert acknowledgment
- Advanced incident management
- Network topology visualization
- Data export functionality
- Advanced filtering and search capabilities
- Dashboard customization and user preferences
- Bulk sensor management tools
- Detailed audit logs and reporting
- Performance optimiaztion at scale
- Comprehensive user documentation and help system

## Project risks (high-level)
- Risk: TBD → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)

