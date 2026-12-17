# ColdChain Sentinel

**Autonomous Cold-Chain Risk Intelligence & Incident Response Platform** — *Winter Hacks 2026*

ColdChain Sentinel transforms basic cold-chain temperature monitoring into an intelligent incident detection and response platform for pharmaceutical, vaccine, and food storage environments.

> **Safety Disclaimer:** Operational risk indicators, anomaly classifications, and trend estimates produced by ColdChain Sentinel are decision-support signals only. They do **not** validate or certify pharmaceutical/vaccine safety or regulatory compliance.

---

## Architecture

```text
ESP32 Simulator (Python, independent MQTT device publisher)
       │
       │ MQTT over TLS (X.509 device certs)
       ▼
  AWS IoT Core
       │
       ▼
   IoT Rule
       │
       ▼
   AWS Lambda  (owns telemetry validation, anomaly detection,
       │        sensor health, exposure tracking, and incidents)
       ├──────────────────┐
       ▼                  ▼
   DynamoDB              SNS (critical alerts)
       │
       ▼
    FastAPI    (owns dashboard REST APIs, incident status updates,
       │        analytics queries, and simulator process control)
       ▼
 React + TypeScript Frontend
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **ESP32 Simulator** | Simulates multi-device telemetry and fault scenarios; publishes MQTT messages independently of AWS processing logic |
| **AWS IoT Core + Rule** | Authenticates devices via X.509 certificates and routes MQTT telemetry to Lambda |
| **AWS Lambda** | Owns all telemetry ingestion, validation, anomaly detection, sensor health, exposure analysis, and incident generation |
| **Amazon DynamoDB** | Persists device state, time-series telemetry, storage profiles, and incidents |
| **Amazon SNS** | Delivers critical incident notifications *(P1)* |
| **FastAPI** | Exposes dashboard APIs, incident status transitions, analytics queries, and simulator process control |
| **React + TypeScript** | Industrial monitoring dashboard (Overview, Devices, Incidents, Risk Intelligence, Simulator Control) |

---

## Repository Structure

```text
coldchain-sentinel/
├── lambdas/ingest/        # AWS Lambda telemetry ingestion & intelligence engine
├── backend/app/           # FastAPI dashboard & simulator-control API
├── simulator/             # Independent ESP32 MQTT simulator
├── frontend/              # React + TypeScript + Vite + Tailwind dashboard
├── infrastructure/        # IAM / IoT policy templates & deployment helpers
├── tests/                 # Automated unit & integration tests
├── docs/                  # Architecture diagrams, API/DB docs, demo script
├── .env.example           # Environment template (no real secrets)
├── .gitignore
├── PROJECT_STATUS.md
└── README.md
```

---

## Current Status

Project foundation initialized (Step 1). See [PROJECT_STATUS.md](./PROJECT_STATUS.md) for current milestones, verified components, and next steps.
