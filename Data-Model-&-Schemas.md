_Owner: Zachary Speiser | Last updated: 2026-03-07 | Status: Alpha Release_

# Data Model & Schemas

## Purpose
Document ERD-level entities, migration strategy, and seed data for the LoRa Wildfire Alert Network backend database. The database stores sensor nodes, telemetry readings, user accounts, subscriptions, and alert events used by the dashboard and alert system.

## Entities

**Gateways**
- Represents LoRa gateways that receive telemetry from sensor nodes.
- Fields:
  - `gateway_id` (TEXT, primary key)

**Nodes**
- Represents deployed LoRa sensor nodes in the field.
- Fields:
  - `device_eui` (TEXT, primary key)
  - `node_id` (TEXT)
  - `last_seen` (TEXT)
  - `gateway_id` (TEXT, foreign key → gateways.gateway_id)

**Telemetry**
- Stores environmental readings reported by nodes.
- Fields:
  - `id` (INTEGER, primary key)
  - `device_eui` (TEXT, foreign key → nodes.device_eui)
  - `gateway_id` (TEXT, foreign key → gateways.gateway_id)
  - `timestamp`
  - `device_timestamp`
  - `latitude`
  - `longitude`
  - `altitude`
  - `temperature_c`
  - `humidity_pct`
  - `battery_level`
  - `smoke_detected`
  - `rssi`
  - `snr`

**Users**
- Represents dashboard users authenticated through the external authentication provider.
- Fields:
  - `auth_sub` (TEXT, primary key)
  - `email`
  - `created_at`

**User Node Subscriptions**
- Stores which nodes a user is subscribed to for alerts and monitoring.
- Fields:
  - `user_id` (foreign key → users.auth_sub)
  - `device_eui` (foreign key → nodes.device_eui)
- Composite primary key: `(user_id, device_eui)`

**Alerts**
- Represents generated alert events triggered by telemetry thresholds.
- Fields:
  - `id`
  - `dev_eui`
  - `alert_type`
  - `message`
  - `created_at`
  - `acknowledged`
  - `acknowledged_at`

**Alert Preferences**
- Stores user-defined alert conditions for specific nodes.
- Fields:
  - `id`
  - `user_id`
  - `dev_eui`
  - `enabled`
  - `temp_over_c`
  - `battery_below_pct`
  - `smoke_detected`
  - `last_sent_at`
  - `created_at`
  - `updated_at`

**Alert Queue**
- Temporary queue used for sending alert notification emails.
- Fields:
  - `id`
  - `email`
  - `dev_eui`
  - `alert_type`
  - `message`
  - `created_at`
  - `in_progress`
  - `in_progress_at`
  - `processed`
  - `processed_at`

**Latest Telemetry View**
- A database view that returns the most recent telemetry entry per node.

## Relationships (ERD notes)

- One **gateway** can receive data from many **nodes**.
- One **node** can generate many **telemetry records**.
- One **user** can subscribe to many **nodes**.
- Each **node** can have many **subscribed users**.
- Telemetry readings may generate **alert events**.
- **Alert preferences** define per-user alert thresholds for specific nodes.
- Alerts are placed into the **alert queue** for asynchronous notification processing.

## Migrations strategy

- Tool: SQLite schema managed through SQL initialization scripts.
- Database tables are created using `CREATE TABLE IF NOT EXISTS` statements.
- Schema updates are handled through controlled migration scripts during deployment.
- Indexes are created for frequently queried fields such as telemetry timestamps, alert status, and subscriptions.

## Seed data

Initial data may include:

- Test **gateway records** for development environments
- Sample **sensor nodes** with known locations
- Example **telemetry readings** used for UI testing
- Test **user accounts** and **subscriptions** for demonstration and development