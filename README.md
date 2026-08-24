# Industrial Water Tank Monitoring System

A complete **Industrial IoT (IIoT) monitoring and control system** integrating a Siemens S7-1200 PLC simulation with Node-RED, InfluxDB and Grafana.

## Project Overview

The system simulates and monitors an industrial liquid tank and connects the PLC process layer to a real-time data acquisition, time-series storage and visualization stack.

### System Architecture

```text
┌──────────────────────────────┐
│ Siemens S7-1200 / PLCSIM     │
│ TIA Portal + Ladder Logic    │
└──────────────┬───────────────┘
               │ S7 communication
               ▼
┌──────────────────────────────┐
│ Node-RED                     │
│ Data acquisition + HMI       │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ InfluxDB                     │
│ Time-series data storage     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Grafana                      │
│ Monitoring & visualization   │
└──────────────────────────────┘
```

## Technologies

- Siemens TIA Portal
- Siemens S7-1200
- PLCSIM / PLC simulation
- Ladder Logic
- Node-RED
- Siemens S7 communication
- InfluxDB
- Grafana
- Industrial IoT
- Time-series monitoring

## Process Variables

The system monitors:

| Variable | Description |
|---|---|
| Tank Level | Simulated tank filling level |
| Tank Pressure | Process pressure |
| Tank Temperature | Process temperature |
| Pump Status | Inlet pump state |
| Valve Status | Outlet valve state |
| Cooling Fan | Cooling actuator state |
| Alarm Signals | High/low level, high pressure and high temperature |
| Setpoints | Level, temperature and pressure limits |

## PLC Control

The PLC implementation contains dedicated logic for:

- Simulation timing
- Edge detection
- Tank level simulation
- Pressure simulation
- Temperature simulation
- Control limits
- Pump control
- Outlet valve control
- Cooling fan control
- Alarm detection
- Trend data logging
- PLC heartbeat

### PLC Data Block

![PLC Data Block](images/02_plc_datablock.jpg)

### PLC Ladder Logic

![PLC Ladder Logic](images/03_plc_ladder.jpg)

## Node-RED

Node-RED is used as the communication and integration layer between the PLC, monitoring interface and database.

The public flow contains the tank-monitoring tab and its required configuration. Local PLC addresses are replaced with `YOUR_PLC_IP` so the repository does not expose a machine-specific network configuration.

### Node-RED Flow

![Node-RED Flow](images/04_nodered_flow.jpg)

### Node-RED Dashboard

The dashboard provides process overview, manual controls, setpoints, alarm indicators, trends and system status.

![Node-RED Dashboard](images/05_nodered_dashboard.jpg)

## InfluxDB

InfluxDB is used for time-series storage of tank process measurements.

Typical measurements include:

- Tank level
- Tank pressure
- Tank temperature
- Pump status
- Valve status

![InfluxDB](images/06_influxdb.jpg)

> **Security:** Database usernames, passwords, tokens and local credentials are intentionally excluded from this public repository.

## Grafana

The supplied Grafana dashboard provides:

- Tank filling level
- Tank level gauge
- Tank level trend
- Pump status
- Tank pressure trend
- Valve status
- Tank temperature trend

The dashboard is configured for InfluxDB and can be imported after mapping the datasource to the local InfluxDB instance.

![Grafana Dashboard](images/07_grafana.jpg)

## Setup Overview

### 1. PLC Simulation

Open the Siemens TIA Portal project and start the S7-1200 simulation.

### 2. Node-RED

Import:

```text
node-red/flows_tank_monitoring_public.json
```

Set the PLC endpoint to the IP address used by your local simulation environment.

### 3. InfluxDB

Create/configure the local InfluxDB instance and use your own credentials.

Do not copy credentials into the repository.

### 4. Grafana

Import:

```text
grafana/tank_monitoring_dashboard.json
```

Map the dashboard's InfluxDB datasource to your local datasource.

### 5. Verify

Confirm the data path:

```text
PLC → Node-RED → InfluxDB → Grafana
```

Then verify live tank values and historical trends.

## Repository Structure

```text
industrial-water-tank-monitoring/
│
├── README.md
│
├── images/
│   ├── 01_architecture.png
│   ├── 02_plc_datablock.jpg
│   ├── 03_plc_ladder.jpg
│   ├── 04_nodered_flow.jpg
│   ├── 05_nodered_dashboard.jpg
│   ├── 06_influxdb.jpg
│   └── 07_grafana.jpg
│
├── node-red/
│   └── flows_tank_monitoring_public.json
│
├── grafana/
│   └── tank_monitoring_dashboard.json
│
└── documentation/
```

## Documentation

The full academic report is kept separately because the supplied report contains local setup credentials. A sanitized public documentation copy can be added later if required.

## Engineering Outcome

This project demonstrates the integration of PLC-based process control with an Industrial IoT data pipeline:

**Automation → Data Acquisition → Time-Series Storage → Visualization**

It combines industrial automation, PLC programming, process monitoring, data engineering and visualization in one end-to-end system.

## Author

**Mayank Dinesh Mehta**  
M.Eng. Automation & IT  
TH Köln, Germany
