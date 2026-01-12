_Owner: Derek Knowlton | Last updated: 2026-01-11 | Status: Draft_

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
- As a fire department dispatcher, I want to receive notifications on my mobile device when sensor nodes detect anomalous temperature, humidity, or AQI readings, so that I can immediately assess and respond to potential wildfire threats.
- As a private land owner, I want to receive alerts specifically for sensors near my property, so that I'm only notified about threats relevant to me.
- As a park ranger, I want to view alert details including timestamp, location, sensor readings, and trend data, so that I can determine if this is a genuine threat or a false positive.
- As a fire department chief, I want to access the dashboard from my mobile device with a responsive interface, so that I can monitor the system while in the field or away from my desk.
- As a private land owner, I want to only see sensors and alerts for properties I own or manage, so that my dashboard isn't cluttered with irrelevant information.
- As a municipality fire chief, I want to see which sensor nodes in my jurisdiction are online, offline, or experiencing connectivity issues, so that I know which areas have active monitoring coverage.
- As a system administrator, I want to receive notifications when sensors in my organization go offline for more than 30 minutes, so that I can dispatch maintenance teams.
- As a federal agency officer, I want to view battery levels for all sensors in my network, so that I can plan battery replacement schedules.
- As a private land owner, I want to see the last communication timestamp for each of my sensors, so that I know my property is being actively monitored.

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

