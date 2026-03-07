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

## REQUIRED: Must-have wiki pages (if applicable to your project)
- [Project Overview & Goals](<Project Overview & Goals>)
  - A one-page summary of the problem, who benefits, and what “success” looks like (a short demo checklist works well). This anchors the team and gives graders a clear lens for evaluation.
- [Team Standards for Development](<Team Standards for Development>)
  - A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
    - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
    - Coding Standards – language/style guides, linting, formatting, comments, etc.
    - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
    - Branching & Release – git flow, versioning, tagging, release checklist.
    - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
    - CI/CD – policy and pipeline overview, who builds what and when, what runs where.
- [Requirements & Scope](<Requirements & Scope>)
  - Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.
- [System Design (with diagrams)](<System Design (with diagrams)>)
  - The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.
- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
  - Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”
- [Decision Log (short design notes)](<Decision Log (short design notes)>)
  - Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.
- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones - demos)>)
  - For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.
- [Handoff, Reflection, and Future Work](<Handoff, Reflection, and Future Work>)
  - Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Recommended pages (choose 3 or more)
- [Data, Security, and Ethics](<Data, Security, and Ethics>) – What data you collect, how you protect it, and any ethical risks or mitigations.
- [API Spec](<Backend API>) – endpoints/contracts, example requests/responses.
- [Technical Debt](Technical-Debt) – Known shortcuts, risks, and planned improvements in the current system.

## Demo checklist (definition of success)
- [ ] Visit the live dashboard and sign in or create an account
- [ ] Browse the node list or map view — expand any node card to see detailed telemetry and historical data
- [ ] Subscribe to a node to receive threshold alerts
