# 📘 IoTNexus Device Classification Features  
### 🏗️ Expanded by Features (FDD Strategy)  

> 🧭 IoTNexus is designed using a **Feature Driven Development (FDD) strategy**.  
> Each capability is introduced as a **feature module**, ensuring incremental growth and modular scalability.  
> Device classification is built **independent of specific infrastructure tools**, allowing seamless expansion across protocols and telemetry types.  

---

## 📑 Device Categories (Feature Modules)  

- 📡 **SNMP Devices**  
  - Manage legacy network devices via SNMP protocols.  
  - Supports polling, traps, and MIB based classification.  

- 🔌 **MQTT Devices**  
  - IoT sensors and lightweight telemetry.  
  - Topic based classification, QoS levels, and device grouping.  

- 🌍 **Geo Tracking Devices**  
  - GPS enabled devices.  
  - Location classification, geofencing, and movement history.  

- 📊 **Metrics & Telemetry Devices**  
  - Performance and health monitoring.  
  - Classifies devices by metric type (CPU, memory, battery, temperature).  

---

## 🎯 Purpose  
- Enable **feature driven classification** of devices.  
- Expand IoTNexus incrementally: each protocol or telemetry type is a **new feature**.  
- Provide modularity: SNMP, MQTT, Geo tracking, Metrics can be added independently.  

---

## 📈 Roadmap Extensions  
- 📡 CoAP Devices → Lightweight RESTful IoT protocol  
- 🔗 Zigbee Devices → Smart home mesh networking  
- 📶 BLE Devices → Low energy sensors and wearables  
