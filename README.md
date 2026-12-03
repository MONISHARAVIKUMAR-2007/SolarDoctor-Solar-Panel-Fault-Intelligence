# SolarDoctor – Solar Panel Fault Intelligence

A full-stack starter project for inspecting solar-panel images and monitoring energy-performance anomalies.

## What it does
- Upload a panel image and run an OpenCV-based visual screening pipeline.
- Highlights suspicious regions and produces an annotated image.
- Ingest CSV performance readings (`timestamp,power,voltage,current,irradiance,temperature`).
- Detects unusual power output using a robust rolling-median/MAD baseline, with optional irradiance-normalized analysis.
- React dashboard for image inspections, performance analytics, alerts, and history.
- FastAPI backend with SQLite persistence.

> **Important:** The image pipeline is a heuristic screening aid, not a validated diagnostic model. It can flag visual patterns (cracks/lines, discoloration, hotspots in thermal images, dirt/shading-like regions) but cannot reliably identify or certify a defect. Train and validate a labelled model on representative electroluminescence/thermal/visible images before operational use. Performance anomalies are investigation prompts, not proof of panel failure.

## Requirements
- Python 3.10+
- Node.js 18+
- npm

## Run on Windows (PowerShell)
### 1. Backend
```powershell
cd backend
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
API docs: http://127.0.0.1:8000/docs

### 2. Frontend (new terminal)
```powershell
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

## Run on macOS/Linux
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
In another terminal:
```bash
cd frontend
npm install
npm run dev
```

## CSV format
Required: `timestamp,power`
Optional: `voltage,current,irradiance,temperature`

Example:
```csv
timestamp,power,voltage,current,irradiance,temperature
2026-11-01T09:00:00,1850,230,8.0,720,34
2026-11-01T10:00:00,2100,231,9.1,850,36
2026-11-01T11:00:00,900,229,3.9,900,39
```
Power is interpreted in watts. Keep units consistent within a dataset.

## API
- `GET /api/health`
- `GET /api/summary`
- `GET /api/inspections`
- `POST /api/inspect` – multipart image upload
- `POST /api/performance/analyze` – multipart CSV upload
- `GET /api/alerts`

## Project structure
```text
SolarDoctor/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── vision.py
│   │   └── performance.py
│   ├── uploads/
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── package.json
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── api.js
│       └── styles.css
├── sample_data/
│   └── sample_performance.csv
└── docs/
    └── PROJECT_REPORT.md
```

## Next development steps
1. Collect labelled panel images from multiple cameras, lighting conditions, and panel technologies.
2. Label defect classes with domain experts (crack, hotspot, delamination, soiling, shading, normal).
3. Train/validate a classifier or detector with a leakage-safe train/validation/test split.
4. Add device/site authentication, role-based access, audit logs, and secure object storage before deployment.
5. Calibrate anomaly thresholds against inverter specifications and seasonal/irradiance conditions.
