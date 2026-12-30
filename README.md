# SafeSight Hector

**A real-time public safety and crowd-monitoring platform.**

SafeSight Hector is a team-built platform for monitoring crowd conditions, managing incidents, and coordinating emergency response. It brings together geospatial visualization, real-time telemetry, and AI-assisted analysis in a single dashboard.

> **Development status:** This project is under active development. The repository includes a demonstration simulator and synthetic crowd data. It has not been presented here as a production-validated emergency system.

## Features

- **Live crowd monitoring:** View zone headcounts and density status updates.
- **Interactive maps:** Explore zones, geofences, and density overlays using Leaflet and GeoJSON.
- **Incident management:** Report, verify, dismiss, and track incidents.
- **SOS reporting:** Submit visitor distress reports and manage response status.
- **Crowd forecasting:** Explore short-term crowd forecasts using Prophet.
- **Anomaly detection:** Identify potential crowd-risk patterns using Isolation Forest and flow-velocity checks.
- **Weather and hazard information:** View weather conditions and rule-based hazard assessments.
- **Multilingual alerts:** Translate emergency text alerts using MyMemory.
- **Transport information:** Display parking occupancy and shuttle schedules.
- **Demo simulator:** Generate crowd updates for testing and demonstrations.

## Architecture

```text
Frontend (Next.js)
    |
    | REST API / Socket.IO
    v
Backend (NestJS)
    |-- PostgreSQL + PostGIS
    |-- Redis
    |-- FastAPI AI/ML service
            |-- Prophet forecasting
            |-- Isolation Forest anomaly detection
            |-- Weather and hazard assessment
            |-- Text translation
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js, TypeScript, Leaflet |
| Backend | NestJS, TypeScript, Socket.IO |
| AI/ML | Python, FastAPI, Prophet, Isolation Forest |
| Database | PostgreSQL, PostGIS |
| Cache | Redis |
| Infrastructure | Docker Compose |

## Getting started

### Prerequisites

- Git
- Node.js and npm
- Docker with Docker Compose
- Python and Uvicorn if running the AI/ML service outside Docker

### Clone the repository

```bash
git clone https://github.com/Akshat1948/Safe_Sight_Hector.git
cd Safe_Sight_Hector
```

### Start the development environment

On macOS, Linux, or Windows using WSL:

```bash
chmod +x start.sh stop.sh
./start.sh
```

The startup script installs missing frontend and backend npm dependencies, checks the database, and starts the application services. AI/ML startup depends on the available Python environment.

To stop the application processes:

```bash
./stop.sh
```

The startup script may terminate processes already using ports 3000, 3001, or 8000. Check those ports before running it. The stop script stops application processes; it does not remove Docker volumes or explicitly stop Docker containers.

## Local services

| Service | Address |
| --- | --- |
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:3001/api |
| Swagger documentation | http://localhost:3001/api/docs |
| WebSocket gateway | ws://localhost:3001 |
| AI/ML API | http://localhost:8000/ml |

## Repository structure

```text
Safe_Sight_Hector/
├── ai-ml/                 # AI/ML service
├── backend/               # Backend API and WebSocket gateway
├── docs/                  # Project documentation
├── frontend/              # Web application
├── image/                 # Image assets
├── docker-compose.yml     # PostgreSQL, Redis and AI/ML services
├── start.sh               # Development startup
├── stop.sh                # Development shutdown
├── test-api.sh            # API testing script
└── STATUS.md              # Project status and team updates
```

## Development and testing

- Review [STATUS.md](STATUS.md) for implementation details and team updates.
- Use the Swagger documentation to explore backend endpoints.
- Use the demo simulator to test crowd-density updates and dashboard behavior.
- Test AI predictions and emergency workflows before relying on their outputs.

## Limitations and responsible use

SafeSight Hector is a development project, not a certified emergency-response system. AI forecasts, anomaly scores, and translated alerts can be inaccurate. Demonstration data should not be treated as live field measurements.

Before real-world deployment, conduct independent testing, validate alert delivery, establish human review procedures, and assess applicable privacy, accessibility, and data-protection requirements. Do not rely on the platform as the sole means of emergency detection or communication.

## Contributing

Contributions are welcome. If you find a bug or have a feature suggestion, open an issue describing the problem, expected behavior, and reproduction steps.

For code changes, open a pull request with a clear description and relevant testing details.

## License

A license has not been specified in this README. Public repository visibility alone does not grant open-source usage rights. Maintainers should choose and publish an appropriate license before describing the project as open source.

## Team

Built collaboratively by Team Blueprint. See [STATUS.md](STATUS.md) for documented contributions and project history.
