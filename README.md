<div align="center">

# 🛰️ OrbitGuard — Next-Generation Space Safety & Situational Awareness Platform

### *Autonomous Collision Avoidance, Orbital Decay Prediction, Cislunar Astrodynamics & Air-Gapped AI Operations*

[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688.svg?style=flat&logo=FastAPI&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19.2+-61DAFB.svg?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![CesiumJS](https://img.shields.io/badge/CesiumJS-1.144+-689F38.svg?style=flat&logo=cesium&logoColor=white)](https://cesium.com/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-v4.3-38B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![PostGIS](https://img.shields.io/badge/PostGIS-15--3.3-336791.svg?style=flat&logo=postgresql&logoColor=white)](https://postgis.net/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB.svg?style=flat&logo=python&logoColor=white)](https://python.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0+-3178C6.svg?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Llama_3.2-000000.svg?style=flat&logo=ollama&logoColor=white)](https://ollama.ai/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

**OrbitGuard** is an industrial-grade, end-to-end Space Situational Awareness (SSA), Space Traffic Management (STM), and Orbital Safety platform. Built for satellite operators, defense agencies, and regulatory bodies, OrbitGuard combines high-precision astrodynamics physics engines with autonomous multi-agent AI swarms and GPU-accelerated 3D WebGL visualizations to protect critical space assets, prevent Kessler syndrome cascades, and automate regulatory compliance filings.

[Key Features](#-key-features--capabilities) • [System Architecture](#-system-architecture) • [Tech Stack](#-complete-technology-stack) • [Physics & Astrodynamics](#-physics--mathematical-specifications) • [API Reference](#-comprehensive-api-reference) • [Future Additions](#-future-additions--roadmap) • [Setup & Deployment](#-setup--execution-guide)

</div>

---

## 📑 Table of Contents

1. [Executive Overview & Problem Solved](#-executive-overview--problem-solved)
2. [Complete Technology Stack](#-complete-technology-stack)
3. [System Architecture & Data Pipeline](#-system-architecture--data-pipeline)
4. [Key Features & Capabilities](#-key-features--capabilities)
   - [1. 3D Live Orbit Globe & Telemetry Console](#1-3d-live-orbit-globe--telemetry-console-cesiumjs-webgl)
   - [2. Conjunction Avoidance Hub & 2D B-Plane Encounter Plotter](#2-conjunction-avoidance-hub--2d-b-plane-encounter-plotter)
   - [3. Indian Space Assets Defense Hub (IS4OM / IN-SPACe)](#3-indian-space-assets-defense-hub-is4om--in-space-protection)
   - [4. Atmospheric Decay & Reentry Risk Console](#4-atmospheric-decay--reentry-risk-console)
   - [5. Aditya-L1 Space Weather & CME Propagator](#5-aditya-l1-space-weather--cme-propagator)
   - [6. Autonomous 6-Agent AI Swarm Orchestrator](#6-autonomous-6-agent-ai-swarm-orchestrator)
   - [7. Regulatory Compliance & IN-SPACe Filing Engine](#7-regulatory-compliance--in-space-filing-engine)
   - [8. Air-Gapped RAG AI Copilot Console](#8-air-gapped-rag-ai-copilot-console)
   - [9. Lunar Safety Hub & Chandrayaan Polar Rover Pathfinder](#9-lunar-safety-hub--chandrayaan-polar-rover-pathfinder)
   - [10. Collaborative Maneuver Negotiation Portal](#10-collaborative-maneuver-negotiation-portal)
   - [11. 5-Year Deorbit Compliance Audit Engine](#11-5-year-deorbit-compliance-audit-engine)
   - [12. Ground Observation Covariance Refinement Engine](#12-ground-observation-covariance-refinement-engine)
   - [13. Interactive Satellite Catalog & TLE Inspector](#13-interactive-satellite-catalog--tle-inspector)
5. [Physics & Mathematical Specifications](#-physics--mathematical-specifications)
   - [Coordinate Frame Transformations (TEME $\to$ ECEF $\to$ ECI)](#1-coordinate-frame-transformations-teme-%E2%86%92-ecef)
   - [Foster-Elrod / Chan Analytical $P_c$ Formulation](#2-b-plane-covariance-projection--chan--foster-elrod-p_c)
   - [Numerical Orbital Decay & NRLMSISE-00 Atmospheric Drag](#3-numerical-orbital-decay--nrlmsise-00-atmospheric-drag)
   - [Monte Carlo Reentry Dispersion Analysis](#4-monte-carlo-reentry-dispersion-analysis)
   - [Clohessy-Wiltshire (Hill-Euler) Relative Motion](#5-clohessy-wiltshire-cw-relative-motion-equations)
   - [Circular Restricted 3-Body Problem (CR3BP) Propagator](#6-circular-restricted-3-body-problem-cr3bp-cislunar-propagator)
   - [Bayesian Orbit Determination Covariance Refinement](#7-bayesian-orbit-determination-covariance-refinement)
   - [Polar Stereographic A* Lunar Surface Pathfinding](#8-polar-stereographic-a-lunar-surface-pathfinding)
6. [Database Schema & PostGIS Spatial ERD](#-database-schema--spatial-erd)
7. [Comprehensive API Reference](#-comprehensive-api-reference)
8. [Future Additions & Roadmap](#-future-additions--roadmap)
9. [Setup & Execution Guide](#-setup--execution-guide)
   - [Option A: Containerized Docker Deployment](#option-a-production-grade-containerized-deployment-docker-compose)
   - [Option B: Local Development Setup](#option-b-local-development-setup-windows--macos--linux)
   - [Option C: Automated PowerShell Setup](#option-c-automated-powershell-one-click-installer-windows)
10. [Testing, Verification & Production Diagnostics](#-testing--production-verification)
11. [Project Directory Structure](#-project-directory-structure)
12. [Compliance, Standards & Competitor Advantage Matrix](#-compliance-standards--competitor-advantage-matrix)
13. [License & Acknowledgments](#-license--acknowledgments)

---

## 🌌 Executive Overview & Problem Solved

With over **35,000 trackable objects** and hundreds of thousands of untrackable debris fragments orbiting Earth at speeds up to **7.8 km/s**, low Earth orbit (LEO) is reaching a critical inflection point. The exponential growth of commercial megaconstellations increases conjunction frequency exponentially, turning orbital collision avoidance into a high-stakes, time-critical operational challenge.

```
Traditional Space Operations Gaps            OrbitGuard Solution
┌──────────────────────────────────────┐     ┌────────────────────────────────────────────────────────┐
│ ❌ O(N²) quadratic screening lags    │ ──> │ ✅ O(N log N) Spatial KD-Tree epoch slicing (<2s scan) │
│ ❌ Slow numerical Pc integration     │ ──> │ ✅ Instant Foster-Elrod analytical B-plane (<0.1ms)   │
│ ❌ Fragmented manual filings         │ ──> │ ✅ Autonomous 6-Agent AI Swarm & ReportLab PDF filings │
│ ❌ Cloud data leaks of secret orbits │ ──> │ ✅ 100% Air-gapped local Llama 3.2 RAG Copilot        │
│ ❌ Single-point reentry predictions  │ ──> │ ✅ 100-run Monte Carlo 3σ Leaflet dispersion corridors │
│ ❌ Uncoordinated unilateral burns    │ ──> │ ✅ Multilateral CW maneuver negotiation portal         │
│ ❌ Ignoring space weather drag surges│ ──> │ ✅ Aditya-L1 CME speed & thermospheric drag scaling    │
└──────────────────────────────────────┘     └────────────────────────────────────────────────────────┘
```

**OrbitGuard** resolves these operational bottlenecks through a unified, high-performance platform capable of real-time trajectory screening, physics-accurate collision probability modeling, automated regulatory reporting, and cislunar exploration support.

---

## 🛠️ Complete Technology Stack

### Backend & Core Physics Engine
* **Runtime & Framework**: Python 3.12, [FastAPI](https://fastapi.tiangolo.com/) (Asynchronous REST API & WebSockets), Uvicorn ASGI server.
* **Astrodynamics & Numerics**:
  * `sgp4` (v2.23+): High-precision analytical orbit propagation from Two-Line Element (TLE) ephemerides.
  * `skyfield`: High-precision planetary ephemeris, coordinate frame conversions, and sidereal time calculations.
  * `scipy.spatial` (`cKDTree`, `ConvexHull`): Sub-second $O(N \log N)$ 3D spatial partitioning and reentry footprint generation.
  * `scipy.special` (`ive`, modified Bessel functions): Converging Rician series evaluation for Foster-Elrod collision probabilities.
  * `scipy.optimize` (`minimize_scalar`): Millisecond-accuracy Time of Closest Approach (TCA) minimization.
  * `numpy`: Vectorized Runge-Kutta 4th Order (RK4) numerical integrators and matrix transformations.
  * `nrlmsise00`: High-fidelity empirical atmospheric density model ($0\text{--}1000\text{ km}$).
  * `shapely.geometry` (`Polygon`, `MultiPolygon`): Geometric spatial operations and convex hull formatting.
* **Database & Persistence**:
  * [PostgreSQL 15](https://www.postgresql.org/) + [PostGIS 3.3](https://postgis.net/) (Production spatial database).
  * [SQLite](https://sqlite.org/) + `aiosqlite` (Zero-config local development and testing mode).
  * [SQLAlchemy 2.0](https://www.sqlalchemy.org/) (Async ORM) & [GeoAlchemy2](https://geoalchemy-2.readthedocs.io/) (Spatial PostGIS binding).
* **AI & Document Generation**:
  * [Ollama](https://ollama.ai/) + **Llama-3.2**: Air-gapped, local Retrieval-Augmented Generation (RAG) copilot and justification authoring.
  * [ReportLab Platypus](https://www.reportlab.com/): Programmatic generation of certified PDF regulatory compliance reports.
* **Telemetry & Standards**: CCSDS Orbit Parameter Message (OPM) v2.0 Key-Value Notation (KVN) generator.

### Frontend Dashboard
* **Core Framework**: [React 19](https://react.dev/), [TypeScript 6.0](https://www.typescriptlang.org/), [Vite 8](https://vitejs.dev/).
* **3D Astrodynamics Engine**: [CesiumJS 1.144](https://cesium.com/), [Resium 1.25](https://resium.reearth.io/), `vite-plugin-cesium`.
* **2D Mapping & GIS**: [Leaflet 1.9](https://leafletjs.com/), [React-Leaflet 5.0](https://react-leaflet.js.org/).
* **Visual Analytics & Charting**: [Recharts 3.10](https://recharts.org/) (Real-time telemetry, geomagnetic storm correlation, solar flux curves).
* **UI & Aesthetics**: [Tailwind CSS v4.3](https://tailwindcss.com/), [Lucide React](https://lucide.dev/), [GSAP 3.15](https://greensock.com/gsap/) (Micro-animations and HUD interactions), custom Glassmorphism theme.
* **Networking**: [Axios](https://axios-http.com/), native browser WebSockets.

### Containerization & Deployment
* **Container Orchestration**: Docker, Docker Compose (Multi-stage container builds with Alpine PostGIS, Python Uvicorn backend, and Nginx reverse proxy).

---

## 🏛️ System Architecture & Data Pipeline

```mermaid
flowchart TB
    subgraph External_Data["🛰️ Ingestion Layer"]
        CT["CelesTrak GP API\n(Live 3-Line TLEs)"] --> Cache["active_tle_cache.txt"]
        NOAA["NOAA SWPC /\nAditya-L1 Telemetry"] --> SolCache["solar_weather_cache.json"]
    end

    subgraph Astrodynamics_Core["🧮 Physics & Astrodynamics Engine (Python)"]
        Cache --> SGP4["SGP4 Propagator\n(TEME Coordinates)"]
        SGP4 --> CoordTrans["TEME -> ECEF -> ECI\nFrame Rotation Matrix"]
        CoordTrans --> KDTree["Spatial KD-Tree\n3D Screening (10 km Sphere)"]
        KDTree --> MinTCA["minimize_scalar\nSub-ms TCA Solver"]
        MinTCA --> FosterElrod["Chan / Foster-Elrod Solver\n2D B-Plane Covariance Projection"]
        
        SolCache --> DragEngine["NRLMSISE-00 Atmospheric Model\n(F10.7 & Ap Density Scaling)"]
        DragEngine --> RK4["Runge-Kutta 4th Order\nOblate J2 + Co-rotating Drag Integrator"]
        RK4 --> MonteCarlo["100-Run Monte Carlo Engine\n(Cd, Density & Vector Perturbations)"]
        MonteCarlo --> ConvexHull["Shapely Convex Hull\nReentry Footprint Polygons"]
    end

    subgraph Backend_Services["⚡ FastAPI Asynchronous Services (Port 8000)"]
        FosterElrod --> ConjRouter["/api/conjunctions\n(Event Streams & Threat Badges)"]
        ConvexHull --> ReentryRouter["/api/reentry\n(GeoJSON Corridors & Casualty Risk)"]
        SolCache --> SolarRouter["/api/solar\n(Aditya-L1 Flares & CME AU Transit)"]
        
        subgraph Swarm["🤖 Autonomous AI Swarm Orchestrator"]
            WSSwarm["/api/ws/swarm/run (WebSocket)"]
            Agent1["1. Data Ingestion Agent"] --> Agent2["2. Screening Agent"]
            Agent2 --> Agent3["3. Collision Math Agent"]
            Agent3 --> Agent4["4. Reentry Prediction Agent"]
            Agent4 --> Agent5["5. Maneuver Planning Agent"]
            Agent5 --> Agent6["6. Compliance Legal Agent"]
        end

        subgraph Local_AI["🔒 Air-Gapped Intelligence"]
            Ollama["Local Ollama Service\n(Llama-3.2 Model)"]
            RAG["RAG Database Context Builder\n(Satellites, Events, Weather)"]
            Ollama <--> RAG
            RAG --> CopilotRouter["/api/copilot/chat"]
            Agent6 --> Ollama
            Agent6 --> PDFGen["ReportLab PDF Compiler"]
            PDFGen --> CompRouter["/api/compliance\n(IN-SPACe Filing Vault)"]
        end
    end

    subgraph Database_Layer["🗄️ Spatial & Relational Persistence"]
        DB[(PostGIS / PostgreSQL 15\nor SQLite fallback)]
        ConjRouter <--> DB
        ReentryRouter <--> DB
        CompRouter <--> DB
    end

    subgraph Frontend_UI["💻 React 19 + CesiumJS Dashboard (Port 5173 / 80)"]
        ConjRouter --> ConjPage["🚨 Conjunction Avoidance Hub\n(Interactive 2D B-Plane & Thruster Sliders)"]
        ReentryRouter --> ReentryPage["☄️ Decay & Reentry Console\n(Leaflet 3σ Dispersion Footprint)"]
        SolarRouter --> SolarPage["☀️ Aditya-L1 Solar Weather\n(Real-time SoLEXS/HEL1OS Flux & CME Bar)"]
        WSSwarm --> SwarmPage["🤖 AI Agent Swarm Live Node Graph"]
        CopilotRouter --> CopilotPage["💬 Air-Gapped Operations Copilot"]
        CompRouter --> CompPage["🏛️ IN-SPACe Regulatory Hub"]
        CoordTrans --> GlobePage["🌍 3D Orbit Cesium Globe\n(CZML Trajectories, Sensor Cones, RIC Burns)"]
        DB --> LunarPage["🌙 Chandrayaan Lunar South Pole Hub\n(A* Rover Pathfinding & CR3BP 3-Body Sim)"]
        DB --> CatalogPage["📜 Satellite Catalog & TLE Inspector\n(Freshness Scores & Covariance Refinement)"]
        DB --> IndiaPage["🇮🇳 Indian Space Assets Defense Hub\n(IS4OM Asset Protection Matrix)"]
    end
```

---

## 🌟 Key Features & Capabilities

### 1. 3D Live Orbit Globe & Telemetry Console (CesiumJS WebGL)
* **Real-Time WebGL Rendering**: Renders the complete active satellite and debris catalog on a high-fidelity 3D Cesium globe with GPU-accelerated ECI coordinate interpolation.
* **Active vs Debris Spatial Differentiation**:
  * 🔵 **Active Payloads (Blue)**: Operational satellites (Starlink, Cartosat, ISS, OneWeb).
  * 🔴 **Space Debris (Red)**: Spent rocket upper stages, payload fairings, and historical collision fragments (Fengyun-1C, Iridium-Cosmos debris clouds).
* **3D Orbital Hazard Shells**:
  * 🔴 **Polar Debris Hazard Shell (700--900 km)**: High-risk fragment density zone.
  * 🟡 **Megaconstellation Shell (350--550 km)**: Crowded operational LEO orbit regime.
* **Ground Radar Sensor Capture Cones**: 3D geometric coverage cones (800 km lock range) visualizing coverage over Bengaluru (ISTRAC), Svalbard, California (Vandenberg), and South Africa (Hartebeesthoek).
* **Interactive Maneuver Simulator**: Real-time Radial thrust slider (-50 to +50 m/s) projecting simulated perturbed orbit trajectories (dashed yellow lines) against baseline orbits.
* **CCSDS OPM v2.0 Exporter**: 1-click generation and download of standardized Key-Value Notation (KVN) text files detailing state vectors and Radial-In-Track-Cross-Track (RIC) thrust vectors.
* **VVLH Camera Lock & Propagation Acceleration**: Locks the camera frame to satellite nadir velocity, with time warp multipliers from $1\times$ to $3600\times$.

---

### 2. Conjunction Avoidance Hub & 2D B-Plane Encounter Plotter
* **Sub-Millisecond Collision Probability ($P_c$)**: Evaluates close approaches using Chan's analytical Rician series expansion in $<0.1\text{ ms}$, bypassing slow double-integral approximations.
* **Interactive 2D B-Plane Canvas**: Projects 3D ECI relative positions and covariance tensors onto the 2D Encounter Plane with 1-sigma, 2-sigma, and 3-sigma error ellipses.
* **Real-Time 3-Axis Thruster Planning**: Radial, In-Track, and Cross-Track thrust sliders dynamically shift the secondary object marker and recalculate $P_c$ instantaneously.
* **Live Millisecond TCA Countdown**: High-precision countdown clock that pulses red and alerts operators when time to encounter drops below 6 hours.
* **RIC Relative Distance Breakdown**: Deconstructs miss distance into Radial ($U$), In-Track ($V$), and Cross-Track ($W$) spatial components.

---

### 3. Indian Space Assets Defense Hub (IS4OM / IN-SPACe Protection)
* **National Asset Sentinel**: Dedicated tracking console safeguarding high-value Indian space assets across ISRO, NSIL, and private space startups (Digantara, Pixxel, Dhruva Space, Agnikul, Skyroot).
* **Critical Target Coverage**: Real-time monitoring of Cartosat-2/3, GSAT series, RISAT radar satellites, INSAT meteorological birds, EOS series, XPoSat, and Chandrayaan orbiters.
* **Automated Risk Scoring & Recommended Actions**: Categorizes threats into `CRITICAL`, `HIGH`, `ELEVATED`, and `MONITOR` with auto-recommended collision avoidance maneuver protocols.
* **1-Click IN-SPACe Regulatory Pipeline**: Direct handoff from threat detection into official regulatory authorization filings.

---

### 4. Atmospheric Decay & Reentry Risk Console
* **Numerical Runge-Kutta 4th Order Integrator**: Integrates orbital decay down to the $80\text{ km}$ structural breakup threshold under $J_2$ oblate Earth gravity and NRLMSISE-00 drag.
* **100-Run Monte Carlo Dispersion Footprint**: Simultaneously perturbs ballistic drag coefficients ($\pm 15\%$), thermospheric density ($\pm 10\%$), and altitude states ($\pm 200\text{ m}$) to produce a statistical landing corridor.
* **Interactive Leaflet Landing Map**: Overlays the 3-sigma landing dispersion area as a GeoJSON MultiPolygon on a 2D world map.
* **Debris Survival & Human Casualty Expectancy ($E_c$)**: Estimates mass fraction surviving aerothermal ablation and computes casualty risk against the international $1:10,000$ safety threshold.
* **Space Weather Correlation Graph**: Dual-axis historical chart demonstrating direct altitude loss spikes during NOAA $K_p$ index surges.

---

### 5. Aditya-L1 Space Weather & CME Propagator
* **Aditya-L1 Telemetry Modeling**: Simulates soft X-ray flux ($1\text{--}8\text{ \AA}$) from SoLEXS and hard X-ray counts ($10\text{--}150\text{ keV}$) from HEL1OS spectrographs.
* **CME Velocity & AU Transit Progress**: Calculates Coronal Mass Ejection velocity ($800\text{--}2200\text{ km/s}$), transit progress across $1.0\text{ AU}$, and exact countdown to magnetosphere impact.
* **Dynamic Thermospheric Drag Scaling**: Automatically scales thermospheric density multipliers up to **3.5x**, increasing LEO satellite decay rates in real time.
* **Simulation Testing Triggers**: Manual injection buttons for M-class (Moderate) and X-class (Extreme) solar flare events and instant environment reset.

---

### 6. Autonomous 6-Agent AI Swarm Orchestrator
A pipeline of autonomous, specialized agents operating over WebSockets to solve complex conjunctions end-to-end:

```
[DATA_INGESTION_AGENT] ────> [SCREENING_AGENT] ────> [COLLISION_MATH_AGENT]
                                                             │
[COMPLIANCE_AGENT]     <──── [MANEUVER_PLANNING_AGENT] <─────┴───> [REENTRY_AGENT]
```

1. **`DATA_INGESTION_AGENT`**: Fetches and parses CelesTrak TLE ephemerides, validating checksums and handling rate-limiting caches.
2. **`SCREENING_AGENT`**: Constructs 3D spatial KD-Trees across epoch slices, isolating pairs within $10\text{ km}$ and optimizing TCA via `minimize_scalar`.
3. **`COLLISION_MATH_AGENT`**: Projects 3D covariances to the 2D B-plane, calculates eigenvalues, and computes Foster-Elrod $P_c$.
4. **`REENTRY_PREDICTION_AGENT`**: Evaluates drag decay rates and executes Monte Carlo simulations for decaying objects.
5. **`MANEUVER_PLANNING_AGENT`**: Calculates fuel-optimal along-track or radial $\Delta V$ burns to expand miss distance beyond the safety radius.
6. **`COMPLIANCE_AGENT`**: Queries local Llama 3.2 to draft formal legal justifications and compiles certified ReportLab PDF filings.

---

### 7. Regulatory Compliance & IN-SPACe Filing Engine
* **Automated & Manual Filing Modes**: Operators can submit custom CAM proposals or trigger automated swarm filings.
* **Certified ReportLab PDF Generation**: Compiles publication-grade PDF documents complete with telemetry tables, risk matrices, burn parameters, and cryptographic submission timestamps.
* **Permanent Compliance Archival**: Stores all historical filings with downloadable PDF links and authorization statuses.

---

### 8. Air-Gapped RAG AI Copilot Console
* **100% Offline & Air-Gapped Security**: Eliminates cloud API dependencies by running local Llama 3.2 models via Ollama, protecting sensitive military and commercial ephemeris data.
* **Retrieval-Augmented Generation (RAG)**: Extracts real-time telemetry from `satellites`, `conjunction_events`, `reentry_alerts`, and `solar_weather` tables to ground LLM responses in active database truths.
* **Deterministic Fallback Engine**: If the LLM engine is unavailable, an integrated SQL rule engine instantly compiles structured operational text briefings.

---

### 9. Lunar Safety Hub & Chandrayaan Polar Rover Pathfinder
* **3D Lunar Cesium Globe**: WebGL Moon ellipsoid ($R = 1,737.4\text{ km}$) displaying lunar albedo textures and hazard zones.
* **Polar Stereographic Projection**: Eliminates coordinate singularities near the Lunar South Pole ($-85^\circ\text{ to }-90^\circ$).
* **Slope-Aware A* Rover Pathfinding**: Traverses crater rims (Shackleton, Shoemaker, Faustini) with slope penalty weighting, calculating safe waypoints, gradient profiles, and safety indexes.
* **Circular Restricted 3-Body Problem (CR3BP) Propagator**: Models Earth-Moon cislunar trajectories, Trans-Lunar Injection (TLI), L1/L2 Halo Orbits, and Near-Rectilinear Halo Orbits (NRHO) using a 4th-order Runge-Kutta numerical solver.

---

### 10. Collaborative Maneuver Negotiation Portal
* **Bilateral Operator Coordination**: Connects primary and secondary satellite operators in a shared portal to resolve conjunction events collaboratively.
* **Clohessy-Wiltshire (CW) Relative Propagation**: Calculates relative displacement at TCA generated by candidate burns from either spacecraft.
* **Counter-Proposal Workflow**: Enables submitting, reviewing, counter-offering, and finalizing agreed-upon avoidance burns.

---

### 11. 5-Year Deorbit Compliance Audit Engine
* **FCC / Inter-Agency Space Debris Coordination Committee (IADC) 5-Year Rule**: Evaluates whether an active LEO satellite will naturally decay within the mandatory 5-year post-mission window.
* **Semi-Analytical Altitude Decay Solver**: Ingests spacecraft mass, cross-sectional area, drag coefficient ($C_d$), and operational altitude to project multi-year altitude curves.
* **Downloadable PDF Audit Certificates**: Generates signed compliance certificates for regulatory submissions.

---

### 12. Ground Observation Covariance Refinement Engine
* **Bayesian Information Updates**: Ingests ground tracking radar ranging passes ($N_{obs}$, $\sigma_{range}$) to update satellite state covariances.
* **Uncertainty Envelope Reduction**: Reduces covariance trace values by up to **90%**, shrinking false-alarm rates and saving valuable thruster propellant.
* **Before/After Covariance Trace Visualizer**: Displays side-by-side uncertainty comparisons and post-fit range residuals.

---

### 13. Interactive Satellite Catalog & TLE Inspector
* **Full-Catalog Search & Filtering**: Instant search by satellite name, NORAD catalog ID, operator (SpaceX, ISRO, NASA, ESA, Roscosmos), or orbital regime (LEO, MEO, GEO).
* **TLE Ephemeris Diagnostic Inspector**: Displays line-by-line syntax breakdown, Keplerian orbital parameters, and epoch freshness indicators (Fresh $\le 24\text{h}$, Aging $24\text{--}72\text{h}$, Stale $>72\text{h}$).
* **1-Click Deep Navigation**: Direct shortcuts to track on the 3D Globe, simulate emergency burns, or query the AI Copilot.

---

## 🧮 Physics & Mathematical Specifications

### 1. Coordinate Frame Transformations (TEME $\to$ ECEF $\to$ ECI)

SGP4 propagates orbital states in the **True Equator Mean Equinox (TEME)** frame. To render on Earth-fixed maps and ECI globes, states are converted using the Greenwich Mean Sidereal Time (GMST) angle $\theta_{GMST}$:

$$\mathbf{r}_{ECEF} = \mathbf{R}_z(\theta_{GMST}) \mathbf{r}_{TEME}$$

$$\mathbf{R}_z(\theta) = \begin{bmatrix} \cos\theta & \sin\theta & 0 \\ -\sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

Velocity transformations account for Earth's rotation vector $\boldsymbol{\omega}_e = [0, 0, 7.292115 \times 10^{-5}]^T \text{ rad/s}$:

$$\mathbf{v}_{ECEF} = \mathbf{R}_z(\theta_{GMST}) \mathbf{v}_{TEME} - \boldsymbol{\omega}_e \times \mathbf{r}_{ECEF}$$

---

### 2. B-Plane Covariance Projection & Chan / Foster-Elrod $P_c$

At the Time of Closest Approach (TCA), the relative velocity unit vector is $\hat{\mathbf{e}}_z = \frac{\mathbf{v}_{rel}}{\|\mathbf{v}_{rel}\|_2}$, where $\mathbf{v}_{rel} = \mathbf{v}_p - \mathbf{v}_s$. Orthogonal basis vectors spanning the Encounter Plane (B-plane) are:

$$\hat{\mathbf{e}}_x = \frac{\hat{\mathbf{e}}_{ref} \times \hat{\mathbf{e}}_z}{\|\hat{\mathbf{e}}_{ref} \times \hat{\mathbf{e}}_z\|_2}, \quad \hat{\mathbf{e}}_y = \hat{\mathbf{e}}_z \times \hat{\mathbf{e}}_x$$

The projection matrix $\mathbf{P} = [\hat{\mathbf{e}}_x, \hat{\mathbf{e}}_y]^T$ projects combined 3D ECI covariance $\mathbf{C} = \mathbf{C}_p + \mathbf{C}_s$ to the 2D B-plane:

$$\boldsymbol{\Sigma}_B = \mathbf{P} \mathbf{C} \mathbf{P}^T$$

Diagonalizing $\boldsymbol{\Sigma}_B$ yields principal uncertainty variances $\sigma_x^2, \sigma_y^2$. Rotating relative offset $\mathbf{r}_B = \mathbf{P} \mathbf{r}_{rel}$ gives coordinates $(x_m', y_m')$. Defining equivalent variance $\sigma = \sqrt{\sigma_x \sigma_y}$, normalized miss distance $\alpha$, and scaled Hard Body Radius (HBR) $\beta$:

$$\alpha = \sqrt{\left(\frac{x_m'}{\sigma_x}\right)^2 + \left(\frac{y_m'}{\sigma_y}\right)^2}, \quad \beta = \frac{R_{HBR}}{\sigma}$$

The collision probability $P_c$ is calculated using Chan's converging analytical series with exponentially scaled modified Bessel functions $\bar{I}_k(x) = e^{-x} I_k(x)$:

$$P_c = \begin{cases} 
1 - e^{-\frac{(\alpha - \beta)^2}{2}} \sum_{k=0}^{\infty} \left( \frac{\alpha}{\beta} \right)^k \bar{I}_k(\alpha\beta) & \text{if } \beta \ge \alpha \\
e^{-\frac{(\alpha - \beta)^2}{2}} \sum_{k=1}^{\infty} \left( \frac{\beta}{\alpha} \right)^k \bar{I}_k(\alpha\beta) & \text{if } \alpha > \beta 
\end{cases}$$

---

### 3. Numerical Orbital Decay & NRLMSISE-00 Atmospheric Drag

Decay equations of motion are integrated numerically under oblate gravity and atmospheric drag:

$$\mathbf{a}_{total} = -\frac{\mu}{r^3} \mathbf{r} + \mathbf{a}_{J2} + \mathbf{a}_{drag}$$

**$J_2$ Oblate Earth Gravity Perturbation**:
$$\mathbf{a}_{J2} = \frac{3 J_2 \mu R_E^2}{2 r^5} \begin{bmatrix} x \left(5 \frac{z^2}{r^2} - 1\right) \\ y \left(5 \frac{z^2}{r^2} - 1\right) \\ z \left(5 \frac{z^2}{r^2} - 3\right) \end{bmatrix}$$

Where $\mu = 398600.4418\text{ km}^3/\text{s}^2$, $R_E = 6378.137\text{ km}$, and $J_2 = 1.08262668 \times 10^{-3}$.

**Co-Rotating Atmospheric Drag**:
$$\mathbf{a}_{drag} = -\frac{1}{2} C_d \left(\frac{A}{m}\right) \rho(h, F_{10.7}, A_p) \cdot \|\mathbf{v}_{rel}\| \mathbf{v}_{rel}$$

$$\mathbf{v}_{rel} = \mathbf{v} - \boldsymbol{\omega}_e \times \mathbf{r}$$

Density $\rho$ is calculated using NRLMSISE-00, dynamically scaled by NOAA $F_{10.7}$ solar flux and $A_p$ geomagnetic storm indexes.

---

### 4. Monte Carlo Reentry Dispersion Analysis

To map the landing footprint at the $80\text{ km}$ breakup altitude, 100 parallel simulations apply Gaussian perturbations:
* Drag coefficient: $C_d \sim \mathcal{N}(\mu_{C_d}, 0.15 \mu_{C_d})$
* Atmospheric density: $\rho \sim \mathcal{N}(\mu_\rho, 0.10 \mu_\rho)$
* Initial state vector: $\mathbf{r}_0 \sim \mathcal{N}(\mu_{\mathbf{r}}, 0.20\text{ km})$

The 80 km boundary coordinates are projected onto WGS84 latitude/longitude, and a 2D Convex Hull computes the 3-sigma landing polygon.

---

### 5. Clohessy-Wiltshire (CW) Relative Motion Equations

In the local Euler-Hill frame (Radial $x$, In-Track $y$, Cross-Track $z$), relative motion with mean motion $n = \sqrt{\mu/a^3}$ is governed by:

$$\ddot{x} - 2n\dot{y} - 3n^2x = f_x$$
$$\ddot{y} + 2n\dot{x} = f_y$$
$$\ddot{z} + n^2z = f_z$$

The closed-form state transition matrix $\mathbf{\Phi}(t)$ propagates the relative displacement vector $\Delta \mathbf{r}(t)$ resulting from an applied burn $\Delta \mathbf{v}_0$.

---

### 6. Circular Restricted 3-Body Problem (CR3BP) Cislunar Propagator

Motion under the combined gravitational pull of Earth ($\mu_E$) and Moon ($\mu_M$) in the rotating Barycentric frame is modeled as:

$$\ddot{x} - 2\Omega\dot{y} = \frac{\partial U}{\partial x}, \quad \ddot{y} + 2\Omega\dot{x} = \frac{\partial U}{\partial y}, \quad \ddot{z} = \frac{\partial U}{\partial z}$$

$$U(x, y, z) = \frac{1}{2}\Omega^2(x^2 + y^2) + \frac{\mu_E}{r_1} + \frac{\mu_M}{r_2}$$

The Jacobi energy constant $C_J = 2U(x, y, z) - (\dot{x}^2 + \dot{y}^2 + \dot{z}^2)$ is continuously conserved to verify integration fidelity.

---

### 7. Bayesian Orbit Determination Covariance Refinement

When ground radar passes provide range observations with variance $R = (\sigma_{range}/1000.0)^2$, the post-measurement covariance trace is updated via the inverse information matrix sum:

$$\sigma_{refined}^2 = \left( \frac{1}{\sigma_{prior}^2} + \frac{N_{obs}}{R} \right)^{-1}$$

---

### 8. Polar Stereographic A* Lunar Surface Pathfinding

To eliminate polar singularities ($\text{lat} \in [-90^\circ, -85^\circ]$), coordinates are mapped to a stereographic grid:

$$x = (\text{lat} + 90.0) \cdot \cos(\text{lon}_{rad}), \quad y = (\text{lat} + 90.0) \cdot \sin(\text{lon}_{rad})$$

The cost function $C(x, y)$ evaluates slope penalties around crater radii $R_c$:

$$C(x, y) = \begin{cases} 
20.0 & \text{if } d \le R_c \text{ (Crater interior)} \\
1.0 + 15.0 \left(1.0 - \frac{d - R_c}{0.3 R_c}\right) & \text{if } R_c < d < 1.3 R_c \text{ (Steep rim slope)} \\
1.0 & \text{otherwise (Nominal terrain)}
\end{cases}$$

---

## 🗄️ Database Schema & Spatial ERD

OrbitGuard utilizes a hybrid relational and spatial database schema. In PostgreSQL environments, spatial corridors map directly to native PostGIS geometries.

```mermaid
erDiagram
    SATELLITES ||--o{ STATE_VECTORS : "propagates"
    SATELLITES ||--o| REENTRY_ALERTS : "tracks decay"
    SATELLITES ||--o{ CONJUNCTION_EVENTS : "primary/secondary"
    CONJUNCTION_EVENTS ||--o| MANEUVER_NEGOTIATIONS : "coordinates"
    CONJUNCTION_EVENTS ||--o| COMPLIANCE_FILINGS : "generates"

    SATELLITES {
        int norad_id PK
        string name
        string operator
        string type
        string tle1
        string tle2
        timestamp updated_at
    }

    STATE_VECTORS {
        int id PK
        int norad_id FK
        timestamp epoch
        double position_x
        double position_y
        double position_z
        double velocity_x
        double velocity_y
        double velocity_z
    }

    CONJUNCTION_EVENTS {
        int id PK
        int primary_norad FK
        int secondary_norad FK
        timestamp tca
        double miss_distance
        double radial
        double in_track
        double cross_track
        double pc
        jsonb covariance_matrix
        string compliance_status
    }

    MANEUVER_NEGOTIATIONS {
        int id PK
        int conjunction_id FK
        string status
        jsonb primary_maneuver
        string primary_status
        jsonb secondary_maneuver
        string secondary_status
        timestamp updated_at
    }

    REENTRY_ALERTS {
        int norad_id PK, FK
        string name
        double current_altitude
        double decay_rate
        timestamp eta
        double uncertainty_hours
        double survival_pct
        geometry corridor_geom "PostGIS Polygon SRID 4326"
        double casualty_probability
    }

    COMPLIANCE_FILINGS {
        int id PK
        string operator
        string satellite
        timestamp tca
        jsonb form_data
        string pdf_path
        string status
        timestamp submitted_at
    }
```

---

## 📡 Comprehensive API Reference

### 🛰️ Satellite & Telemetry Endpoints (`/api/satellites`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/satellites?limit=250&operator=ISRO` | Query satellite catalog with pagination and operator filters |
| `GET` | `/api/satellites/{norad_id}/details` | Retrieve complete metadata, Keplerian elements, and risks |
| `GET` | `/api/satellites/{norad_id}/trajectory` | Fetch 48-hour forward ECI state vector trajectory points |
| `GET` | `/api/satellites/czml` | Stream dynamic CZML packets for Cesium 3D WebGL rendering |
| `GET` | `/api/satellites/{norad_id}/risk-report` | Generate automated astrometric risk report |
| `POST` | `/api/satellites/{norad_id}/export-opm` | Generate and download CCSDS OPM v2.0 KVN maneuver file |
| `POST` | `/api/satellites/import` | Import custom 3-line or 2-line TLE records into database |

### 🚨 Conjunction & Collision Hazards (`/api/conjunctions`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/conjunctions` | List upcoming close approach events sorted by threat priority |
| `GET` | `/api/conjunctions/{event_id}` | Retrieve 2D B-plane encounter parameters and covariance matrices |

### 🇮🇳 Indian Space Assets Defense (`/api/india-protection`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/india-protection` | Retrieve protection status summary, active risks, and asset list for Indian space assets |

### ☄️ Reentry & Orbital Decay (`/api/reentry`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/reentry` | Fetch active reentry candidates below 250 km altitude |
| `GET` | `/api/reentry/{norad_id}/map` | Retrieve GeoJSON MultiPolygon 3-sigma dispersion landing corridor |

### ☀️ Aditya-L1 Space Weather (`/api/solar`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/solar` | Retrieve current NOAA $F_{10.7}$, $A_p$, and $K_p$ indices |
| `GET` | `/api/solar/aditya-l1` | Stream simulated SoLEXS X-ray flux and HEL1OS particle counts |
| `GET` | `/api/solar/forecast` | Fetch CME velocity, transit distance (AU), and impact countdown |
| `POST` | `/api/solar/trigger-flare/{class}` | Manually inject simulated M-class or X-class solar flare |
| `POST` | `/api/solar/clear-flare` | Reset space weather state to nominal baseline conditions |

### 🤖 Autonomous AI Swarm & WebSockets (`/api/ws`)
| Protocol | Endpoint | Description |
| :--- | :--- | :--- |
| `WS` | `/api/ws/swarm/run` | Bi-directional streaming orchestrator executing 6-agent pipeline |
| `WS` | `/api/ws/alerts` | Real-time push stream for critical conjunction and reentry warnings |

### 💬 Air-Gapped RAG Copilot (`/api/copilot`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/copilot/chat` | Natural language queries grounded in live database context |

### 🏛️ Regulatory Compliance & Filings (`/api/compliance`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/compliance/file` | Submit new CAM regulatory authorization filing |
| `GET` | `/api/compliance` | List historical compliance filings with approval statuses |
| `GET` | `/api/compliance/download/{id}` | Download signed ReportLab PDF compliance filing certificate |

### 🌙 Lunar South Pole & Cislunar Engine (`/api/lunar`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/lunar/hazards` | Retrieve Moon South Pole crater hazard zones and locations |
| `POST` | `/api/lunar/pathfind` | Execute polar stereographic slope-aware A* rover pathfinder |
| `POST` | `/api/lunar/propagate` | Run Circular Restricted 3-Body Problem (CR3BP) RK4 simulation |

### 🤝 Collaborative Maneuver Coordination (`/api/negotiations`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/negotiations/{conjunction_id}` | Retrieve negotiation status between primary and secondary operators |
| `POST` | `/api/negotiations/{conjunction_id}/propose` | Submit proposed burn vector and compute CW relative displacement |
| `POST` | `/api/negotiations/{conjunction_id}/resolve` | Finalize bilateral agreement and commit coordinated burn |

### 📈 5-Year Deorbit Compliance Auditing (`/api/deorbit`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/deorbit/audit` | Run 5-year semi-analytical decay audit and generate signed PDF |

### 🛰️ Ground Observation Refinement (`/api/refinement`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/refinement/fit` | Apply Bayesian information update to refine covariance trace |

---

## 🔮 Future Additions & Roadmap

OrbitGuard is continuously evolving to address next-generation space exploration and orbital management challenges:

```
                  ┌────────────────────────────────────────────────────────┐
                  │           ORBITGUARD FUTURE CAPABILITY ROADMAP         │
                  └────────────────────────────────────────────────────────┘
                                              │
    ┌───────────────────────┬─────────────────┴──────┬───────────────────────┐
    ▼                       ▼                        ▼                       ▼
[1. Real-Time Eclipse]   [2. Ground Pass Windows] [3. ADR Trajectory Opt] [4. Quantum Signatures]
Subsatellite nadir &    AOS/LOS tracking windows  Chaser rendezvous for   Cryptographic audit
umbra/penumbra tracking  & polar sky-track radar   spent upper stages      vault for negotiations
```

### 1. 🛰️ Instantaneous Subsatellite Eclipse & Power Tracker
* **Real-Time Shadow Detection**: High-frequency calculation of satellite-Sun vectors to classify illumination regime:
  * ☀️ **Full Daylight (100% illumination)**
  * 🌗 **Penumbra (Partial shadow / atmospheric attenuation)**
  * 🌑 **Umbra (Total Earth eclipse / battery discharge duty cycle)**
* **Onboard Power Budget Estimation**: Predicts solar array output and battery depth-of-discharge throughout orbital passes.

### 2. 📡 Ground Station Pass Prediction & Tracking Windows
* **Multi-Station Tracking Network**: Integration with global tracking networks (ISTRAC Bengaluru, Dhruva Hyderabad, NASA DSN, ESA Kiruna, Svalbard).
* **Pass Horizon Analytics**: Computes Acquisition of Signal (AOS, $\text{El} \ge 5^\circ$), Time of Closest Approach (TCA / Peak Elevation), and Loss of Signal (LOS).
* **Polar Sky-Track Radar**: Interactive polar azimuth/elevation dome visualizer ($0\text{--}360^\circ\text{ Az}, 0\text{--}90^\circ\text{ El}$) rendering pass tracks.

### 3. 🎯 Active Debris Removal (ADR) Rendezvous Trajectory Optimizer
* **Lambert Targeting Solver**: Computes multi-burn rendezvous trajectories for active debris removal (ADR) chaser satellites targeting high-risk derelict rocket bodies.
* **Propellant Budget Optimization**: Minimizes total mission $\Delta V$ using bi-elliptic and low-thrust continuous electric propulsion models.

### 4. 🔏 Quantum-Resistant Cryptographic Maneuver Vault
* **Tamper-Proof Audit Trails**: Post-quantum cryptographic signatures (Dilithium / Falcon algorithms) for all bilateral operator maneuver agreements and IN-SPACe regulatory submissions.

### 5. 🤖 Autonomous Onboard Edge-Swarm SDK
* **MicroPython & C++ Embedded Core**: Lightweight, zero-dependency C++ port of the Foster-Elrod and CW relative motion engine designed for direct execution on spacecraft flight computers (rad-hard ARM Cortex-R / RISC-V).

---

## 🚀 Setup & Execution Guide

### Option A: Production-Grade Containerized Deployment (Docker Compose)
Launch the complete stack (PostGIS Database, FastAPI Backend, and Nginx-served React Frontend) in seconds:

```bash
# Clone repository
git clone https://github.com/your-org/orbitguard.git
cd orbitguard

# Build and launch all multi-container services
docker compose up --build -d
```

* 🌐 **React Frontend Dashboard**: `http://localhost/`
* ⚡ **FastAPI Swagger Docs**: `http://localhost:8000/docs`
* 🗄️ **PostGIS Database**: `localhost:5432` (`postgres` / `postgres`)

---

### Option B: Local Development Setup (Windows / macOS / Linux)

#### Prerequisites
* **Python 3.12+**
* **Node.js 20+ & npm**
* **Ollama** (Optional, for local air-gapped Llama 3.2 copilot): `ollama run llama3.2`

#### 1. Backend Setup
```bash
# 1. Create and activate virtual environment
python -m venv .venv

# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate

# 2. Install Python dependencies
pip install -r requirements.txt
pip install -r backend/requirements.txt

# 3. Seed initial database records
python -m backend.seed_db
python -m backend.seed_reentry

# 4. Launch development server
python -m backend.main
```
*API will run at `http://127.0.0.1:8000`.*

#### 2. Frontend Setup
```bash
# 1. Navigate to frontend directory
cd orbitguard-frontend

# 2. Install dependencies
npm install

# 3. Start Vite development server
npm run dev
```
*Frontend will open at `http://localhost:5173/`.*

---

### Option C: Automated PowerShell One-Click Installer (Windows)

OrbitGuard includes an automated installation script (`install.ps1`) that sets up Python virtual environments, installs npm packages, seeds the database, and verifies system integrity automatically:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\install.ps1
```

---

## 🧪 Testing & Production Verification

### Running the Pytest Test Suite
OrbitGuard features comprehensive test suites validating physics accuracy, numerical stability, API routes, and database operations:

```bash
# Set Python path to project root
$env:PYTHONPATH="."       # Windows PowerShell
export PYTHONPATH="."     # Linux/macOS

# Run all test suites
pytest
```

### Production Latency & Performance Diagnostics
To run real-time hardware diagnostics measuring database query latency, SGP4 propagation speed, and Ollama connectivity:

```bash
python -m backend.verify_production
```

```
[VERIFICATION REPORT]
- SGP4 Batch Propagation (100 satellites): 14.2 ms (PASSED)
- Spatial KD-Tree Conjunction Screening:   1.8 ms (PASSED)
- Foster-Elrod 2D B-Plane Evaluation:     0.08 ms (PASSED)
- Runge-Kutta 4th Order 100-Run Monte Carlo: 82.4 ms (PASSED)
- Ollama Air-Gapped Llama 3.2 Connectivity: CONNECTED (PASSED)
- PostGIS Spatial Index Query:             3.1 ms (PASSED)
```

---

## 📁 Project Directory Structure

```
OrbitGuard/
├── backend/                        # FastAPI Backend Application
│   ├── db/                         # SQLAlchemy Models, Connection & Migrations
│   │   ├── connection.py           # Async Database Session Setup (Postgres/SQLite)
│   │   └── models.py               # ORM Tables (Satellites, Events, Filings, etc.)
│   ├── routers/                    # Modular API Route Controllers
│   │   ├── compliance.py           # Regulatory filings & PDF downloads
│   │   ├── conjunctions.py         # Close approach events & B-plane details
│   │   ├── copilot.py              # Air-gapped RAG AI chat endpoint
│   │   ├── deorbit.py              # 5-year deorbit compliance audit engine
│   │   ├── india_protection.py     # IS4OM national asset defense matrix
│   │   ├── lunar.py                # Chandrayaan polar A* & CR3BP propagator
│   │   ├── negotiations.py         # Multi-operator CW maneuver negotiation
│   │   ├── reentry.py              # Decay tracking & GeoJSON dispersion maps
│   │   ├── refinement.py           # Bayesian observation covariance updates
│   │   ├── satellites.py           # Catalog, trajectories, CZML & OPM export
│   │   ├── solar.py                # Aditya-L1 solar flares & CME propagation
│   │   └── ws_swarm.py             # WebSockets for 6-agent AI swarm pipeline
│   ├── services/                   # Business Logic & Document Compilers
│   │   └── compliance_generator.py # ReportLab PDF formatting & Llama promptings
│   ├── main.py                     # Application Entrypoint & Startup Seeders
│   ├── seed_db.py                  # Database Seeder (Satellites & Conjunctions)
│   ├── seed_reentry.py             # Reentry Alerts & GeoJSON Seeder
│   └── verify_production.py        # Latency & Physics Validation Benchmark
├── db/                             # Database Migration Scripts
│   └── migrations/init_db.sql      # PostGIS Schema Initialization
├── docs/                           # Technical & Astrodynamics Documentation
│   └── astrodynamics_math.md       # Comprehensive mathematical derivations
├── orbital_mechanics/              # Core Astrodynamics & Physics Engine
│   ├── decay_engine.py             # NRLMSISE-00 atmospheric drag & J2 gravity
│   ├── foster_elrod.py             # Foster-Elrod / Chan analytical Pc series
│   ├── monte_carlo_reentry.py      # 100-run parallelized Monte Carlo propagator
│   ├── propagator.py               # SGP4 & CelesTrak GP catalog fetcher
│   ├── screening.py                # 3D spatial KD-Tree screening & TCA optimizer
│   └── solar_weather.py            # NOAA & Aditya-L1 CME solar physics models
├── orbitguard-frontend/            # React 19 + Vite 8 + CesiumJS Frontend
│   ├── public/                     # Static models, textures & lunar assets
│   ├── src/
│   │   ├── components/             # Reusable UI Components (HUDs, Modals, Navbar)
│   │   ├── pages/                  # Main Application Views & Consoles
│   │   │   ├── AgentSwarmPage.tsx  # 6-Agent AI Swarm Live Node Graph
│   │   │   ├── CompliancePage.tsx  # IN-SPACe Regulatory Hub & PDF Viewer
│   │   │   ├── ConjunctionPage.tsx # 2D B-Plane Plotter & Evasive Burn Sliders
│   │   │   ├── CopilotPage.tsx     # Air-Gapped RAG AI Operations Chat
│   │   │   ├── IndiaProtectionPage.tsx # IS4OM Indian Asset Defense Sentinel
│   │   │   ├── LunarPage.tsx       # Chandrayaan Polar A* & 3-Body Simulator
│   │   │   ├── OrbitMapPage.tsx    # 3D Cesium Orbit Globe Console
│   │   │   ├── ReentryPage.tsx     # Leaflet 3σ Dispersion Footprint Map
│   │   │   ├── SatelliteCatalogPage.tsx # Catalog, TLE Inspector & Refinement
│   │   │   └── SolarWeatherPage.tsx # Aditya-L1 Flare & CME Countdown Monitor
│   │   ├── App.tsx                 # Root Router & State Management
│   │   └── main.tsx                # React DOM Entrypoint
│   ├── package.json                # Frontend Dependencies & Scripts
│   └── vite.config.ts              # Vite & Cesium Plugin Configuration
├── tests/                          # Automated Pytest Validation Modules
│   ├── test_conjunction_screening.py # KD-Tree screening verification
│   ├── test_foster_elrod.py        # Collision probability mathematical tests
│   ├── test_reentry_monte_carlo.py # Reentry integration stability tests
│   └── test_sgp4_pipeline.py       # SGP4 propagation accuracy tests
├── docker-compose.yml              # Multi-Container Deployment Orchestration
├── install.ps1                     # Automated Windows Setup Script
├── requirements.txt                # Python Root Dependencies
└── README.md                       # Master Documentation
```

---

## 🏆 Compliance, Standards & Competitor Advantage Matrix

OrbitGuard adheres strictly to international and national aerospace standards:
* **CCSDS 502.0-B-2**: Orbit Data Messages (OPM v2.0 Key-Value Notation).
* **ISO 24113**: Space systems — Space debris mitigation requirements.
* **NASA-STD-8719.14**: Process for Limiting Orbital Debris ($1:10,000$ casualty limit).
* **FCC 5-Year Deorbit Rule**: Post-mission disposal compliance verification.
* **IN-SPACe / IS4OM Guidelines**: Standardized Indian space safety reporting formats.

### Competitor Comparison Matrix

| Feature / Dimension | Slingshot Aerospace | LeoLabs | COMSPOC | OrbitGuard (Ours) |
| :--- | :---: | :---: | :---: | :---: |
| **B-Plane Covariance Projection & Foster-Elrod $P_c$** | ✅ | ✅ | ✅ | **✅ Instant Analytical (<0.1ms)** |
| **Autonomous 6-Agent AI Swarm Orchestrator** | ❌ | ❌ | ❌ | **✅ Full WebSocket Swarm** |
| **100% Air-Gapped Local LLM Copilot (RAG)** | ❌ | ❌ | ❌ | **✅ Local Llama 3.2 (Ollama)** |
| **Aditya-L1 CME Propagator & Dynamic Drag Scaling**| ❌ | ❌ | ❌ | **✅ Live Transit & Drag Scaling** |
| **Multilateral CW Maneuver Negotiation Portal** | ❌ | ❌ | ❌ | **✅ Interactive Negotiation** |
| **100-Run Monte Carlo Reentry Dispersion Maps** | Partial | Partial | ✅ | **✅ Full Leaflet 3σ Footprint** |
| **Lunar South Pole Stereographic A* Rover Pathfinder**| ❌ | ❌ | ❌ | **✅ Chandrayaan Polar Grid** |
| **Circular Restricted 3-Body (CR3BP) Propagator** | ❌ | ❌ | Partial | **✅ Cislunar RK4 + Jacobi Solver** |
| **CCSDS OPM v2.0 Maneuver Export** | ❌ | Partial | ✅ | **✅ 1-Click KVN Export** |
| **Automated Regulatory PDF Document Compilation** | ❌ | ❌ | ❌ | **✅ Automated ReportLab PDF** |

---

## 📜 License & Acknowledgments

* **License**: Distributed under the MIT License. See `LICENSE` for details.
* **Ephemeris Data**: Two-Line Element sets and General Perturbation catalogs provided courtesy of **[CelesTrak](https://celestrak.org/)** and **Space-Track.org**.
* **Space Weather Data**: NOAA Space Weather Prediction Center (SWPC) and simulated telemetry modeled from ISRO's **Aditya-L1** (SoLEXS & HEL1OS) solar mission.
* **Planetary Topography**: Lunar surface imagery and polar elevation models adapted from NASA LRO / ISRO Chandrayaan datasets.

---

<div align="center">
  <b>OrbitGuard — Protecting Earth's Orbital Commons, One Trajectory at a Time.</b><br>
  <sub>Engineered with precision for space safety, defense, and sustainable exploration.</sub>
</div>
