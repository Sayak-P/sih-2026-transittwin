# 🚍 TransitTwin — Real-Time Transit Digital Twin & Command Center

### Intelligent Public Transport Monitoring, Disruption Simulation & Decision Support

TransitTwin is a real-time public transportation decision-intelligence platform that creates a **digital twin of an urban transit network** to monitor transportation conditions, identify disruptions, simulate their potential impact and recommend optimized operational interventions.

Instead of simply displaying vehicle locations or reporting traffic conditions, TransitTwin provides a simulation-driven decision-support environment where transport operators can understand network disruptions, evaluate alternative responses and make informed operational decisions before implementing them.

The platform combines geospatial intelligence, real-time data streaming, predictive analytics, graph-based network modeling and optimization techniques to improve public transportation reliability, accessibility and operational efficiency.

---

## 🎯 Problem Statement

Urban public transportation networks are highly interconnected. A disruption at one location can affect multiple routes, vehicles, stops and passengers across the network.

Traditional transport monitoring systems primarily focus on tracking vehicles and displaying traffic conditions. However, they often lack an integrated environment for:

- Understanding the wider impact of transportation disruptions.
- Evaluating how incidents affect connected routes and transit services.
- Comparing alternative intervention strategies before implementation.
- Optimizing operational decisions based on safety, delays and network conditions.
- Maintaining a clear distinction between actual data and simulated information.

TransitTwin addresses these challenges through a unified digital-twin architecture that connects real-world transportation information with network simulation and decision intelligence.

---

## 💡 Proposed Solution

TransitTwin models a public transportation network as a continuously updated digital environment.

The platform integrates real-time traffic information and incident data with a simulated vehicle fleet to create a comprehensive operational view of the network.

When a disruption occurs, the system allows operators to:

1. Identify the disruption on an interactive geospatial map.
2. Analyze its impact on the surrounding transportation network.
3. Simulate the disruption and visualize its potential consequences.
4. Generate alternative operational interventions.
5. Compare candidate interventions using different optimization priorities.
6. Review and approve an intervention before it affects the operational state.

The platform follows a **Human-in-the-Loop decision-making approach**, ensuring that automated systems assist operators rather than independently executing critical transportation decisions.

---

## ✨ Key Features

### 1. Real-Time Transit Command Center

A centralized operational dashboard that provides a unified view of the transportation network.

- Interactive geospatial visualization using MapLibre.
- Monitoring of transportation conditions and network incidents.
- Real-time vehicle telemetry streaming.
- Live operational state updates.
- Visualization of traffic conditions and transportation disruptions.

### 2. Digital Twin Network Modeling

A geospatial representation of the public transportation network that connects transportation infrastructure and operational information.

- Geospatial network representation using PostgreSQL and PostGIS.
- Modeling of connected transportation infrastructure.
- Network-level disruption analysis.
- Dynamic updates through real-time data streams.
- Visualization of affected network regions.

### 3. Traffic and Incident Intelligence

Integration of external traffic information to improve the visibility of transportation disruptions.

- TomTom traffic data integration.
- TomTom traffic incident integration.
- Identification and visualization of real-world traffic incidents.
- Traffic condition monitoring.
- Data freshness tracking.

### 4. Disruption Simulation

TransitTwin allows operators to simulate transportation disruptions and understand their potential impact before taking action.

- Select incidents directly from the map.
- Trigger disruption simulations.
- Analyze the potential blast radius of an incident.
- Evaluate the consequences of network disruptions.
- Examine possible operational responses.

### 5. Pre-Action Simulation Sandbox

One of the central components of TransitTwin is its Pre-Action Sandbox.

It provides an isolated environment for evaluating possible interventions without immediately modifying the live operational state.

- Generate candidate intervention strategies.
- Evaluate alternatives using Safety and Delay profiles.
- Compare potential intervention outcomes.
- Review recommendations before execution.
- Preserve the original operational state during simulation.

### 6. Intelligent Intervention Optimization

The system evaluates alternative operational interventions to help operators identify suitable responses to transportation disruptions.

The decision-support workflow considers operational priorities such as:

- Passenger and network safety.
- Service delays.
- Transportation network continuity.
- Operational consequences of different interventions.

Candidate interventions are presented for operator review rather than being automatically dispatched.

### 7. Human-in-the-Loop Control

TransitTwin follows a human-supervised operational architecture.

- Automated systems generate recommendations.
- Operators review candidate interventions.
- Approval is required before dispatch.
- Live operational state changes only after authorization.

This approach provides greater transparency, accountability and control over critical transportation decisions.

---

## 🏗️ System Architecture

TransitTwin follows a **Modular Monolith Architecture**, with separate functional modules organized around the backend, frontend, prediction, optimization and simulation components.

### High-Level Architecture

```text
           EXTERNAL DATA SOURCES
                    |
          +---------+---------+
          |                   |
     TomTom Traffic      TomTom Incidents
          |                   |
          +---------+---------+
                    |
             DATA INGESTION
                    |
          +---------v---------+
          |   DJANGO BACKEND  |
          |                   |
          | Network Modeling |
          | Incident Handling|
          | Live State       |
          | Decision Engine  |
          +---------+---------+
                    |
          +---------v---------+
          |  POSTGRESQL       |
          |  + POSTGIS        |
          +------------------+
                    |
             REDIS / CHANNELS
                    |
              WEBSOCKET
                    |
          +---------v---------+
          |  REACT FRONTEND   |
          |                   |
          | Command Center   |
          | Interactive Map  |
          | Live Visualization|
          | Operator Controls|
          +------------------+
                    |
          +---------v---------+
          | PRE-ACTION SANDBOX|
          |                   |
          | Simulation       |
          | Optimization     |
          | Candidate Review |
          +------------------+
                    |
             OPERATOR APPROVAL
                    |
             APPROVE & DISPATCH
```

### Architecture Components

**Backend Layer**

Django and Django REST Framework manage the core application logic, API endpoints, transportation data and operational workflows.

**Geospatial Database Layer**

PostgreSQL with PostGIS provides geospatial data storage and spatial operations for transportation network modeling.

**Real-Time Communication Layer**

Django Channels and Redis support asynchronous communication and real-time state updates through WebSockets.

**Frontend Layer**

React and TypeScript provide the interactive command center, while MapLibre handles geospatial visualization.

**Simulation and Decision Layer**

The prediction, optimization and simulation modules support disruption analysis, intervention evaluation and decision-making workflows.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI Framework | Tailwind CSS, shadcn/ui |
| Mapping | MapLibre |
| Backend | Python, Django, Django REST Framework |
| ASGI Server | Daphne |
| Database | PostgreSQL |
| Geospatial Database | PostGIS |
| Real-Time Communication | Django Channels, WebSockets |
| Messaging / Cache | Redis |
| Network Analysis | NetworkX |
| Optimization | OR-Tools |
| Data Processing | NumPy, Pandas |
| External Data | TomTom APIs |
| Infrastructure | Docker, Docker Compose |

---

## 🔄 Operational Workflow

The primary operational workflow of TransitTwin is designed around the following sequence:

**Step 1 — Network Initialization**

The transportation network is initialized with geospatial infrastructure and operational data.

**Step 2 — Data Ingestion**

Traffic conditions and incident information are obtained through external data integrations.

**Step 3 — Live State Synchronization**

The backend processes incoming updates and distributes relevant state changes to the frontend through WebSocket communication.

**Step 4 — Disruption Identification**

Operators identify transportation incidents through the interactive command center.

**Step 5 — Impact Simulation**

The selected disruption is simulated to visualize its potential impact on the transportation network.

**Step 6 — Intervention Generation**

The Pre-Action Sandbox generates candidate interventions according to operational priorities.

**Step 7 — Evaluation and Approval**

Operators compare the alternatives and select an appropriate intervention.

**Step 8 — Dispatch**

The selected intervention is approved and dispatched, allowing the operational state to be updated through the human-supervised workflow.

---

## 🔐 Data Integrity and Safety Architecture

TransitTwin incorporates explicit data provenance and operational safety mechanisms.

### Data Provenance

Every data point is associated with its source:

- `REAL` — Information obtained from real external data sources.
- `SIMULATION` — Information generated through simulated processes.

This distinction prevents simulated information from being mistaken for actual transportation telemetry.

### Three Operational Modes

TransitTwin supports three operating modes through the `TRANSIT_TWIN_MODE` configuration.

| Mode | Description |
|---|---|
| SIMULATION | Fully simulated environment for development and testing. |
| HYBRID | Combines real TomTom traffic and incident data with explicitly labeled simulated vehicle telemetry. |
| LIVE | Designed for production operation, blocking simulation telemetry and mock fallbacks. |

### Data Freshness

The system incorporates freshness rules to prevent outdated information from being treated as current.

- Traffic information fades after 5 minutes.
- Vehicle records are removed after 15 minutes.

### Human-in-the-Loop Safety

The decision engine can recommend interventions, but operator approval is mandatory before modifying the live operational state.

---

## 📂 Repository Structure

```text
sih-2026-transittwin/
│
├── backend/              # Django backend and API services
│
├── frontend/             # React + TypeScript application
│
├── data/                 # Project data and related resources
│
├── prediction/           # Prediction-related components
│
├── optimization/         # Optimization components
│
├── simulation/           # Simulation components
│
├── docs/                 # Project documentation
│
├── demo-freeze/          # Demo-related resources
│
├── .env.example          # Example environment configuration
├── PROJECT_RULES.md      # Project development guidelines
├── docker-compose.yml    # Container orchestration
├── render-build.sh       # Render build script
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker and Docker Compose
- PostgreSQL/PostGIS support
- Redis
- OSGeo4W/GDAL on Windows for Django GIS dependencies

### 1. Clone the Repository

```bash
git clone https://github.com/Sayak-P/sih-2026-transittwin.git

cd sih-2026-transittwin
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Configure the required environment variables and API credentials.

For the SIH demonstration environment:

```env
TRANSIT_TWIN_MODE=HYBRID
```

Never commit API keys or sensitive credentials.

### 3. Start Database and Redis

```bash
docker-compose up -d
```

### 4. Set Up Backend

```bash
cd backend

python -m venv venv
```

Activate the virtual environment.

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run database migrations:

```bash
python manage.py migrate
```

Initialize the demonstration network:

```bash
python manage.py seed_demo_network
```

Start the ASGI server:

```bash
daphne -b 0.0.0.0 -p 8000 config.asgi:application
```

### 5. Set Up Frontend

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

The frontend development server will be available at:

```text
http://localhost:5173
```

### 6. Start Real-Time Data Feeds

Run these commands in separate terminals with the backend virtual environment activated.

**TomTom Traffic Poller**

```bash
python manage.py poll_tomtom_traffic
```

**TomTom Incident Poller**

```bash
python manage.py poll_tomtom_incidents
```

**Vehicle Telemetry Simulator**

```bash
python manage.py run_telemetry_simulator --ticks 1000 --delay 1.0
```

---

## 🎬 Demonstration Workflow

The recommended demonstration sequence is:

1. Launch TransitTwin in HYBRID mode.
2. Open the TransitTwin Command Center.
3. Explain the distinction between real traffic/incident data and simulated fleet telemetry.
4. Select a real TomTom incident from the interactive map.
5. Trigger the disruption simulation.
6. Demonstrate the resulting network impact.
7. Open the Pre-Action Sandbox.
8. Generate intervention candidates using Safety or Delay profiles.
9. Compare the proposed alternatives.
10. Approve and dispatch an intervention.
11. Explain how Human-in-the-Loop control protects the live operational state.

---

## ⚠️ Current Limitations

TransitTwin is an evolving project, and some integrations have external dependencies.

- **CRUT Integration:** The CRUT B2B live telemetry integration is structurally prepared but currently offline due to unavailable official credentials and API documentation.
- **Overpass API Dependency:** Initial demo network initialization depends on the public Overpass API, which may return HTTP 406 rate-limit errors.
- **Distributed Caching:** The current LiveStateEngine uses FileBasedCache, which is suitable for a single-machine demonstration. A distributed deployment requires dedicated Redis-backed caching infrastructure.

The HYBRID mode provides a practical demonstration environment while maintaining clear separation between real and simulated data.

---

## 🔮 Future Scope

Potential future development directions include:

- Integration with official public transportation vehicle telemetry.
- Expansion of passenger crowd-flow analysis.
- More advanced disruption forecasting.
- Improved multi-route and fleet-level optimization.
- Enhanced passenger accessibility analysis.
- Distributed real-time infrastructure for large-scale deployments.
- Integration with additional urban mobility and traffic data providers.

---

## 🌍 Project Vision

TransitTwin aims to move public transportation management beyond conventional vehicle tracking and static monitoring dashboards.

By combining digital-twin modeling, geospatial intelligence, real-time data, simulation and human-supervised optimization, the platform provides a foundation for more responsive, transparent and resilient public transportation operations.

**Monitor the network. Simulate the impact. Evaluate the alternatives. Make better decisions.**

---

## 👨‍💻 Project Information

**Project:** TransitTwin — Real-Time Transit Digital Twin & Command Center

**Domain:** Smart Mobility / Intelligent Transportation Systems

**Repository:** https://github.com/Sayak-P/sih-2026-transittwin

**Developed for:** Smart India Hackathon 2026

