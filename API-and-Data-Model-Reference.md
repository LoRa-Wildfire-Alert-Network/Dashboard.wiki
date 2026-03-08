_Owner: Zachary Speiser | Last updated: 2026-03-07 | Status: Alpha Release_

# LoRa Wildfire Backend API — Developer Guide

This document explains how to use the LoRa Wildfire Backend API — the service that provides access to node telemetry data, user subscriptions, and alert management for the LoRa Wildfire Alert Network.

---

## Version Information

- **Version:** 0.1.3  
- **Spec:** OpenAPI 3.1  
- **OpenAPI Endpoint:** `/openapi.json`

---

## Overview

The backend provides RESTful endpoints for accessing sensor data from LoRa nodes in real time.

It connects directly to a SQLite database continuously updated by `data_listener.py`.

Typical telemetry data includes:

- `device_eui`
- `latitude`
- `longitude`
- `altitude`
- `temperature_c`
- `humidity_pct`
- `battery_level`
- `smoke_detected`
- `rssi`
- `snr`

Some endpoints require authentication using a Clerk JWT.

---

## Data Model Overview

The LoRa Wildfire Alert Network stores sensor telemetry, user information, and alert configuration data in the backend database. The following entities represent the primary data structures used by the system.

---

### Users

Represents individuals who can access the dashboard and manage node subscriptions.

| Field | Description |
|------|-------------|
| id | Unique identifier for the user |
| email | Email address associated with the user account |
| auth_sub | Unique authentication identifier provided by the authentication service |

---

### Nodes

Represents LoRa sensor devices deployed in the field that monitor environmental conditions.

| Field | Description |
|------|-------------|
| dev_eui | Unique device identifier assigned to the LoRa sensor node |
| latitude | Geographic latitude of the node location |
| longitude | Geographic longitude of the node location |
| altitude | Elevation of the node above sea level (meters) |

---

### Telemetry

Stores environmental readings transmitted by sensor nodes.

| Field | Description |
|------|-------------|
| dev_eui | Identifier of the node that generated the telemetry |
| temperature | Recorded temperature in degrees Celsius |
| humidity | Relative humidity percentage |
| battery | Remaining battery level as a percentage |
| smoke_detected | Boolean value indicating whether smoke was detected |
| timestamp | Time when the telemetry reading was recorded |

---

### Alert Preferences

Defines which nodes a user is subscribed to for alert notifications.

| Field | Description |
|------|-------------|
| user_id | Identifier of the user who owns the alert preference |
| dev_eui | Identifier of the node the user is subscribed to |
| enabled | Indicates whether alerts are currently enabled for this node |

---

## Base URL

When running locally:

```text
http://127.0.0.1:8000
```

When hosted remotely:

```text
To be configured
```

---

# API Endpoints

---

## 1️⃣ Health Check

`GET /health`

Confirms the backend is running.

### Response

```json
{
  "status": "ok"
}
```

---

## 2️⃣ List All Nodes

`GET /nodes`

Returns all registered sensor nodes.

### Response Fields

- `device_eui`
- `node_id`
- `last_seen`

---

## 3️⃣ Latest Telemetry for a Specific Node

`GET /nodes/{device_eui}/latest`

Returns the most recent telemetry record for a specific node.

### Path Parameters

| Name | Type | Description |
|------|------|-------------|
| device_eui | string | Device EUI |

Returns 404 if no telemetry exists.

---

## 4️⃣ Telemetry Query Endpoint

`GET /telemetry`

Returns telemetry rows with optional filtering.

### Query Parameters

| Name | Type | Description |
|------|------|-------------|
| device_eui | string | Filter by device |
| t_from | string | ISO8601 start time |
| t_to | string | ISO8601 end time |
| limit | integer | Default 500, max 5000 |
| newest_first | boolean | Sort order |

---

## 5️⃣ Latest Telemetry for Subscribed Nodes

`GET /latest`

Returns latest telemetry for all nodes the authenticated user is subscribed to.

Authentication required.

---

## 6️⃣ Summary Endpoint (Map Optimized)

`GET /summary`

Returns compact latest telemetry payload for all nodes.

Used for map rendering.

---

## 7️⃣ Map Nodes with Viewport Filtering

`GET /map/nodes`

Returns compact latest telemetry for map display with optional viewport filtering.

### Query Parameters

| Name | Type | Description |
|------|------|-------------|
| min_lat | float | Minimum latitude |
| max_lat | float | Maximum latitude |
| min_lon | float | Minimum longitude |
| max_lon | float | Maximum longitude |
| limit | integer | Default 5000, max 10000 |

---

## 8️⃣ Subscriptions

### Subscribe to a Node

`POST /subscriptions/subscribe`

Authentication required.

### Request Body

```json
{
  "device_eui": "string"
}
```

Returns 404 if node not found.  
Returns 400 if already subscribed.

---

### Unsubscribe from a Node

`POST /subscriptions/unsubscribe`

Authentication required.

### Request Body

```json
{
  "device_eui": "string"
}
```

---

### List Subscriptions

`GET /subscriptions`

Returns list of subscribed `device_eui` values.

Authentication required.

---

## 9️⃣ Alert Preferences

### Create Alert Preference

`POST /alert-preferences`

Authentication required.

### Request Body

```json
{
  "dev_eui": "string",
  "enabled": true,
  "temp_over_c": 70.0,
  "battery_below_pct": 20.0,
  "smoke_detected": true
}
```

Returns 404 if node not found.  
Returns 400 if preference already exists.

---

### List Alert Preferences

`GET /alert-preferences`

Returns all alert preferences for current user.

Authentication required.

---

### Update Alert Preference

`PUT /alert-preferences/{pref_id}`

Authentication required.

Returns 404 if not found or not owned by user.

---

### Delete Alert Preference

`DELETE /alert-preferences/{pref_id}`

Deletes an alert preference.

Authentication required.

Returns 404 if the preference does not exist or is not owned by the user.

---

## 🔟 Alert History

### List Alerts

`GET /alerts`

Returns alert events for nodes the authenticated user is subscribed to.

### Query Parameters

| Name | Type | Description |
|------|------|-------------|
| limit | integer | Default 50, max 200 |
| dev_eui | string | Filter by device |
| acknowledged | boolean | Filter by acknowledgment status |

---

### Acknowledge Alert

`PUT /alerts/{alert_id}/ack`

Marks an alert as acknowledged.

Returns 404 if alert not found.

---

# Authentication

Some endpoints require a valid Clerk JWT.

Authentication is required for:

- Subscriptions
- Alert Preferences
- `/latest`

JWT must be provided as:

```text
Authorization: Bearer <token>
```

---

# Error Format

Validation errors return:

```json
{
  "detail": [
    {
      "loc": ["string", 0],
      "msg": "string",
      "type": "string"
    }
  ]
}
```

---

# Notes

- All responses are JSON  
- Timestamps use ISO8601 UTC format  
- Default telemetry limit is 500 rows  
- SQLite is used as the primary datastore  
- CORS is enabled  
- Alert emails are processed via background workers  