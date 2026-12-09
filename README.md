ONCONEXUS – Smart Patient Health Monitoring System

Project Overview

ONCONEXUS is a wearable health monitoring system designed for patients after cancer treatment. It monitors five vital health parameters and displays the readings through a dashboard to help track the patient's health condition during recovery.

Technologies and Tools

1. Sensors Used

- MAX30102 – Heart Rate and SpO₂ Monitoring
- BP Cuff with Pressure Sensor – Blood Pressure Measurement
- DS18B20 – Body Temperature Monitoring
- Respiratory Belt Sensor – Respiratory Rate Monitoring

2. Microcontroller

- ESP32 Development Board
- Collects sensor data and transfers readings to the monitoring dashboard.

3. Circuit Design and Simulation Software

- Wokwi – ESP32 Circuit Simulation
- EasyEDA – Circuit Schematic Design

4. Programming Environment

- Arduino IDE
- Embedded C / C++

5. Wireless Communication

- Wi-Fi – Transfers sensor readings to the backend and ONCONEXUS dashboard.
- Bluetooth – Optional mobile connectivity.

Working Principle

1. Sensors collect the patient's vital health data.
2. ESP32 receives and processes the sensor readings.
3. Readings are transmitted through Wi-Fi.
4. The ONCONEXUS dashboard displays all five health parameters.
5. The dashboard provides graphs, reading history and alerts based on configured thresholds.

Key Features

- Heart Rate Monitoring
- SpO₂ Monitoring
- Blood Pressure Measurement
- Body Temperature Monitoring
- Respiratory Rate Monitoring
- Real-Time Health Dashboard
- Patient Reading History
- Health Alerts

Prototype Design

A wearable smart monitoring vest with connected sensors and a compact ESP32 control unit. The BP cuff and finger sensor are separate measurement attachments.

System Workflow

Sensors → ESP32 → Wi-Fi → Backend → ONCONEXUS Dashboard
