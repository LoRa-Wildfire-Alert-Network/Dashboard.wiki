_Owner: Zachary Speiser | Last updated: 2026-02-09 | Status: Alpha Release_

# Technical Debt

This section documents known technical debt in the LoRa Wildfire Alert Network. These are shortcuts or temporary decisions that work for now but should be improved as the system grows.

Identifying these early helps maintain long-term reliability, especially for a wildfire monitoring system where uptime and data integrity matter.

---

## High Priority

### Hardcoded Configuration Values
Some API URLs, ports, and database paths are written directly in the code.

**Plan:** Move all configuration values into environment variables or a centralized config file.

---

### MQTT Listener Reliability
If the MQTT broker disconnects or ChirpStack temporarily fails, the ingestion script may stop running instead of retrying automatically.

**Plan:** Add retry logic and stronger exception handling to prevent data loss.

---

## Medium Priority

### Limited Input Validation
Some FastAPI endpoints assume valid data and do not fully validate incoming requests.

**Plan:** Strengthen request validation using Pydantic models and clearer error responses.

---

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