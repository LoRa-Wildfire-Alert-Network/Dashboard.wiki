_Owner: Derek Knowlton | Last updated: 2026-01-11 | Status: Alpha Release_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

### **System Architecture**

<img width="678" height="235" alt="System architecture overview" src="https://github.com/user-attachments/assets/bfc9a7e8-52b4-4da1-b813-db00d5ba943d" />

Figure 1: System Architecture Overview

<img width="530" height="322" alt="Simple overview of top-level component interactions" src="https://github.com/user-attachments/assets/68e793ab-d1b2-4a41-a4ac-e1f9025e2f40" />

Figure 2: Simple overview of top-level component interactions

This project implements a wildfire detection and monitoring system that uses LoRaWAN-connected environmental sensors, a gateway network server, and a web dashboard for real-time visualization. The system's goal is to detect fire-related conditions, such as temperature spikes and smoke concentration, and display them on a responsive user interface for rapid analysis and alerting.

- **Data Pipeline**

**1.1 Sensor Communication**

- Each deployed LoRa node Measures environmental data (temperature, humidity, smoke level)
- Transmits readings periodically over LoRaWAN to a gateway
- Sends payloads with data formatted as a compact binary or JSON-encoded

**1.2 Network and Application Server**

- The LoRa gateway forwards packets to the Network Server, which validates and decrypts messages.
- The Application Server publishes decoded payloads to a configured MQTT topic
- The MQTT broker (Mosquitto) acts as the intermediary between gateway and the custom backend.

**1.3 Backend MQTT Listener**

- The Phoenix backend includes a supervised GenServer process that
- Connects to the MQTT broker on startup.
- Subscribes to all network server uplink topics
- Parses each incoming message to extract
  - Device EUI
  - Sensor readings
  - Timestamp and metadata
  - Stores the readings in PostgreSQL

**2\. Database and Storage Design**

**2.1 Schema Overview**

<img width="561" height="227" alt="Screenshot 2026-01-11 at 21 30 56" src="https://github.com/user-attachments/assets/5de53553-b1a4-4f41-8ad2-c2da3a0efbbf" />

Figure 3: Database Schema

- The database will have three main objects it stores: nodes, telemetry data, and alerts. See the above photo for reference
- The node objects will track when it was last seen, where they were installed, the firmware version, and a unique identifier. The node objects will have a one-to-many relationship with telemetry objects and a one-to-many relationship with alerts.
- The telemetry object will hold which node reported, the sensor data, the battery level, and the location of the node. The telemetry objects will have a many-to-one relationship with nodes.
- The alerts object will hold the node that sent the telemetry data that triggered the alert, what sensor data was at the threshold level, the time that it was sent, and the message that was sent to users. The alerts object will have a many-to-one relationship with nodes.

**2.2 Data Retention Policy**

- Raw telemetry data will be retained for 30 days. Telemetry data that triggers an alert event will be kept for up to 5 years for regulatory and reporting compliance. Daily summaries of node data will be kept indefinitely for long-term trend visualization. Nodes will be kept even if put out of service to retain telemetry accuracy.

### **Functional Area Detail (components/modules)**

**Web Dashboard**

<img width="551" height="271" alt="Screenshot 2026-01-11 at 21 31 58" src="https://github.com/user-attachments/assets/a2db9444-eb86-4967-ac63-b31affd4736c" />

Figure 4: Simple Mockup of Dashboard Design

- The web dashboard serves as a real-time monitoring interface system and is the primary human-machine interface for the LoRa Wildfire Early Detection and Alert system ("The System"). The dashboard will provide real-time monitoring and analysis capabilities and display sensor data through an interactive web interface. The interface must handle streaming sensor data from multiple LoRa nodes, display geographic locations, visualize environmental metrics, and provide immediate visual/auditory alerts when fire conditions are detected.
- **UI / UX -** The dashboard follows a three-panel layout optimized for real-time monitoring workflows.
  - **Interactive Map (Center Panel)**

The map in the middle will be interactive, with users being able to drag and view a new area or scroll to zoom in and out. Node markers will follow the map and stay at their reported geographic location. Node markers will change color depending on the node's health or sensor readings; green for normal operation, yellow for warnings, and red for critical alerts. Users will be able to select the nodes from the map to view more details about the node on the left-hand side. The map will utilize clustering for areas with multiple nearby nodes to prevent visual clutter at zoomed-out views.

- - **Node Details Panel (Left Side)**

The left-hand side will show the currently selected node's detailed data. This will include temperature, humidity, battery reading, and other sensor data reported by the node. It will also give the name of the node as well as the geographic coordinates of the node. Each metric will be displayed with clear visual indicators showing whether values are within normal ranges or approaching dangerous thresholds. Battery levels will be prominently displayed to help identify nodes that may need maintenance.

- - **Alerts and Node List Panel (Right Side)**

The right-hand side of the screen will show active alerts (for reported fires) and warnings (for possible fire conditions and low sensor health statuses). Alerts will be sorted by severity and timestamp, with the most critical items appearing at the top. Each alert will display the triggering node, confidence level, and relevant sensor readings. Below the active alerts and warnings, there will be a scrollable list of all currently visible node markers on the map. This makes it easier to spot and select nodes that are in more dense areas. The node list will show each node's current status indicator and battery percentage for quick health assessments.

**Interfaces / API / Server endpoints** 
For real-time updates, we will utilize WebSocket connections to receive live sensor data from the backend. The dashboard will subscribe to specific data streams for each visible node, allowing for efficient updates without polling. WebSocket connections will include automatic reconnection logic with exponential backoff to handle network interruptions gracefully. The frontend will implement data throttling to limit UI updates to 1-2 times per second per node, preventing performance issues while maintaining responsiveness.

**Technologies** 
The dashboard should be built on React with TypeScript. React is great for building user interfaces and integrates with many JavaScript libraries that make real-time updates and mapping quite easy. TypeScript adds type safety for various data points we will be processing from the node's sensors, which helps prevent runtime errors when handling sensor readings and ensures consistency across the application. We will use Vite as the build tool for faster development and optimized production builds. For data visualization, we should use Recharts for historical node data and Leaflet for geospatial mapping of node locations. Leaflet provides a lightweight, flexible mapping solution that works well with custom markers and overlays. It supports various tile layers and can handle hundreds of markers efficiently. Recharts will be used for any time-series data visualization, such as temperature trends or historical readings, if those features are added in future iterations.

**Other** 
The UI should utilize Tailwind CSS for responsive, modern styling. Tailwind's utility-first approach allows for rapid development and consistent design patterns across components. The dashboard will be fully responsive to support viewing on tablets and mobile devices in addition to desktop monitors. To maintain smooth performance with multiple active nodes, the dashboard will implement several optimization strategies. Map markers will use virtual rendering, only creating DOM elements for nodes currently visible in the viewport. Component memoization will prevent unnecessary re-renders when data updates don't affect specific UI sections. Data updates will be batched to reduce the number of state changes per second. The dashboard will implement comprehensive error handling for network failures, invalid data, and connection losses. Users will see clear status indicators showing connection health and will receive notifications if data streams are interrupted. The application will cache the most recent node states to continue displaying information during brief outages.

**Network Server & Gateway**

- The Network Server and Gateways handle all communication upsteam of the individual nodes in the wildfire detection network. Sensor nodes continuously collect data on temperature, smoke, and humidity, and send it to the gateways. The gateways then forward this information to the network server, which checks for errors, organizes the data, and exposes it via a REST API for the web dashboard to ingest and process.
- The Gateway servers play a critical role as well in ensuring that messages from sensors reliably reach the server and eventually the web dashboard to be seen by users. The gateway server aggregates and processes sensor data via the LoRaWAN protocol and exposes it to the network server. This is then sent to the web dashboard where when potential wildfire activity is identified, the system generates alerts that can be sent to emergency responders.
- By carefully planning the placement of gateways, managing message traffic, and ensuring efficient data handling at the server and packet level, the network can provide extensive coverage over large areas while keeping communication delays and data loss to a minimum. This architecture allows the system to operate continuously, providing real-time monitoring and reliable early warnings for wildfire detection.

**Data Processing and Alert Algorithm**
The data processing and alert algorithm handles the flow of information from sensor nodes to the web dashboard, including data validation, analysis, and alert generation.

The algorithm performs the following tasks:
  - Poll for Sensor Data
    - The network server continuously receives and monitors incoming data from gateways.
  - New sensor readings are queued for processing.
  - Fetch and Parse Data
    - Sensor messages (temperature, smoke, humidity) are parsed and converted into structured objects for processing. This allows the system to standardize data from multiple sensor types and locations.
  - Validate and Clean Data
  - Check for missing or corrupted sensor readings.

**Interfaces / API / Server endpoints** 
- Standard ChirpStack API endpoints are used to log events. Historical data is preserved for reporting and analysis.

**Technologies** 
Initial reading and processing of sensor data Use standard ChirpStack application server routes to receive sensor node data from gateways. Data will include temperature, smoke, and humidity readings, among a few other fields such as location and battery levels, etc. The server network server parses incoming packets and converts them to JSON objects exposed via a REST API <https://www.chirpstack.io/> Caching of data for real-time monitoring Use Redis as a caching layer to temporarily store sensor data and intermediate analysis results. This would allow for real-time visualization on the web dashboard without overloading the main database. Data validation and preprocessing The network server should remove corrupted readings from the pipeline before sending upstream to the dashboard. Sensor readings are checked against thresholds. Analysis and wildfire detection The web dashboard backend runs algorithms to detect potential wildfire conditions.

This includes comparing current readings to historical averages, aggregating readings across multiple sensors, and possibly ML/simple predictive or threshold-based models. Alert generation and dashboard update Alerts are generated when sensor data indicate potential wildfire activity. Alerts are sent to the web dashboard in real time for first responders. The dashboard is built with features to forward notifications over email and SMS. Database storage All validated sensor readings and generated alerts are stored in a central database (PostgreSQL).

**Other** 
Monitoring and logging The system should log all messages, alerts, and errors for debugging and auditing. Prometheus and Grafana can be integrated for monitoring system performance and network health.

**Database Design & Dashboard backend**
The backend web server was created in Python using an API and connects to the database using psycopg2. This creates API endpoints that other applications can connect to and get data from. The backend service is a connection point between the database and the frontend dashboard. The dashboard uses the API endpoint to get information from the database to be displayed on the dashboard using JSON. The project will be reading from the database quite a bit; the backend is designed to keep everything simple and make SQL inquiries fast without a lot of complexity.

The CORS (Cross-Origin Resource Sharing) is also handled in the backend so that the dashboard can be run from anywhere on the internet, and it will still connect and share the data from the backend API. This is crucial because the system is made up of different parts running the backend, the database, and then another running the website where the dashboard is accessed. The API server makes sure everything is communicating correctly and the data is sent where it is needed. By only accessing the database with this API server, we keep the frontend from directly accessing the database and keep everything simple and easy to understand.

**Interfaces / API / Server endpoints**
  - GET /health: Confirmation that the backend is running.
    - Returns {"status": "ok"}
  - GET /nodes: This lists all the registered nodes.
    - Returns node_id, device_eui, and last_seen for each node.
  - GET /nodes/{node_id}/latest
    - Returns the latest telemetry row for a single node.
    - Data has GPS, environmental data, battery life, RSSI, SNR, and a timestamp.
  - GET /telemetry
    - Returns the raw telemetry rows.
    - Optional filters: node_id, t_from, t_to, limit
    - It is used by the dashboard to create historical graphs.
  - GET /latest
    - Returns the latest telemetry data row for all the nodes in the network.
    - It reads from the latest telemetry view.
    - It is used by the dashboard to refresh the map.
  - GET /summary
    - This is a quicker version of /latest to render the map quickly.
    - Returns only the data needed for the nodal pins.
  - GET /map/nodes
    - This is the same as /summary, but it can be filtered by viewpoint.
    - Optional filters: min_lat, max_lat, min_lon, max_lon
    - This supports larger deployment by only loading what is on the screen at the time.

**Technologies** 
The database technology we chose for this project is PostgreSQL. It stores all the data from all the nodes, including the telemetry data as well as the environmental data. Its purpose is to keep a record of all the measurements that are sent by the nodes so the backend server and the dashboard can access the most recent data. The database is the long-term memory containing all temperature readings, humidity percentages, whether smoke was detected or not, telemetry data, and signal values for every node in the system. The PostgreSQL system will keep everything safe and easy to query later. 

The database is accessed through the backend API using SQL queries that will keep everything running smoothly and have less chance of connection issues when there are a lot of users using the dashboard. The backend endpoints each use a specific SQL query and return the result in a JSON packet. The database is focused on telemetry, as this is the main core of the project, to find out the area where a fire has started. There is a special database view that has the latest telemetry called latest_telemetry that is used to load the dashboard map fast. It returns only the most recent row per node. That way, the dashboard doesn't need to scan all the telemetry data every time the page is loaded. 

The backend REST API handles the reading from the database; we also need a component that will collect the data from the LoRa nodes and save it to the database. That is currently being performed by another REST API endpoint that serves all the data from the nodes. This is done by the MQTT Listener that connects to the MQTT broker from Chirpstack and listens to all the data being sent by the LoRa nodes. Chirpstack uses MQTT topics that contain all the decoded telemetry data, and the listener subscribes to that topic to process each message in real-time. This method doesn't use API endpoints that can be compromised. It runs in the background, taking in new data from the nodes and turning that into rows in the database, directly keeping it updated. 

The MQTT service creates a failsafe way to make sure that all the data that is received is stored in the database and available to the dashboard to display. Currently, we are using an API endpoint that is vulnerable to the internet and uses a server to collect the data from the nodes every 3 seconds. Once we scale up to thousands of nodes and tens of thousands of users, the endpoint would be overwhelmed. By keeping these things separate, we avoid mixing up the real-time messaging with user requests. This way, the dashboard will work even when there are thousands of data packets being sent, keeping the database up to date without putting a load on the backend API. 

The MQTT listener supports the functional requirements in the project's requirements document. It will ensure that the data coming from the nodes to the gateway is placed into the database correctly so it can be used for data maps or to calculate alerts.

### **System Dependencies**
Software, hardware, etc. What externalities does this project or system depend on?

- System Software - Go, Python, JavaScript, HTML, CSS, SQL, PostgreSQL, Cloudflare, chirpstack, Leaflet.js, React, LoRaWAN, Docker
- System Hardware - ECE Team is responsible for the hardware aspect of this project and are still working on deciding what hardware to use.
- Data - No specialized datasets required
