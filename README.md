# 🌦️ Real-Time Weather Data Pipeline using Microsoft Fabric

This project showcases an **end-to-end real-time data engineering pipeline** built entirely on **Microsoft Fabric**, using live **Delhi weather data**.
The goal is to demonstrate how Fabric’s unified ecosystem can handle streaming ingestion, processing, storage, automated alerting, and real-time analytics — all within a single platform.

---

## 🚀 **Project Overview**

The pipeline continuously fetches **live weather data** and processes it through Microsoft Fabric services to deliver **instant insights and automated temperature alerts**.
A real-time dashboard visualizes key metrics, enabling fast monitoring and actionable decision-making.

![Architecture diagram](Fabric_realtime.png)

---

## 🧩 **Architecture Components & Their Roles**

### **1. Weather Data Connector**

* Fetches **real-time Delhi weather data** directly into Fabric.
* Acts as the entry point for continuous ingestion.

### **2. Eventstream**

* Processes, filters, and routes the streaming weather feed.
* Ensures low-latency transformations before storage.

### **3. Eventhouse**

* Stores processed streaming data in a scalable warehouse-like environment.
* Enables fast querying and analytical operations on real-time data.

### **4. Activators**

* **High Temperature Activator** triggers alerts when temperature exceeds a critical threshold.
* **Low Temperature Activator** triggers alerts for unusually low temperatures.
* Provides automated event-driven notifications.

### **5. Real-Time Dashboard**

* Displays live temperature readings, trends, and triggered alerts.
* Allows continuous monitoring with minimal latency.

---

## 📊 **Pipeline Flow**

1. Weather Connector pulls live weather data for Delhi.
2. Eventstream processes and transforms the streaming data.
3. Cleaned data is routed into Eventhouse for querying.
4. Activators monitor the incoming temperature values.
5. Dashboards update instantly as data flows through the pipeline.

---

## 🎯 **Key Features**

* End-to-end real-time data processing
* Unified pipeline built within Microsoft Fabric
* Automated alerting for critical temperature conditions
* Scalable storage with high-speed querying
* Live analytics with real-time dashboards

---

## 🛠️ **Technologies Used**

* **Microsoft Fabric**
* Weather Data Connector
* Eventstream
* Eventhouse
* Activators
* Real-Time Dashboards

---

## 📌 **Future Enhancements**

* Add multi-city weather monitoring
* Implement anomaly detection using Fabric ML models
* Build historical trend dashboards
* Integrate alert notifications with email or Teams

---
