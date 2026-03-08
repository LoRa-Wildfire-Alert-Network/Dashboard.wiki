_Owner: Zachary Speiser | Last updated: 2026-03-07 | Status: Alpha Release_

# Future Work

> Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Limits of the current build

- **SQLite database** is currently used for development and small-scale deployment. While it works well for the Alpha release, it is not ideal for large-scale production systems with many concurrent users.
- **Map clustering** is not implemented, which means areas with many sensor nodes may appear visually cluttered on the dashboard map.
- **Alert history UI** is limited. Alerts can be generated and acknowledged through the backend, but a full user-facing alert history interface is still under development.
- **Real-time updates** rely on periodic polling rather than a push-based system (such as WebSockets), which can introduce small delays in dashboard updates.
- **Limited automated testing** exists for backend endpoints and ingestion logic.

## If we had two more weeks

- Implement **map marker clustering** to improve visualization when many nodes exist in a small geographic area.
- Add **real-time dashboard updates using WebSockets** so that node status changes appear immediately.
- Build a **complete alert history and management interface** in the dashboard.
- Expand **automated testing** for API endpoints and ingestion scripts.
- Improve **system monitoring and logging** to better track ingestion errors and alert delivery.
- Improve **documentation coverage** and inline comments across backend services.

## Tips for the next team

- Start with: [Home](<Home>) and [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
- Review: [Decision Log (short design notes)](<Decision Log (short design notes)>)
- Review the **Backend API documentation** to understand available endpoints and data models.
- Inspect the **data ingestion pipeline (`data_listener.py`)** to understand how telemetry flows into the database.
- Use the **API endpoints** and dashboard UI together to trace how telemetry data becomes alerts and map updates.
- Before adding major features, ensure **environment variables and configuration** are correctly set using the `.env` file.