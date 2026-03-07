_Owner: Derek Knowlton | Last updated: 2026-03-06 | Status: Alpha Release_

# Data, Security, and Ethics

## Purpose
Describe what data you collect, how you protect it, and any ethical risks or mitigations.

## Data inventory
- Data collected: Emails, environment data, user preferences
- Data sources: Clerk (For auth), LoRa nodes with environment sensors
- Data retention: Indefinitely (will revisit after alpha deployment)

## Security controls (high level)
- AuthN/AuthZ: Clerk JS + JWT
- Encryption (in transit/at rest): None (Currently, no sensitive data is stored)

## Ethical risks and mitigations
- System could be used by persons with ill intentions
    - Exact locations of nodes will be hidden to the general public

