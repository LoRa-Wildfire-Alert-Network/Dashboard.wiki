_Owner: Derek Knowlton | Last updated: 2026-03-06_

# LoRa Wildfire Alert Network - Dashboard Wiki
Welcome to the comprehensive documentation for the LoRa Wildfire Alert Network Dashboard. This wiki provides detailed information about system architecture, deployment, troubleshooting, and best practices for managing the wildfire detection and alert system.

## About the System
The LoRa Wildfire Alert Network is a distributed sensor network designed to detect and alert communities about potential wildfires. The system uses LoRa (Long Range) wireless technology to communicate between remote sensors and a central dashboard, enabling early detection in areas where traditional infrastructure might be limited.

### Key Features
- Real-time monitoring: Continuous data collection from distributed sensor nodes
- Alert Management: Automated alert generation and distribution
- Geographic Visualization: Map-based interface showing sensor locations and alert zones

### System Components
1. Sensor Nodes: LoRa-enabled devices deployed in the field to detect fire indicators
2. Gateway Network: LoRa gateways that relay sensor data to the central system
3. Dashboard Application: Web-based interface for monitoring and management
4. Alert System: Notification engine for distributing alerts relevant parties
5. Database Layer: Persistent storage for sensor data, alerts, and configuration

## Wiki Pages
- [Project Overview & Goals](<Project Overview & Goals>)
  - A one-page summary of the problem, who benefits, and what “success” looks like (a short demo checklist works well). This anchors the team and gives graders a clear lens for evaluation.

- [Team Roles and Contributions](<Team Roles and Contributions>)
  - Identifies each team member’s primary responsibilities and contributions to the project, including development areas, documentation, system design, and collaboration roles. This clarifies how work was divided across the team and highlights individual contributions to the LoRa Wildfire Alert Network.

- [System Design (with diagrams)](<System Design (with diagrams)>)
  - The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
  - Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

- [User Guide / Application Walkthrough](<User Guide Application Walkthrough>)
  - Provides step-by-step instructions for using the LoRa Wildfire Dashboard, including account setup, navigating the map and node list, subscribing to nodes, viewing telemetry data, and managing alerts. This guide is intended for non-technical users such as emergency responders, land managers, and monitoring personnel.

- [Known Issues and Technical Debt](<Known Issues and Technical Debt>)
  - Documents current system limitations, known bugs, and areas where temporary solutions or shortcuts were used. This page helps track technical debt and outlines improvements planned for future development.

- [Future Work](<Future Work>)
  - Describes potential improvements, planned features, and areas for further development beyond the current release. This section highlights opportunities to expand the system’s capabilities and improve reliability, performance, and usability in future versions.

- [API and Data Model Reference](<API and Data Model Reference>)
  - Documents the backend REST API endpoints and the underlying data model used by the system, including request and response formats, authentication requirements, and the structure of entities such as users, nodes, telemetry, and alert preferences.

- [Team Standards for Development](<Team Standards for Development>)
  - A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
    - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
    - Coding Standards – language/style guides, linting, formatting, comments, etc.
    - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
    - Branching & Release – git flow, versioning, tagging, release checklist.
    - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
    - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

- [Requirements & Scope](<Requirements & Scope>)
  - A concise overview of the system’s functional requirements, non-functional performance and reliability goals, key user stories, and the defined scope of the current Alpha release. This page clarifies what the LoRa Wildfire Alert Network is designed to do this term and what features are intentionally outside the current build.

- [Decision Log (short design notes)](<Decision Log (short design notes)>)
  - A record of key design and implementation decisions made during development. Each entry briefly describes the problem considered, the options evaluated, the decision made, and the reasoning behind it. This helps future contributors understand why certain technical choices were made and prevents revisiting previously resolved discussions.

- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones demos)>)
  - For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

- [Data Model & Schemas](<Data Model & Schemas>)
  - Documents the backend database structure used by the LoRa Wildfire Alert Network, including core entities such as gateways, sensor nodes, telemetry readings, users, subscriptions, alerts, and alert preferences. It also describes relationships between entities, indexing strategy, and how the database schema is initialized and maintained.

- [Data, Security, and Ethics](<Data, Security, and Ethics>) 
  - What data you collect, how you protect it, and any ethical risks or mitigations.

## Demo checklist (definition of success)
- [ ] Visit the live dashboard and sign in or create an account
- [ ] Browse the node list or map view — expand any node card to see detailed telemetry and historical data
- [ ] Subscribe to a node to receive threshold alerts