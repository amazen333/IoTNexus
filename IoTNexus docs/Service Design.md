
##📘 IoTNexus MVP — Independent Services + Unified Portal GUI

##🧭 Design Principles
**Feature Driven Development (FDD) →** Each handler is a modular service.

**Independence →** Services can run standalone or be combined.

**Integration →** Unified portal GUI consumes APIs from all services.

**Infra agnostic →** Deployable on premise or AWS cloud.

##🧩 🏗️ Domain Driven Portal Design

#🔑 Key Adjustments
**Domain driven headers →** Instead of “SNMP / MQTT / Geo Tracking / Metrics”, we group under business domains:

**🧩 Device Discovery →** wraps SNMP, MQTT, protocol handlers.

**🌍 Location Services → GPS** ingestion, geofencing, movement history.

📊 Telemetry & Health → Metrics, thresholds, predictive analytics.

🔐 Security & Compliance → IAM, MFA, audit logging.

Protocols hidden → They remain inside the Discovery Service, not exposed in the GUI.

Geo Tracking repositioned → Treated as Location Services, not a commercial/business domain.


#📡 SNMP Handler Service
**Purpose**: Legacy device monitoring via SNMP.

**API Endpoints:

GET /snmp/devices → List discovered SNMP devices.

GET /snmp/device/{id}/status → Poll device status.

POST /snmp/trap → Receive SNMP trap events.

GET /snmp/mib/{vendor} → Retrieve MIB classification.

**Integration:

Portal GUI → Device list, trap alerts, vendor classification.

##🔌 MQTT Handler Service
Purpose: IoT telemetry ingestion via MQTT.

**API Endpoints:

POST /mqtt/connect → Connect to broker.

GET /mqtt/topics → List subscribed topics.

GET /mqtt/topic/{name}/messages → Retrieve recent messages.

POST /mqtt/qos → Configure QoS level.

**Integration:

Portal GUI → Topic hierarchy, live sensor data stream.

#🌍 Geo Tracking Handler Service
#Purpose: GPS ingestion + location features.

**API Endpoints:

POST /geo/device/{id}/location → Submit GPS coordinates.

GET /geo/device/{id}/location → Current location.

GET /geo/device/{id}/history → Movement history.

POST /geo/geofence → Define geofence boundaries.

GET /geo/geofence/events → Retrieve geofence alerts.

**Integration:

Portal GUI → Map visualization, geofence alerts, movement replay.

##📊 Metrics Handler Service
**Purpose: Device telemetry monitoring.

**API Endpoints:

POST /metrics/device/{id} → Submit metrics (CPU, memory, battery, temp).

GET /metrics/device/{id} → Current metrics snapshot.

GET /metrics/device/{id}/history → Historical metrics.

POST /metrics/alerts → Define threshold alerts.

**Integration:

Portal GUI → Health dashboards, alerts, trend graphs.

##🎯 MVP Goal
Deliver a stable MVP rapidly by extending hosted ThingsBoard Community via APIs.

Ensure each handler is independent but can be combined under a unified portal GUI.

Guarantee infra independence → deployable on premise or AWS cloud.
