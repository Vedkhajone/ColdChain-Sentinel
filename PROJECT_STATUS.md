# ColdChain Sentinel — Project Status

**Event:** Winter Hacks 2026 (Dec 17 – Dec 20, 2026)  
**Current Stage:** Step 1 — Project Foundation & Environment Setup

---

## Architecture Decisions Locked
1. **Lambda owns telemetry processing** (validation, anomaly detection, sensor health, thermal exposure, incident generation). FastAPI must not duplicate processing logic.
2. **FastAPI owns application interaction** (device/telemetry/incident/analytics queries, incident status updates, simulator process control).
3. **Simulator is independent** (publishes MQTT messages like physical ESP32 hardware).
4. **MVP deployment:** React, FastAPI, and Simulator run locally; AWS IoT Core, Lambda, DynamoDB, and SNS run on actual AWS services.

---

## First Cloud Milestone Target
`Simulated ESP32 -> AWS IoT Core -> IoT Rule -> AWS Lambda -> DynamoDB`

---

## Completed Features
- [x] Architecture review and simplification approved
- [x] Root project foundation created (`.gitignore`, `.env.example`, `README.md`, `PROJECT_STATUS.md`)
- [x] Skeleton directory structure created

## In Progress
- [ ] **Step 1 Verification:** Confirm standard Windows Python 3.12 executable, create `.venv`, initialize Git repository

## Pending Features
### P0 (Mandatory MVP)
- [ ] AWS Budget alert, least-privilege IAM roles, and DynamoDB tables
- [ ] AWS IoT Core thing/certs/policy/rule + minimal `ingest` Lambda
- [ ] Minimal ESP32 MQTT simulator publishing to AWS IoT Core → Lambda → DynamoDB
- [ ] Core anomaly detection & incident generation in Lambda
- [ ] FastAPI backend (queries + incident updates + simulator process control)
- [ ] React + TypeScript monitoring dashboard + Simulator Control Panel

### P1 (Competitive Features)
- [ ] Sensor health intelligence & fault separation
- [ ] Thermal exposure history & recovery tracking
- [ ] Full incident lifecycle (`OPEN -> ACKNOWLEDGED -> INVESTIGATING -> RESOLVED`)
- [ ] Amazon SNS critical email alerts

### P2 (Advanced Features)
- [ ] Predictive threshold-crossing ETA with confidence/uncertainty
- [ ] Optional LLM evidence summary (strictly non-blocking)
- [ ] Submission docs, diagrams, screenshots, and 3-minute demo script

---

## Known Environment Notes / Bugs
- On initial workspace check, `python` resolved to the `WindowsApps` Store alias (Python 3.13) and `C:\msys64\ucrt64\bin\python.exe` (Python 3.12.11 without `pip` installed). A standard Windows Python 3.12 installation (`python.org` / `winget`) is recommended before installing AWS SDK and FastAPI wheels.
- `aws` CLI is not yet on `PATH` (needed starting in Step 2).

---

## Next Recommended Task
Complete Step 1 checkpoint (verify Python 3.12, `.venv`, and `git init`), then proceed to **Step 2: AWS Account Safety (Budgets), IAM, and DynamoDB Tables**.
