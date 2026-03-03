# Data Stream Visualization Workshop 

## 📌 Project Overview

This project implements a **real-time robot telemetry streaming
simulation** based on the official DataStreamVisualization_Workshop
structure.

It demonstrates:

-   📡 Simulated robot data streaming (CSV → event stream)
-   🗄 Relational database persistence (SQLite)
-   📊 Live dashboard visualization
-   🚨 Rolling anomaly detection with maintenance alerts
-   📈 Business interpretation of predictive maintenance insights

Dataset used: `RMBR4-2_export_test (2).csv`

------------------------------------------------------------------------

## 🧠 Business Context

Manufacturing robots generate high-frequency telemetry. The goal is to:

1.  Detect deviations from normal electrical load behavior.
2.  Persist signals for audit and analytics.
3.  Provide proactive maintenance alerts.
4.  Reduce unplanned downtime.

------------------------------------------------------------------------

## 🏗 Architecture

Stream → Validate → Persist → Visualize → Detect Anomalies → Generate
Alerts

In production, this would integrate with: - Telnet / OPC-UA ingestion -
Postgres / NeonDB - Message queue (Kafka / RabbitMQ) - Advanced anomaly
detection models

------------------------------------------------------------------------

## 📊 Features Implemented

-   Time-ordered streaming simulation
-   OOP StreamingSimulator class
-   Relational DB schema auto-creation
-   Live updating matplotlib dashboard
-   Rolling mean + rolling Z-score anomaly detection
-   Incident grouping logic
-   Maintenance severity classification

------------------------------------------------------------------------

## 🚀 How to Run

1.  Create virtual environment:

    python -m venv venv

2.  Activate environment:

    Windows: venv`\Scripts`{=tex}`\activate`{=tex}

    Mac/Linux: source venv/bin/activate

3.  Install dependencies:

    pip install -r requirements.txt

4.  Launch Jupyter:

    jupyter notebook

5.  Open:

    DataStreamVisualization_workshop.ipynb

------------------------------------------------------------------------

## 📈 Interpretation Guidelines


-   Describe baseline signal behavior.
-   Identify anomalies and incident clusters.
-   Translate anomalies into business actions.
-   Explain how the system shifts maintenance from reactive to
    proactive.

------------------------------------------------------------------------

## 👨‍💻 Author

Abdalla Mohamed