# CanSat Telemetry System

A CanSat telemetry system built on the **ESP32 LoRa V3 (Heltec)** platform. The satellite capsule collects environmental and GPS data, transmits it wirelessly via LoRa to a ground station, and visualizes the telemetry on a local PC dashboard in real time.

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Telemetry Data](#telemetry-data)
- [Ground Station and Dashboard](#ground-station-and-dashboard)
- [Example Data Output](#example-data-output)

---

## Project Overview

A **CanSat** is a simulation of a real satellite packed into the volume of a soft-drink can. This project implements a full telemetry pipeline:

1. **CanSat node** — carried aboard the capsule, samples sensors and transmits data over LoRa.
2. **Ground station node** — a second ESP32 LoRa that receives the radio packets and forwards them to a PC via USB serial.
3. **Dashboard** — a local application running on the PC that parses the serial stream and displays live telemetry.

The goal is to demonstrate reliable wireless sensor data acquisition and visualization under real-flight conditions.

---

## System Architecture

```
┌─────────────────────────────┐          LoRa 915 MHz          ┌─────────────────────────────┐
│         CanSat Node         │ ──────────────────────────────► │      Ground Station Node    │
│   ESP32 LoRa V3 (Heltec)    │                                 │   ESP32 LoRa V3 (Heltec)    │
│                             │                                 │                             │
│  ┌──────────┐ ┌──────────┐  │                                 └──────────────┬──────────────┘
│  │ BME280   │ │  GPS     │  │                                                │ USB Serial
│  │ Temp/Hum/│ │ (UART)   │  │                                                ▼
│  │ Pressure │ │ Lat/Lon  │  │                                 ┌─────────────────────────────┐
│  └──────────┘ └──────────┘  │                                 │          PC Dashboard       │
└─────────────────────────────┘                                 │   Local telemetry display   │
                                                                └─────────────────────────────┘
```

| Layer | Role |
|---|---|
| **CanSat Node** | Reads sensors, builds a telemetry packet, and broadcasts it via LoRa |
| **Ground Station Node** | Listens for LoRa packets and relays them over USB serial to the PC |
| **PC Dashboard** | Reads the serial port, parses packets, and renders live charts and maps |

---

## Hardware Components

### CanSat Node

| Component | Description |
|---|---|
| **ESP32 LoRa V3 (Heltec)** | Main microcontroller with integrated SX1262 LoRa radio and OLED display |
| **BME280** | I²C sensor for temperature, humidity, and atmospheric pressure |
| **GPS Module (e.g., NEO-6M / NEO-M8N)** | UART-based GPS receiver for latitude, longitude, fix status, and satellite count |
| LiPo Battery | Power supply for the CanSat node |

### Ground Station

| Component | Description |
|---|---|
| **ESP32 LoRa V3 (Heltec)** | Receives LoRa packets and forwards them to a PC via USB serial |
| USB Cable | Connects the ground station to the PC |
| PC / Laptop | Runs the local dashboard application |

---

## Telemetry Data

Each telemetry packet contains the following fields:

| Field | Unit | Source |
|---|---|---|
| `temperature` | °C | BME280 |
| `humidity` | % RH | BME280 |
| `pressure` | hPa | BME280 |
| `latitude` | decimal degrees | GPS |
| `longitude` | decimal degrees | GPS |
| `gps_fix` | boolean (0 / 1) | GPS |
| `satellites` | count | GPS |

Packets are transmitted at a configurable interval (default: **1 second**).

---

## Ground Station and Dashboard

### Ground Station Firmware

The ground station ESP32 runs a minimal firmware that:

1. Initializes the LoRa radio with the same frequency and spreading factor as the CanSat node.
2. Listens continuously for incoming packets.
3. On reception, prints the raw packet payload over USB serial (115200 baud) to the connected PC.

### PC Dashboard

The local dashboard application (running on the PC) connects to the serial port exposed by the ground station and:

- **Parses** the comma-separated telemetry string into individual fields.
- **Displays** live-updating charts for temperature, humidity, and pressure.
- **Shows** the current GPS coordinates and fix status.
- **Logs** all received packets to a CSV file for post-flight analysis.

---

## Example Data Output

Raw serial output received by the PC from the ground station:

```
TEMP:24.53,HUM:58.20,PRES:1013.25,LAT:19.432600,LON:-99.133200,FIX:1,SATS:7
TEMP:24.61,HUM:58.15,PRES:1013.22,LAT:19.432605,LON:-99.133198,FIX:1,SATS:7
TEMP:24.58,HUM:58.18,PRES:1013.24,LAT:19.432610,LON:-99.133195,FIX:1,SATS:8
```

### Field Descriptions

| Token | Example Value | Meaning |
|---|---|---|
| `TEMP` | `24.53` | Ambient temperature in °C |
| `HUM` | `58.20` | Relative humidity in % |
| `PRES` | `1013.25` | Atmospheric pressure in hPa |
| `LAT` | `19.432600` | GPS latitude (decimal degrees) |
| `LON` | `-99.133200` | GPS longitude (decimal degrees) |
| `FIX` | `1` | GPS fix acquired (`1` = yes, `0` = no) |
| `SATS` | `7` | Number of GPS satellites in view |