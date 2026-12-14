# AI-Based Disaster Response Management System for Resource Allocation and Relief Coordination

An advanced, end-to-end intelligence platform designed to streamline disaster reporting, predict impact severity, optimize resource allocation, coordinate responder teams, and automate relief distribution logistics in real-time.

---

## 🌟 Overview

This system bridges the critical gap between disaster occurrence and coordinated emergency response. By combining **Machine Learning (regression models)**, **Geospatial Analytics (OpenStreetMap & OSRM)**, **Real-time Meteorological Data (Open-Meteo)**, and a **dynamic React Dashboard**, the platform equips emergency coordinators with real-time decision-support tools.

The workspace is structured into three main modules:
1. **`backend/`**: A FastAPI service powering the business logic, JWT authentication, PostgreSQL transactions, ML model inference, and Server-Sent Events (SSE).
2. **`frontend/`**: A React application built with Vite and TypeScript, featuring dynamic dashboards, multi-language localization (English + 22 Indian languages), and real-time updates.
3. **`notebooks/` & `datasets/`**: Data collection APIs, feature engineering, and model training pipelines for impact score prediction.

---

## 🛠️ Repository Architecture

```
├── backend/                  # FastAPI backend application
│   ├── app/                  # Application source code (models, schemas, routers, core)
│   ├── tests/                # Pytest test suite
│   ├── CALCULATION_GUIDE.md  # Detailed rule-based formulas for relief materials
│   └── README.md             # Backend setup and endpoint guide
│
├── frontend/                 # React & Vite frontend application
│   ├── src/                  # Component library, hooks, contexts, and pages
│   └── README.md             # Frontend running instructions
│
├── notebooks/                # Jupyter Notebooks for ETL, APIs & Model Training
│   ├── OpenMeteo_API.ipynb   # Live weather data gathering
│   ├── USGS_API.ipynb        # Earthquake event processing
│   ├── GDACS_API.ipynb       # Global Disaster Alert & Coordination System ETL
│   ├── Feature_Engineering.ipynb # Geospatial mapping & feature modeling
│   └── ImpactScore_Regression_Model.ipynb # ML model training (impact score prediction)
│
├── datasets/                 # Raw and processed CSV, Parquet, and shapefiles
│   ├── inventory.csv         # Warehouse seed stock levels
│   └── shelter_infrastructure.parquet # Geocoded emergency shelter registry
│
└── requirements.txt          # Data science environment dependencies
```

---

## 🚀 Key Features

*   **Real-Time Disaster Intake & Weather Enrichment**: Integrates with Open-Meteo and OpenStreetMap to automatically pull ambient weather conditions and surrounding critical infrastructure during report filing.
*   **Predictive Impact & Resource Estimation**: Uses a trained machine learning model (`impact_prediction_model.pkl`) to generate disaster impact scores, automatically estimating standard resource requirements (food, water, medicine, shelter, vehicles).
*   **Intelligent Inventory & Multi-Warehouse Allocation**: Automatic allocation queries nearest warehouse stocks; triggers next-nearest warehouse fallback allocation if primary reserves are insufficient.
*   **Dynamic Route Planning & Detours**: Requests optimal route geometry, ETAs, and road safety details via OSRM. Field teams can report live road risks (floods, blocks, bridge failures) to redirect subsequent response units.
*   **Shelter Analytics**: Recommends nearby shelters with active capacity tracking and simulation capabilities.
*   **Responder & Volunteer Management**: Tracks live operational statuses of responder teams and coordinator-managed volunteer pools.
*   **Live Multi-Language Localization**: Supports dynamic i18n translations across English and all 22 scheduled Indian languages, backed by database translation caching.
*   **SSE Notification Stream**: Server-Sent Events (SSE) stream instant alerts regarding critical supply shortages, status changes, and dispatch events.

---

## ⚡ Quick Start

### 1. Prerequisites
*   **Python 3.10+**
*   **Node.js 18+**
*   **PostgreSQL 14+**

### 2. Backend Setup
1. Open a terminal and navigate to the backend:
    ```powershell
    cd backend
    ```
2. Create and activate a virtual environment:
    ```powershell
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    ```
3. Install dependencies:
    ```powershell
    pip install -r requirements.txt
    ```
4. Configure environment files:
   Copy `.env.example` to `.env` and fill in your database credentials and a secure `JWT_SECRET_KEY`.
5. Start the FastAPI server:
    ```powershell
    uvicorn app.main:app --reload
    ```
    *   API docs are available at `http://127.0.0.1:8000/docs`.

### 3. Frontend Setup
1. Open a new terminal and navigate to the frontend:
    ```powershell
    cd frontend
    ```
2. Install npm packages:
    ```powershell
    npm install
    ```
3. Run the development server:
    ```powershell
    npm run dev
    ```
    *   Access the interface at `http://localhost:5173`.

### 4. Data Science & Machine Learning Environment
If you wish to explore the data engineering pipeline or retrain the models:
1. Activate the root environment and install the ML stack dependencies:
    ```powershell
    pip install -r requirements.txt
    ```
2. Launch Jupyter Notebook:
    ```powershell
    jupyter notebook
    ```

---

## 📊 Detailed System Calculation Guide
For complete transparency regarding rule-based material requirements (e.g., standard food/water ratios per head, vehicle capacities, safety multipliers) and mathematical formulas, please check [backend/CALCULATION_GUIDE.md](file:///c:/Users/Inno/SmartX/Infosys/AI-Based-Disaster-Response-Management-System-for-Resource-Allocation-and-Relief-Coordina_Jun_2026/backend/CALCULATION_GUIDE.md).

For specific details on individual REST API endpoints, refer to the [backend/README.md](file:///c:/Users/Inno/SmartX/Infosys/AI-Based-Disaster-Response-Management-System-for-Resource-Allocation-and-Relief-Coordina_Jun_2026/backend/README.md).
