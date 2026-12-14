# PROJECT_DEEP_DIVE_REPORT.md

# Complete Technical Analysis and Documentation

## Scope and evidence rules

This report is based on the repository at 2026-12-14. It distinguishes implemented code, notebook-only work, documentation claims, and missing functionality. “Verified” means that the implementation or artifact was found in the source tree. Hypothetical values are explicitly labeled as illustrative.

Important repository facts established before detailed analysis:

- The FastAPI backend and React frontend are implemented.
- The checked-in XGBoost pipeline exists at `notebooks/impact_prediction_model.pkl`.
- PostgreSQL is the configured database.
- The backend test directory is empty; no project-owned test files were found.
- The README's claim of “Server-Sent Events” is partially implemented: the backend has an SSE endpoint, but the React frontend does not subscribe to `EventSource`; it polls REST notifications and report data.
- The README's claim of support for English plus “22 Indian languages” is split: `indictrans_local_service.py` defines 22 Indic language codes, while `i18n.py` exposes only English, Tamil, Hindi, Telugu, and Malayalam. The static UI translation service supports the larger map when a local IndicTrans2 model is available.
- No role table or role field is implemented. Every authenticated user has the same application-level capabilities.

---

## 1. Project Overview

### Problem and need

The project is an operational decision-support system for disaster coordinators. It combines disaster reporting, weather and infrastructure enrichment, impact estimation, resource planning, warehouse inventory, responder assignment, route planning, shelters, notifications, analytics, and translations in one application.

The system addresses the delay and fragmentation that occur when coordinators must gather weather data, estimate affected populations, inspect inventory, decide on supplies, assign teams, and communicate routes manually.

### Primary objectives

1. Record disaster incidents with latitude, longitude, magnitude, disaster type, and affected population.
2. Automatically enrich reports with current weather and a 25 km infrastructure score.
3. Predict a numerical impact score.
4. Convert impact and population into three-day resource requirements.
5. Reserve inventory from the nearest warehouses and preserve reservation state in PostgreSQL.
6. Assign teams and volunteers.
7. Provide route geometry and ETA from OSRM.
8. Reroute active vehicles after road-risk reports.
9. Recommend shelters and allocate available capacity.
10. Provide analytics, notifications, lifecycle tracking, and Indic localization.

### Intended users

- Disaster response coordinators.
- Warehouse or logistics operators.
- Responder-team coordinators.
- Field responders.
- Volunteers.
- Emergency analysts.

The implemented code does not distinguish these users by role. It has only authenticated users and shared operations.

### Real-world use cases

- Recording floods, earthquakes, cyclones, droughts, and wildfires.
- Estimating whether an incident requires a high-severity response.
- Reserving food, water, medical kits, tents, blankets, teams, ambulances, boats, and helicopters.
- Selecting nearby warehouses.
- Monitoring responder position in a simulation.
- Reporting flood, damaged bridges, blocked roads, or unsafe areas.
- Recommending shelters and identifying waiting evacuees.
- Producing incident trends and priority queues.

### Difference from a conventional system

A conventional ticketing or GIS system might only store incidents. This project attempts to connect incident intake with live weather, a trained impact model, rule-based resource planning, database-backed inventory reservation, OSRM routing, shelters, responder tracking, and translations.

Several functions are simulations or demos rather than production integrations:

- Vehicle movement is advanced by API calls or polling.
- Rerouting is based on risk waypoints, not a real road closure graph.
- Inventory allocation deducts database stock, but no real warehouse system is connected.
- Shelter records come from a static Parquet extract.
- Volunteer assignment is a nearest-distance heuristic.

### Simple application summary

A coordinator logs in, creates a report, and the backend fetches current weather and counts nearby infrastructure. The coordinator asks for a prediction, receives an impact score and resource plan, reserves stock, assigns teams, opens the live map, and can simulate movement or report a road risk. React displays the operation and polls REST endpoints for updates. PostgreSQL preserves reports and operational state.

---

## 2. Complete Technology Stack

| Area | Actual technology | Use in the project | Why used | Common alternatives |
|---|---|---|---|---|
| Frontend framework | React 18 | Single-page command-center UI | Component-based interactive UI | Angular, Vue, Svelte |
| Language | TypeScript | Frontend types and API models | Compile-time type checking | JavaScript |
| Build tool | Vite 6 | Development server and production bundling | Fast frontend tooling | Webpack, Parcel |
| Routing | React Router 7 | Protected pages and report detail routes | Browser navigation | TanStack Router |
| UI icons | Lucide React | Navigation and status icons | Lightweight SVG icons | Material Symbols |
| Mapping | React Leaflet / Leaflet 1.9 | Incident, warehouse, shelter, and vehicle maps | Interactive geospatial UI | MapLibre, Google Maps, OpenLayers |
| Styling | CSS | `styles.css` and design tokens | Custom responsive UI | Tailwind, Bootstrap |
| Backend framework | FastAPI | REST API, schemas, OpenAPI, auth dependencies | Async-ready typed API framework | Django REST Framework, Flask |
| Server | Uvicorn | Local ASGI server | Runs FastAPI | Gunicorn with Uvicorn workers |
| Language | Python | Backend and data science | Unified API and ML ecosystem | Java, Go |
| Database | PostgreSQL | Reports, users, stock, teams, routes, notifications | Relational transactional storage | MySQL, SQL Server |
| ORM | SQLAlchemy 2 | Declarative models and database sessions | Typed ORM with PostgreSQL support | SQLModel, Django ORM |
| PostgreSQL driver | psycopg 3 | SQLAlchemy PostgreSQL connection | PostgreSQL protocol and prepared statements | asyncpg |
| Configuration | Pydantic Settings | `.env` configuration | Validated settings | python-decouple, Dynaconf |
| Authentication | PyJWT + HTTP Bearer | JWT access and logout revocation | Stateless bearer authentication | FastAPI OAuth2, Keycloak, Auth0 |
| Password hashing | pwdlib Argon2 | Password storage | Memory-hard password hashing | bcrypt, scrypt |
| ML serialization | Joblib | Load/dump pipeline | Portable Python object serialization | Pickle, ONNX, MLflow |
| ML framework | XGBoost | Best selected impact regressor | Nonlinear boosted trees | LightGBM, CatBoost |
| ML comparison | scikit-learn | Linear, Ridge, Lasso, tree, gradient, and extra-tree models | Evaluation and preprocessing | H2O, XGBoost-only pipeline |
| Tabular data | pandas | Datasets and inventory | CSV/Parquet operations | Polars, Spark |
| Numerical arrays | NumPy | Data generation and calculations | Vector operations | PyTorch tensors |
| Parquet | PyArrow | Reading/writing shelter dataset | Columnar storage | DuckDB, FastParquet |
| HTTP | Requests | Open-Meteo, Overpass, and OSRM | Simple synchronous API calls | HTTPX, AIOHTTP |
| Geospatial | Haversine and coordinates | Distance and warehouse sorting | Self-contained distance calculation | GeoPy, PostGIS |
| OSM data | Overpass API | Facility counts | OpenStreetMap query service | Google Places, HERE |
| Routing | OSRM public router | Road routes and ETA | Free public routing API | Google Routes, Valhalla, GraphHopper |
| Weather | Open-Meteo | Live current conditions and historical notebook weather | Public/no-key weather API | Meteostat, AccuWeather |
| Earthquakes | USGS FDSN | Notebook data collection | Official earthquake event API | EMSC |
| Disaster alerts | GDACS | Notebook disaster dataset | Global disaster feed | ReliefWeb |
| Population | WorldPop | Notebook raster population enrichment | Open population raster | NASA SEDAC, census datasets |
| Visualization | Matplotlib | Notebook plots | Exploratory plots | Plotly, Seaborn |
| Translation runtime | IndicTrans2, Transformers, Torch | Cache-miss UI/API translation | Local Indic translation | Google Translate, Azure AI Translator |
| Translation processing | IndicTransToolkit/SentencePiece | Indic preprocessing/tokenization | Indic-specific sequence processing | Hugging Face processors |
| Testing | pytest + pytest.ini | Declared but no project tests exist | Backend test framework | unittest, Testinfra |
| API testing dependency | HTTPX | Available for TestClient/integration tests | HTTP requests | Requests |

### Stack summary

```text
React 18 + TypeScript + Vite + Leaflet
                 |
                 | JSON / Bearer JWT / polling
                 v
FastAPI + Pydantic + SQLAlchemy
       |          |          |
       v          v          v
   PostgreSQL   XGBoost     External APIs
                  |         Open-Meteo
                  |         OpenStreetMap Overpass
                  |         OSRM
                  v
              Dataset and resources
```

---

## 3. System Architecture

### Overall architecture

```mermaid
flowchart LR
    U[Coordinator / responder] --> FE[React + TypeScript SPA]
    FE -->|REST JSON| API[FastAPI application]
    API --> AUTH[JWT dependency]
    API --> DB[(PostgreSQL)]
    API --> ML[Joblib XGBoost pipeline]
    API --> WEATHER[Open-Meteo]
    API --> OSM[Overpass API]
    API --> OSRM[Public OSRM]
    API --> INV[CSV seed -> WarehouseStock]
    API --> SHELTER[Shelter Parquet]
    API --> I18N[IndicTrans2 cache]
    API --> SSE[SSE update stream]
    SSE --> FE
    DB --> API
```

The frontend does not directly call external APIs. Browser requests go through FastAPI for report enrichment and route planning.

### Frontend-to-backend communication

```mermaid
sequenceDiagram
    actor User
    participant React
    participant Fetch as api.request
    participant FastAPI
    participant DB
    User->>React: Submit form or click action
    React->>Fetch: API call with Bearer token and Accept-Language
    Fetch->>FastAPI: HTTP JSON request
    FastAPI->>DB: SQLAlchemy session operations
    DB-->>FastAPI: Model or rows
    FastAPI-->>Fetch: Pydantic response JSON
    Fetch-->>React: Typed Promise result
    React-->>User: Page or loading/error state
```

API code is centralized in `frontend/src/api.ts`. Session tokens are stored in `localStorage` under a project key. A 401 dispatches `responda:session-expired`, clearing the session.

### Backend-to-database communication

```mermaid
flowchart TD
    R[Router] --> D[Depends get_db]
    D --> S[SQLAlchemy Session]
    S --> E[ORM models]
    E --> P[(PostgreSQL)]
    P --> E
    E --> SC[Pydantic response schema]
    SC --> J[JSON response]
```

`engine = create_engine(database_url, pool_pre_ping=True)` is configured in `backend/app/database.py`. Sessions are created per dependency and closed after the request.

### ML prediction pipeline

```mermaid
flowchart LR
    U[Report inputs] --> W[Open-Meteo]
    U --> P[Population-density proxy]
    U --> O[Overpass infrastructure count]
    W --> WS[WeatherScore]
    U --> DF[Feature frame]
    WS --> DF
    P --> DF
    O --> DF
    DF --> SC[StandardScaler]
    SC --> X[XGBoostRegressor]
    X --> I[Impact score]
    I --> RULE[Three-day resource formulas]
    RULE --> DB[Database reservation]
```

The actual model feature order is `[Magnitude, WeatherScore, WindSpeed, PopulationDensity, InfrastructureScore]`.

### Disaster response and resource allocation pipeline

```mermaid
flowchart TD
    A[Create report] --> B[Weather + infrastructure enrichment]
    B --> C[Persist DisasterReport]
    C --> D[Run XGBoost prediction]
    D --> E[Save impact score]
    E --> F[Calculate requirements]
    F --> G[Lock operational stock rows]
    G --> H[Sort warehouses by Haversine distance]
    H --> I[Reserve nearest stock]
    I --> J{Shortage?}
    J -->|No| K[Complete reservation]
    J -->|Yes| L[Try next warehouse]
    L --> M[Partial reservation]
    K --> N[Assign team and vehicle]
    M --> N
    N --> O[OSRM route and ETA]
    O --> P[Road risk or polling]
```

---

## 4. Complete Application Workflow

### A. User registration and login

**Starting point:** `AuthShell` in `frontend/src/App.tsx:167`.

- Register: `POST /api/v1/auth/register`.
- Login: `POST /api/v1/auth/login`.
- Backend: `backend/app/routers/auth.py:16` and `:32`.
- Password: Argon2 via `pwdlib` in `backend/app/security.py:12`.
- JWT: `create_access_token` creates `sub`, `jti`, and `exp`, in `backend/app/security.py:20`.
- Session: Frontend stores token and user in `localStorage`.
- Logout: `POST /api/v1/auth/logout` adds the JWT `jti` to `revoked_tokens`.
- Protected requests: `HTTPBearer` validates signature, expiration, revocation, and user existence in `backend/app/dependencies.py:16`.

The frontend treats logout as local session removal and does not necessarily call the backend logout endpoint. `signOut` in `App.tsx` only clears state/localStorage, although `api.logout` exists.

### B. Disaster report submission

- Frontend: `CreateReport`.
- Endpoint: `POST /api/v1/disaster-reports`.
- Router: `backend/app/routers/disaster_reports.py:68`.
- Pydantic input: `DisasterReportCreate`.
- Validated disaster types are in `schemas.py`; use canonical lowercase names.
- Duplicate check: same disaster type, within 30 minutes, within 2 km, and magnitude difference no greater than 0.5, in `duplicate_report_service.py`.
- Weather: synchronous Open-Meteo request.
- Failure behavior: if weather data is unavailable, report creation fails with 503.
- Infrastructure: Overpass request; failure becomes a neutral score of 0.5.
- Database: `disaster_reports` plus initial `reported` lifecycle event.

### C. Weather data enrichment

- Open-Meteo URL: `https://api.open-meteo.com/v1/forecast`.
- Parameters: `temperature_2m`, `relative_humidity_2m`, `precipitation`, `wind_speed_10m`.
- Timeout: 10 seconds.
- Stored: temperature, humidity, rainfall, wind speed, and calculated weather score.
- Formula: clamped temperature/50, humidity/100, and rainfall/50, averaged and rounded to six decimals.

### D. Geospatial data collection

- Live coordinates come directly from report input.
- Population density is not raster-derived at runtime; it is affected population divided by a π × 25² km² area.
- Infrastructure count comes from Overpass for hospitals, clinics, schools, and fire stations inside 25 km.
- Infrastructure score is `min(count / 50, 1)`.
- Notebook geospatial enrichment uses WorldPop and OSM but does not feed live reports from those notebook files.

### E. Disaster severity or impact prediction

- Endpoint: `POST /api/v1/disaster-reports/{report_id}/predict`.
- Stored report features are sent in exact order to `model_service.predict_impact`.
- The lru-cached model loads `notebooks/impact_prediction_model.pkl`.
- The model pipeline standardizes five numerical features and runs XGBoost.
- The score is stored in `predicted_impact_score`.
- A severe notification is created at or above 70.
- Volunteer assignment is performed immediately.

### F. Resource requirement estimation

- Service: `resource_planning_service.calculate_requirements`.
- Requirements cover ten resources, although the final physical weight excludes trucks themselves.
- Severity multiplier is 1.25 at impact >=70.
- Population split: 27% children, 60% adults, 13% elderly.
- Three-day food and water rules are applied.

### G. Warehouse selection

- Operational warehouses are seeded into `warehouse_stock` from `datasets/inventory.csv`.
- All candidates are sorted with Haversine distance from the disaster.
- The nearest warehouse is reported first.
- The real report allocation uses database stock and row locking, not the standalone CSV simulation.

### H. Inventory allocation

- Endpoint: `POST /api/v1/disaster-reports/{report_id}/allocate`.
- Existing active reservation is reused; otherwise `create_reservation` creates a reserved transaction.
- Candidates are distance-sorted per resource.
- Available quantity is decremented for every allocation item.
- Shortages remain as shortage values.
- Cancellation or return restores stock.
- There is no batch rollback method in the report allocation router if a later resource error occurs after earlier changes.

### I. Responder and volunteer coordination

- Volunteers are registered and available/busy status is tracked.
- Prediction assigns a percentage of available volunteers nearest to the report:
  - score <=30: 25%,
  - 31–70: 50%,
  - >70: all.
- A retry of prediction preserves the first assignment.
- 50 demo responder teams and 200 demo volunteers are generated for a signed-in user when team listing is called.
- Responder-team assignment is endpoint-driven and requires team status `available`.

### J. Route optimization and dispatch

- Route service chooses the nearest warehouse from the inventory CSV, or a team origin for team assignment.
- OSRM returns distance, duration, and GeoJSON geometry.
- ETA is now + route duration.
- If OSRM fails, route distance is straight-line Haversine and speed is assumed 50 km/h for the report route.
- Team assignment assumes 45 km/h for ETA.

### K. Road blockage and detour handling

- Deployed teams report active risks through `POST /api/v1/disaster-reports/{report_id}/road-risks`.
- Simulated roadblocks are generated at the vehicle location.
- `reroute_active_vehicles` recalculates routes from each vehicle’s current position to the incident.
- A risk contributes a waypoint only if the detour check says it lies within 120% of direct Haversine distance.
- It adds an offset coordinate of longitude +0.12 and latitude +0.12; this is a heuristic, not true map-matched road avoidance.
- The route is stored in `vehicle_tracking`.
- Subsequent route calls use the active vehicle geometry and remaining ETA.

### L. Shelter recommendation and capacity management

- Endpoint: `GET /api/v1/disaster-reports/{report_id}/shelters`.
- Reads `datasets/shelter_infrastructure.parquet`.
- Sorts 25 km or other static shelter records by Haversine distance.
- For each shelter, capacity is used until the affected population is fully allocated.
- Shelter records are static and allocations are not persisted to the database.

### M. Notification and real-time updates

- Notifications are persisted and can be marked read.
- The backend has an SSE stream at `/api/v1/updates/stream` with per-user in-memory queues and 15-second heartbeats.
- The frontend does not use `EventSource`. `GlobalNotifications` and dashboard polling call REST endpoints every five seconds.
- Vehicle polling also advances simulation by 2% per request in `GET /vehicle-tracking`, while a manual tick endpoint advances 15%.
- SSE queues are lost on server restart and are not shared across multiple workers.

### N. Multilingual localization

- Locale resolution uses `lang` query override or `Accept-Language`, then falls back to English.
- `i18n.py` has five strongly precomputed static message mappings.
- `translation_service.py` has a database and memory cache.
- A static catalog is persisted to `translation_keys`.
- Missing translations are generated in batches through local IndicTrans2.
- Non-English English source text for API errors is dynamic and cache-backed.
- Missing local model files return 503 from translation bundle requests.
- English returns source text without model loading.

---

## 5. Machine Learning Deep Dive

### Exact algorithm

The notebook compares eight regressors and saves the model with the highest test R²:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Extra Trees Regressor
- XGBRegressor

The serialized artifact is an `sklearn.pipeline.Pipeline`:

```text
ColumnTransformer
  - StandardScaler for five numeric features
  - OneHotEncoder for an empty categorical list
XGBRegressor
```

The actual XGBoost parameters found in the artifact and notebook are:

- `n_estimators=300`
- `learning_rate=0.05`
- `max_depth=5`
- `objective="reg:squarederror"`
- `random_state=42`
- `n_jobs=-1`

### Regression approach

This is supervised single-target regression. The target is `ImpactScore`.

The notebook feature list is:

1. `Magnitude`
2. `WeatherScore`
3. `WindSpeed`
4. `PopulationDensity`
5. `InfrastructureScore`

The target is continuous. `DisasterType`, depth, latitude, longitude, and raw weather values are not direct model features in the final pipeline.

### Training dataset

The notebook reads `datasets/final_disaster_dataset_engineered.csv`, which contains 2,374 rows and 25 columns at inspection. The final model data had no missing values in the output.

Dataset sources:

- USGS for earthquake events.
- GDACS for global disasters.
- Open-Meteo archive for historical weather.
- WorldPop for population.
- Overpass-derived infrastructure counts.

The live backend has no direct training workflow; only the checked-in notebook creates or retrains the model.

### Preprocessing

- Numeric features pass through `StandardScaler`.
- The notebook defines an empty categorical feature list, so no disaster type is encoded.
- Training uses an 80/20 shuffle split with `random_state=42`.
- Final model loading receives numeric values in a pandas `DataFrame` in the exact trained column order.

### Target construction

The Feature Engineering notebook constructs `ImpactScore` as:

```text
ImpactScore =
    Magnitude * 10
    + log1p(PopulationDensity) * 3
    + Rainfall * 0.5
    + WindSpeed * 0.2
```

It then clips the lower bound at zero.

This means the target is not an independently measured ground-truth disaster impact score; it is a derived rule formula.

### Notebook evaluation metrics

The notebook stored output showed:

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| XGBoost | 0.349578 | 0.532012 | 0.994727 |
| Gradient Boosting | 0.406425 | 0.538678 | 0.994594 |
| Extra Trees | 0.478285 | 0.757002 | 0.989324 |
| Random Forest | 0.517648 | 0.788104 | 0.988721 |
| Decision Tree | 0.890982 | 1.322616 | 0.967411 |
| Linear Regression | 4.503935 | 5.246798 | 0.487144 |
| Ridge Regression | 4.503815 | 5.246884 | 0.487127 |
| Lasso Regression | 4.733630 | 5.636307 | 0.408171 |

These metrics describe a single stored notebook run and should not be presented as externally validated production accuracy.

### Mathematical interpretation

- Linear regression minimizes squared residuals:
  `L = Σ(y_i - ŷ_i)²`.
- Ridge adds `λΣβ_j²`; Lasso adds `λΣ|β_j|`.
- Tree models partition feature space and predict leaf averages.
- Gradient boosting fits successive trees to residuals.
- XGBoost minimizes regularized squared-error loss for regression.
- MAE is `Σ|y - ŷ| / n`.
- MSE is `Σ(y - ŷ)² / n`.
- RMSE is `sqrt(MSE)`.
- R² is `1 - SSE/SST`.

XGBoost uses a nonlinear ensemble of 300 trees with depth 5 and learning rate 0.05.

### Feature importance

The stored notebook output reports:

| Feature | Importance |
|---|---:|
| PopulationDensity | 0.605699 |
| Magnitude | 0.346287 |
| WindSpeed | 0.043692 |
| WeatherScore | 0.002449 |
| InfrastructureScore | 0.001873 |

These are XGBoost gain/importance-style values as serialized in the notebook, not causal effects.

### Serialization and loading

`load_model()` uses `functools.lru_cache` and `joblib.load`. The model path is resolved as `notebooks/impact_prediction_model.pkl`.

The model artifact was verified as present (673,074 bytes). Loading it in the current backend virtual environment emitted scikit-learn inconsistent-version warnings: the artifact was created by scikit-learn 1.7.2 and the environment currently contains 1.9.1. This is a version compatibility and reproducibility risk.

### Hypothetical prediction example

Assume, clearly as illustrative values:

- Magnitude: 6.2
- WeatherScore: 0.48
- WindSpeed: 22 km/h
- PopulationDensity: 1.4 people/km²
- InfrastructureScore: 0.35

The backend would build these values in the exact feature order and return a model-produced `predicted_impact_score`. The actual number cannot be claimed here without executing a controlled model call. The resource rules would compare it to 70 only after receiving the model result.

### ML limitations

- The target formula is deterministic, making 0.99 R² easy to obtain.
- Raw rainfall is absent from model features even though it appears in target construction.
- WeatherScore, rainfall, wind speed, and population density are correlated to the target through historical feature engineering.
- Random shuffle split can leak highly similar events if events share datasets or locations.
- No temporal split, cross-validation, or geographic holdout is demonstrated.
- No disaster-type feature is used.
- No confidence interval or uncertainty is returned.
- The notebook does not show a reproducible environment lockfile or metrics from a hidden external test set.
- No model monitoring or drift detection exists.
- The live backend does not validate model output against a reasonable range.

---

## 6. Disaster Impact Prediction

### Live model inputs

| Feature | Source |
|---|---|
| Magnitude | User report |
| WeatherScore | Open-Meteo temperature/humidity/rainfall formula |
| WindSpeed | Open-Meteo current wind |
| PopulationDensity | affected_population / (π × 25²) |
| InfrastructureScore | Overpass count / 50, capped at 1 |

### Impact score interpretation

The backend does not use a formal published score band everywhere consistently:

- Resource rule: severe only when `impact_score >= 70`.
- Volunteer assignment: low <=30, moderate <=70, high otherwise.
- Analytics: high >=70, moderate >=31, low <=30.
- Other frontend status labels may vary.

The impact score is primarily ML-generated in the live report flow. Before prediction, analytics uses a separate rule-based estimate. The estimate is:

```text
min(magnitude/15, 1) * 40
+ min(log10(max(population,1))/7,1) * 35
+ min(max(weather_score,0),1) * 25
```

This estimate is used by analytics only when `predicted_impact_score` is null.

### Impact-to-resource influence

Only one implemented resource decision depends directly on impact:

- Food and water are multiplied by 1.25 at score >=70.
- Medical kits and blankets use the same severity multiplier.
- Helicopters are required only at score >=70.
- Volunteer assignment uses severity bands.
- Analytics severity and priority use the score.

Shelter needs depend on affected population directly, not on impact score.

---

## 7. Resource Allocation Algorithm

The guide and code agree on formulas, but inventory handling differs:

- Guide's standalone allocation operates against `inventory.csv` as a simulation.
- Report allocation uses `warehouse_stock` seeded from the CSV and decrements database stock.
- The manual allocation endpoint also uses CSV data directly.

### Formula table

| Resource | Formula |
|---|---|
| Food Packets | `ceil(P × 3 × 3 × M)` |
| Water Bottles | `ceil(P × 5 × 3 × M)` |
| Medical Kits | `ceil((0.10C + 0.05A + 0.15E) × M)` |
| Blankets | `ceil(P × M)` |
| Temporary Tents | `ceil(P / 5)` |
| Rescue Teams | `ceil(P / 250)` |
| Ambulances | `ceil(critical_patients / 4)` |
| Boats | `ceil(P / 5000)` for flood, otherwise 0 |
| Helicopters | `ceil(critical_patients / 400)` if score >=70 |
| Trucks | `ceil(total_supply_weight_kg / 8000)` |

Population split:

```text
C = 27%P
A = 60%P
E = 13%P
critical_patients = ceil(5%P)
M = 1.25 if impact >=70 else 1.0
```

Truck weight:

```text
0.5 × Food
+ 1.0 × Water
+ 0.3 × Medical
+ 2.5 × Blankets
+ 20.0 × Tents
```

### Warehouse allocation

For each resource independently:

1. Sort warehouse records by Haversine distance.
2. Take `min(required_remaining, available_quantity)`.
3. Subtract quantity from stock.
4. Continue to the next warehouse.
5. Return allocated, shortage, and supply lines.
6. Mark overall status `Complete` or `Partial`.

### Hypothetical resource example

Assume 10,000 affected people and illustrative impact score 75.

- Critical patients: `ceil(500)=500`.
- M = 1.25.
- Food: `ceil(10,000 × 9 × 1.25)=112,500`.
- Water: `ceil(10,000 × 15 × 1.25)=187,500`.
- Children/adults/elderly are 2,700/6,000/1,300.
- Medical kits: `ceil((270 + 300 + 195) × 1.25)=956`.
- Blankets: `ceil(12,500)=12,500`.
- Tents: `ceil(2,000)=2,000`.
- Rescue teams: `ceil(40)=40`.
- Ambulances: `ceil(500/4)=125`.
- Helicopters: `ceil(500/400)=2` only for impact >=70.
- For a flood, boats: `ceil(10,000/5,000)=2`.
- Truck weight:
  - Food 56,250 kg
  - Water 187,500 kg
  - Medical 286.8 kg
  - Blankets 31,250 kg
  - Tents 40,000 kg
  - Total 315,286.8 kg
  - Trucks 40

These are hypothetical calculations based on the exact formulas.

### Shortage and persistent stock behavior

- Standalone allocation returns shortage.
- Report reservation records only allocated quantities; shortage is derived during response generation.
- Active reservations prevent a newly calculated allocation from replacing the existing reservation.
- Cancelled or returned reservations restore stock.
- Database stock is mutated but CSV inventory is not.

---

## 8. Geospatial Analytics and Route Optimization

### Technologies actually used

- Latitude/longitude are stored as floats.
- `haversine_distance_km` uses a 6,371 km Earth radius.
- OSRM receives `longitude,latitude` coordinate pairs.
- OpenStreetMap Overpass returns facility elements.
- Leaflet and React Leaflet display route geometry and markers.
- Google Maps loading code exists as an optional frontend helper but route geometry itself comes from OSRM.

### OSRM behavior

Request:

```text
GET https://router.project-osrm.org/route/v1/driving/{coordinates}
parameters: overview=full, geometries=geojson
```

The returned response supplies:

- `distance` in meters,
- `duration` in seconds,
- `geometry` in GeoJSON.

On success the backend converts them to kilometers and minutes. On failure it uses Haversine distance, 50 km/h, and a direct two-point LineString.

### Road-risk behavior

1. A deployed team submits a risk with coordinates and type.
2. The risk is stored as active.
3. All unfinished vehicles for that report are rerouted.
4. Each route starts at the vehicle's current latitude/longitude.
5. Active risks are considered as offset waypoints when they are near the direct route.
6. OSRM calculates a new route.
7. Vehicle progress resets to zero and reroute count increments.
8. ETA is recalculated from remaining route distance and speed.

This is a simulation-oriented detour heuristic, not a guaranteed blocked-road exclusion. OSRM is not given a formal avoid-polygons or avoid-edges parameter.

### Sample route workflow

1. Incident at 13.08°N, 80.27°E.
2. `plan_route` loads the CSV warehouse rows.
3. It finds the nearest warehouse by Haversine distance.
4. OSRM returns road distance and geometry.
5. A team is assigned and its origin is the nearest database warehouse stock location.
6. `VehicleTracking` records initial geometry and ETA.
7. Polling advances the marker along route coordinates.
8. A road risk is submitted at the current location.
9. Route recalculates from that location to the incident.
10. The frontend refreshes the vehicle and route data.

---

## 9. External API Integrations

### Open-Meteo

- Purpose: current report weather.
- Live URL: `api.open-meteo.com/v1/forecast`.
- Parameters: latitude, longitude, current weather variables.
- Extracted: temperature, humidity, precipitation, wind.
- Used: stores report values and calculates WeatherScore.
- Authentication: no key shown.
- Error handling: 503 for report creation on missing weather.
- Limitations: public availability/rate limits, 10-second timeout.

Notebook-only historical use: `archive-api.open-meteo.com/v1/archive` with per-event dates.

### OpenStreetMap Overpass

- Purpose: count hospitals, clinics, schools, and fire stations.
- Method: HTTP POST to `overpass-api.de/api/interpreter`.
- Radius: 25 km.
- Extracted: `elements` count.
- Used: InfrastructureScore.
- Error handling: neutral 0.5 fallback.
- Limitations: public server rate limits, 20-second timeout, shared infrastructure.

### OSRM

- Purpose: route geometry, distance, duration.
- URL: public `router.project-osrm.org`.
- Used: report route and team vehicle route.
- Authentication: no key in code.
- Error handling: direct-Haversine fallback.
- Limitations: public availability, no guaranteed service, no production routing policy.

### USGS

- Notebook-only in this repository.
- Endpoint: `earthquake.usgs.gov/fdsnws/event/1/query`.
- Extracted: magnitude, coordinates, depth, time.
- Saved in `datasets/earthquake_data.csv`.
- Not used by the live FastAPI backend for automatic report creation.

### GDACS

- Notebook-only.
- Uses an RSS feed and/or GeoJSON search feed.
- Extracted: event ID, disaster type, alert/severity, coordinates, title, and link.
- Saved in `gdacs_data.csv`.
- Not called by live backend endpoints.

### WorldPop

- Notebook-only.
- Uses WorldPop catalogue and 2020 India population raster.
- Extracted: population sum or pixel value around events.
- Saved in population and engineered datasets.
- Not used live: runtime population density is a simple proxy.

### Other external resources

- Google Maps helper code exists in the frontend for external directions and loading, but no API key is required by OSRM route data. Its key handling is optional.
- IndicTrans2 is a local model, not an external API, after explicit download.

---

## 10. Database Architecture

### Tables

| Table | Purpose |
|---|---|
| `users` | Accounts |
| `revoked_tokens` | Logged-out JWT IDs |
| `translation_keys` | English translation source keys |
| `translation_values` | Cached non-English values |
| `disaster_reports` | Incident and prediction data |
| `disaster_lifecycle_events` | Status timeline |
| `notifications` | Persisted alerts |
| `warehouse_stock` | Operational inventory |
| `resource_reservations` | Reservation headers |
| `resource_reservation_items` | Reservation-to-stock quantities |
| `responder_teams` | Response teams |
| `team_members` | Team/volunteer membership |
| `incident_team_assignments` | Team-to-disaster assignment |
| `vehicle_tracking` | Simulated vehicle/GPS state |
| `road_risk_reports` | Road obstruction reports |
| `volunteers` | Coordinator volunteer registry |
| `volunteer_assignments` | Volunteer-to-report assignments |
| `disaster_knowledge_entries` | Operational guidance |
| `knowledge_recommendation_feedback` | Recommendation ratings |

### ER diagram

```mermaid
erDiagram
    USERS ||--o{ DISASTER_REPORTS : owns
    USERS ||--o{ REVOKED_TOKENS : revokes
    USERS ||--o{ DISASTER_LIFECYCLE_EVENTS : creates
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ RESOURCE_RESERVATIONS : owns
    USERS ||--o{ RESPONDER_TEAMS : creates
    USERS ||--o{ INCIDENT_TEAM_ASSIGNMENTS : assigns
    USERS ||--o{ VOLUNTEERS : owns
    USERS ||--o{ DISASTER_KNOWLEDGE_ENTRIES : creates

    DISASTER_REPORTS ||--o{ DISASTER_LIFECYCLE_EVENTS : has
    DISASTER_REPORTS ||--o{ NOTIFICATIONS : causes
    DISASTER_REPORTS ||--o{ RESOURCE_RESERVATIONS : reserves
    DISASTER_REPORTS ||--o{ INCIDENT_TEAM_ASSIGNMENTS : receives
    DISASTER_REPORTS ||--o{ VEHICLE_TRACKING : tracks
    DISASTER_REPORTS ||--o{ ROAD_RISK_REPORTS : receives
    DISASTER_REPORTS ||--o{ VOLUNTEER_ASSIGNMENTS : receives
    DISASTER_REPORTS ||--o{ KNOWLEDGE_RECOMMENDATION_FEEDBACK : receives

    RESOURCE_RESERVATIONS ||--o{ RESOURCE_RESERVATION_ITEMS : contains
    WAREHOUSE_STOCK ||--o{ RESOURCE_RESERVATION_ITEMS : supplies

    RESPONDER_TEAMS ||--o{ TEAM_MEMBERS : contains
    VOLUNTEERS ||--o{ TEAM_MEMBERS : joins
    RESPONDER_TEAMS ||--o{ INCIDENT_TEAM_ASSIGNMENTS : assigned

    TRANSLATION_KEYS ||--o{ TRANSLATION_VALUES : translated
    DISASTER_KNOWLEDGE_ENTRIES ||--o{ KNOWLEDGE_RECOMMENDATION_FEEDBACK : rated
```

### Relationships and constraints

- Most ownership foreign keys use `ON DELETE CASCADE`.
- Unique constraints prevent duplicate warehouse stock entries, team membership, vehicle tracking per report/team, and locale translation values.
- Translation value uniqueness is `(translation_key_id, locale)`.
- Warehouse stock uniqueness is `(warehouse_id, resource)`.
- User email and team number are unique.
- Vehicle tracking is unique by `(report_id, team_id)`.
- No explicit SQLAlchemy `relationship()` objects are declared; code mostly loads rows with `db.get` or `select`.

### Initialization

Application startup calls:

- `Base.metadata.create_all(bind=engine)`.
- A lightweight forward migration adds missing vehicle-tracking columns.
- `seed_warehouse_stock` imports inventory once.
- `ensure_catalog` persists English UI translation keys.

No versioned migration framework such as Alembic is present.

### Seed data

- Warehouse stock is seeded from `datasets/inventory.csv`.
- 50 demo teams and 200 demo volunteers are generated lazily after team listing.
- Translation keys are seeded during startup.

### Transaction handling

Most route functions commit explicitly. Dependency sessions close after requests. Inventory reservations use `SELECT ... FOR UPDATE` on operational stock. The row locking is implemented in `create_reservation`.

Weaknesses:

- No retry for concurrent update conflicts.
- No migration history.
- No database-level role or status check constraints.
- No explicit isolation-level policy.

---

## 11. Backend API Documentation

Protected endpoints require `Authorization: Bearer <access_token>`.

### Authentication

| Method | Endpoint | Purpose | Body |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Create account | email, full_name, password |
| POST | `/api/v1/auth/login` | Get JWT | email, password |
| POST | `/api/v1/auth/logout` | Revoke JWT | None |

### Users

| Method | Endpoint | Purpose | Body |
|---|---|---|---|
| GET | `/api/v1/users/me` | Get profile | None |
| PATCH | `/api/v1/users/me` | Update name | full_name |

### Predictions and allocation

| Method | Endpoint | Purpose | Body |
|---|---|---|---|
| POST | `/api/v1/predictions/impact` | Predict from supplied features | Magnitude, WeatherScore, WindSpeed, PopulationDensity, InfrastructureScore |
| POST | `/api/v1/resource-allocation` | Allocate requested quantities against CSV | latitude, longitude, required_resources |
| POST | `/api/v1/disaster-reports/{id}/predict` | Predict and save stored report | None |
| POST | `/api/v1/disaster-reports/{id}/allocate` | Calculate and reserve resources | None |

### Disaster reports

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/disaster-reports` | Create report and enrich weather |
| GET | `/api/v1/disaster-reports` | List current-user history |
| GET | `/api/v1/disaster-reports/{id}` | Get owned report |
| GET | `/api/v1/disaster-reports/{id}/timeline` | Lifecycle events |
| PATCH | `/api/v1/disaster-reports/{id}/status` | Add lifecycle status |
| GET | `/api/v1/disaster-reports/{id}/route` | Route and ETA |
| GET | `/api/v1/disaster-reports/{id}/shelters` | Shelter recommendations |

### Reservations and inventory

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/warehouses` | Warehouse and operational inventory |
| GET | `/api/v1/operational-stock` | Flat stock records |
| POST | `/api/v1/disaster-reports/{id}/reservations` | Create reservation |
| GET | `/api/v1/disaster-reports/{id}/reservations` | List report reservations |
| PATCH | `/api/v1/disaster-reports/{id}/reservations/{reservation_id}` | Change reservation status |

### Teams and tracking

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/responder-teams` | Create team |
| GET | `/api/v1/responder-teams` | List teams |
| POST | `/api/v1/disaster-reports/{id}/teams` | Assign team |
| GET | `/api/v1/disaster-reports/{id}/teams` | List assignments |
| PATCH | `/api/v1/disaster-reports/{id}/teams/{assignment_id}` | Update assignment |
| GET | `/api/v1/disaster-reports/{id}/vehicle-tracking` | List and auto-advance vehicle state |
| POST | `/api/v1/disaster-reports/{id}/vehicle-tracking/simulate` | Start vehicle simulation |
| POST | `/api/v1/disaster-reports/{id}/vehicle-tracking/tick` | Advance by 15% |
| PATCH | `/api/v1/disaster-reports/{id}/vehicle-tracking/{tracking_id}/telemetry` | Update speed/location |
| POST | `/api/v1/disaster-reports/{id}/vehicle-tracking/simulate-roadblock` | Simulate roadblock |
| POST | `/api/v1/disaster-reports/{id}/road-risks` | Submit real risk |
| GET | `/api/v1/disaster-reports/{id}/road-risks` | List risks |
| PATCH | `/api/v1/disaster-reports/{id}/road-risks/{risk_id}` | Change risk status |

### Notifications and live updates

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/notifications` | List notifications |
| PATCH | `/api/v1/notifications/{notification_id}/read` | Mark read |
| GET | `/api/v1/updates/stream` | SSE stream |

### Analytics and knowledge

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/analytics/trends` | Trend analytics |
| GET | `/api/v1/analytics/priority-queue` | Ranked incidents |
| POST | `/api/v1/knowledge-base` | Create guidance |
| GET | `/api/v1/knowledge-base` | List/search guidance |
| GET | `/api/v1/disaster-reports/{id}/recommendations` | Recommendations |
| POST | `/api/v1/disaster-reports/{id}/recommendations/{entry_id}/feedback` | Submit rating |

### Localization

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/i18n/languages` | Supported locale list |
| GET | `/api/v1/i18n/status` | Indic model file status |
| GET | `/api/v1/i18n/bundle` | Static UI bundle |

### Lifecyle

Application startup creates tables and seed data. CORS allows localhost ports 3000, 5173, and 5174. HTTP exceptions are localized. Pydantic validates request bodies and responses. A single `/health` endpoint returns `{"status":"ok"}`.

---

## 12. Frontend Architecture

### Structure

The frontend is concentrated in `App.tsx` and `api.ts`, with global CSS in `styles.css` and `design-tokens.css`. It has no separate page/component folder.

Routes include:

- `/` dashboard
- `/reports`
- `/reports/new`
- `/reports/:id`
- `/resources`
- `/warehouses`
- `/teams`
- `/volunteers`
- `/live-map`
- `/notifications`
- `/analytics`
- `/knowledge`
- `/profile`

### State management

There is no Redux, Zustand, or React Query. State uses local React `useState` and `useEffect`, plus the custom `useAsync` hook. API responses are held in component state. Session, theme, and language persist in `localStorage`.

### Authentication flow

- Unauthenticated users see `AuthShell`.
- Login saves token and user.
- Protected layout is displayed for a session.
- 401 responses clear the session globally.
- Protected API calls include a Bearer header.

### API integration

`api.ts` centralizes `fetch`, Accept-Language, JSON content, and errors. It also converts 401 responses into a browser session-expired event.

### Dashboard and notifications

Dashboard, priority queue, reports, and notifications poll every five seconds. The frontend has a dedicated GlobalNotifications toast component that remembers shown notification IDs in localStorage.

### Maps and charts

- Leaflet is used for map rendering.
- The project does not use a chart library such as Chart.js or Recharts.
- Analytics is represented with HTML/CSS bars and metric cards.

### Loading and error states

`useAsync` exposes loading/error/refresh behavior. `LoadState` renders loading or error panels. Forms catch errors and display notices. Some code uses empty arrays or fallback text rather than centralized retry behavior.

---

## 13. Authentication and Security

### Password storage

Passwords are hashed using `pwdlib.PasswordHash.recommended()`, in `backend/app/security.py`. The frontend requires at least eight characters, but the backend Pydantic password schema should be inspected for equivalent constraints.

### JWT

JWT payload:

- `sub`: user ID
- `jti`: unique token ID
- `exp`: 60-minute expiration by default

JWT validation checks signature and expiration. It also checks the `jti` against `revoked_tokens` and verifies that the user exists.

### Logout

Logout inserts the token ID and expiration in `revoked_tokens`. It does not maintain a server-side session.

### Authorization

All operations are ownership checked for report access. Other resources, teams, reservations, and warehouses use authenticated user dependencies. There is no role field or role decorator.

### CORS

The backend allows localhost 3000 and 5173/5174. It allows credentials and all methods and headers.

### Environment and secrets

- `DATABASE_URL`
- `JWT_SECRET_KEY`
- `JWT_ALGORITHM`
- `ACCESS_TOKEN_EXPIRE_MINUTES`
- IndicTrans2 settings

The configured JWT secret is an insecure default placeholder. A deployed system must replace it.

### Security weaknesses

| Priority | Issue |
|---|---|
| High | Default JWT secret if `.env` is not overridden |
| High | JWT stored in localStorage is vulnerable to XSS |
| High | No role/RBAC or authorization by coordinator role |
| High | No rate limiting for login or external API endpoints |
| Medium | No CSRF protection; bearer in JS has no cookie CSRF issue, but XSS risk remains |
| Medium | No refresh-token mechanism |
| Medium | No password reset |
| Medium | No account lockout or MFA |
| Medium | Joblib deserialization should only use trusted artifacts |
| Medium | Public external API endpoints can consume resources |
| Medium | No security headers or HTTPS configuration in app |

---

## 14. Real-Time Communication

### Implemented backend SSE

`backend/app/routers/updates.py` exposes `GET /api/v1/updates/stream`.

- Requires JWT.
- Creates a per-user `Queue`.
- Sends an initial `connected` event.
- Waits up to 15 seconds for a message.
- Sends a comment keep-alive.
- Removes the queue on disconnect.

Publish events include:

- notification
- team assignment
- team status
- vehicle telemetry
- vehicle position
- vehicle start
- road-risk reroute

### Frontend behavior

The frontend does not consume SSE. It polls:

- Notifications every five seconds.
- Dashboard reports, priority, and notifications every five seconds.
- Vehicle tracking every component refresh interval, depending on page use.

### Limitations

- In-memory publisher cannot fan out across processes or workers.
- SSE stream will disappear on backend restart.
- No persistent event history in the SSE system.
- No reconnection logic exists in frontend because no EventSource is used.
- REST polling increases traffic and latency.
- Published live updates are only delivered to queues for the same process and user ID.

---

## 15. Multilingual Localization

### Static translation

English source catalog entries are persisted to `translation_keys`.

`translation_service.translate` checks:

1. memory cache,
2. database translation value,
3. local IndicTrans2 model,
4. fallback behavior.

### Supported locales

The Indic language map contains 22 Indic codes:

Assamese, Bengali, Bodo, Dogri, Gujarati, Hindi, Kannada, Kashmiri, Konkani, Maithili, Malayalam, Manipuri, Marathi, Nepali, Odia, Punjabi, Sanskrit, Santali, Sindhi, Tamil, Telugu, Urdu.

The older `i18n.py` static mapping exposes only English, Tamil, Hindi, Telugu, and Malayalam. This is an implementation discrepancy to resolve in production.

### IndicTrans2

- Lazy load.
- Local-only files.
- Device: `auto`, `cpu`, or `cuda`.
- Batch size: four by default.
- Beam count: one by default.
- Required files: `model.safetensors`, `model.SRC`, `model.TGT`.
- Download is explicit via `scripts/download_indictrans_model.py`.

### Fallback behavior

- English is never sent to the model.
- A missing model causes a 503 from localized bundle requests.
- HTTP exception localization catches generic translation failures and returns original detail.
- Notification localization catches exceptions and keeps original notification text.

### Precomputed vs dynamic

- English static catalog: precomputed source text.
- 5-locale `i18n.py`: precomputed message mapping.
- 22-locale UI catalog: dynamically generated and database-cached.
- API details: dynamically generated and SHA-256 keyed.
- Notifications: dynamically generated and cached by notification ID.

---

## 16. Testing and Quality Assurance

### Test inventory

No project-owned Python test files or frontend test files were found. `backend/tests/` exists but contains no files. `pytest.ini` exists.

Therefore:

- Number of project test files: zero verified.
- Unit tests: missing.
- API integration tests: missing.
- Authentication tests: missing.
- ML tests: missing.
- Database tests: missing.
- Frontend tests: missing.

The repository has pytest and HTTPX dependencies, but tests are not implemented.

### pytest configuration

`backend/pytest.ini` should be used from `backend/`.

No test pass/fail result is claimed because test execution was not used as the basis for this report.

### Important missing tests

- Duplicate detection boundary cases.
- Weather API timeout/error behavior.
- Overpass 0.5 fallback.
- Model missing/corrupt artifact.
- Exact feature order.
- Warehouse Haversine tie and nearest fallback.
- Inventory concurrency.
- Reservation transition validation.
- Cancellation/return stock restore.
- Shortage behavior.
- Lifecycle transition rules.
- JWT expiration and revoked token.
- Role authorization, once roles are implemented.
- Road risk reroute.
- Vehicle origin and ETA.
- Translation cache hits/misses.
- Missing Indic model handling.
- Frontend 401 session expiration.
- Frontend forms and loading states.

---

## 17. Limitations and Technical Challenges

### Critical

1. No application test suite.
2. Default database/password/JWT settings can be unsafe or unusable in production.
3. Impact model target is hand-derived, so 0.99 notebook R² is not evidence of real predictive validity.
4. No model versioning or external validation.
5. Joblib artifact had scikit-learn version mismatch warnings.
6. No RBAC: every user is effectively a shared operator.
7. In-memory SSE and no distributed event broker.

### High priority

1. Frontend claims SSE but uses polling.
2. Public OSRM/Overpass availability and rate limits.
3. Live weather required, with no offline fallback for report creation.
4. Local allocation data is database-seeded once, with no real warehouse integration.
5. Shelter data static and allocations not persisted.
6. Vehicle telemetry is partially simulated.
7. No Alembic migrations.
8. No refresh tokens or password recovery.
9. Secret values and database credentials can be exposed through defaults or logs.
10. No structured logging/metrics/tracing.
11. No queue or worker system for external API or translation tasks.

### Medium priority

1. Locale support is inconsistent: 5 versus 22 languages.
2. Static UI catalog and dynamic translation can fall behind.
3. `vehicle_tracking` forward migration is handwritten.
4. Standalone allocation does not persist stock, but report allocation does.
5. Google Maps helper exists without clear deployment configuration.
6. Frontend is monolithic and hard to maintain.
7. Frontend no charts library and limited data visualization.
8. No cache invalidation for database stock.
9. Demo data is auto-generated and may be mistaken for real operations.
10. No pagination on many list endpoints.

### Future improvements

1. Add geospatial PostgreSQL/PostGIS.
2. Add real GPS ingestion and WebSockets or durable SSE.
3. Add warehouse APIs and approval workflows.
4. Add robust model registry and A/B comparison.
5. Add real role-based permissions.
6. Add disaster-specific validation and satellite imagery.
7. Add i18n automated completeness checks.
8. Add mobile field responder app.
9. Add monitoring and incident response runbooks.

### Data quality challenges

- Training dataset combines USGS and GDACS without an obvious cross-source schema validation.
- `PopulationDensity` in the live backend is an area proxy, not raster population density.
- Many notebook generated fields are derived rather than ground truth.
- Shelter capacities may be estimates.
- Inventory quantities are static seed data.

---

## 18. Deployment Architecture

### Existing capability

- Vite production build: `npm run build`.
- Vite preview is documented.
- Uvicorn runs the FastAPI app.
- PostgreSQL connection is environment-based.
- Pydantic settings load `.env`.
- CORS has known local origins.

### Recommended production architecture

```mermaid
flowchart LR
    CDN[Static React CDN] --> LB[HTTPS reverse proxy]
    LB --> API1[FastAPI worker]
    LB --> API2[FastAPI worker]
    API1 --> PG[(Postgres primary)]
    API2 --> PG
    PG --> BK[Encrypted backups]
    API1 --> REDIS[(Redis / event broker)]
    API2 --> REDIS
    API1 --> ML[Versioned model store]
    API1 --> EX[External APIs]
    MON[Logs / metrics / traces] --> API1
    MON --> API2
```

### Deployment notes

- Serve frontend through CDN/object storage or Nginx.
- Serve FastAPI through Uvicorn behind Nginx/Traefik.
- Use multiple workers only with a shared event broker and database.
- Terminate HTTPS at the proxy/load balancer.
- Add rate limiting and authentication throttling.
- Store secrets in a secret manager.
- Pin Python, Node, PostgreSQL, XGBoost, and scikit-learn versions.
- Run Alembic migrations before application startup.
- Add health, readiness, and dependency checks.
- Back up PostgreSQL and test restore.
- Add alerting for API errors and external API failures.
- Use a model registry and immutable model versions.
- Add translation model artifacts to dedicated GPU/CPU infrastructure.

---

## 19. End-to-End Example Scenario

### Scenario

Assume a flood is reported in Chennai with 10,000 affected people and illustrative magnitude 7.0.

1. A coordinator opens `/reports/new` and submits:
   - type: `flood`
   - latitude: 13.0827
   - longitude: 80.2707
   - magnitude: 7.0
   - affected population: 10,000

2. `POST /api/v1/disaster-reports` receives `DisasterReportCreate`.
3. Duplicate service checks same type within 30 minutes and 2 km.
4. Open-Meteo supplies temperature, humidity, rain, and wind.
5. Overpass counts nearby flood-support facilities within 25 km.
6. Backend stores weather, estimated population density, infrastructure score, and a `reported` lifecycle event.

7. Coordinator calls `POST /api/v1/disaster-reports/1/predict`.
8. The backend sends the five-feature frame to XGBoost.
9. If the illustrative score is >=70, it stores the score and adds a severe notification.
10. It assigns volunteers based on the high-severity rule.
11. It calculates food, water, medical, blankets, tents, teams, ambulances, boats, and helicopters.

12. Coordinator calls allocation.
13. `create_reservation` locks operational warehouse stock and allocates each resource nearest first.
14. Partial shortages create a notification.
15. Reservation status begins as `reserved`.

16. Coordinator creates or selects responder teams.
17. Team assignment sets team status to `en_route`.
18. Route origin is the nearest database warehouse.
19. OSRM calculates route and ETA.
20. Vehicle tracking starts and can be advanced by polling or tick.

21. Field responder submits a blocked road and coordinates.
22. `create_road_risk` stores active risk and reroutes active vehicles.
23. Route from current vehicle coordinate replaces previous geometry.
24. React polls tracking and route data; in a production version, SSE would be the preferred live channel.

25. Shelter endpoint reads static Parquet data.
26. It allocates 10,000 people across nearest shelters until capacity is exhausted.
27. Waiting people are reported if capacity is insufficient.

28. Coordinator updates reservation:
   - reserved -> approved -> dispatched -> delivered
29. Any cancellation or return restores inventory.
30. Team assignment status moves to on-site/completed.

### Missing in this scenario

- External organization dispatch integration.
- Real GPS.
- True road closure graph.
- Real disaster alert ingestion in backend.
- Real warehouse integration.
- Real hospital or medical inventory.

---

## 20. Technical Interview Preparation

### A. 2-minute project explanation

“I built an AI-assisted disaster response command center with a React/TypeScript frontend and FastAPI backend. A coordinator creates a disaster report, and the backend enriches it with Open-Meteo weather and OpenStreetMap infrastructure data. A saved XGBoost pipeline predicts an impact score from five features. The system then applies rule-based planning for food, water, medical supplies, tents, teams, ambulances, boats, helicopters, and trucks. PostgreSQL preserves operational inventory reservations and team assignments. Warehouses are selected using Haversine distance and fallback allocation. OSRM provides route geometry and ETA, and road-risk reports trigger rerouting of active vehicle simulations. The system also includes shelters, volunteers, lifecycle tracking, notifications, analytics, and local Indic language translations.”

### B. 5-minute detailed explanation

Explain:

1. React routes and API client.
2. Authentication and token lifecycle.
3. Report creation and external data enrichment.
4. XGBoost training and live inference.
5. Impact formula and resource formulas.
6. Database allocation and stock locking.
7. Team/volunteer assignment.
8. OSRM routing and rerouting.
9. Shelter and notifications.
10. Limitations and planned production improvements.

### C. 50 technical interview questions

1. **What is FastAPI?** A Python ASGI framework for typed HTTP APIs.
2. **Why Pydantic?** Request and response validation.
3. **What is dependency injection?** FastAPI resolves reusable components such as database sessions and users.
4. **How is PostgreSQL connected?** SQLAlchemy `create_engine` and psycopg.
5. **What is SQLAlchemy 2 mapped_column?** Declarative typed column definitions.
6. **What is a session?** A unit of database work and ORM state.
7. **What is pool_pre_ping?** It checks stale connections before reuse.
8. **How are users stored?** Hashed password, email, name, timestamps.
9. **How is Argon2 better than plaintext?** Memory-hard hashing resists guessing.
10. **What is JWT?** Signed claims in a compact token.
11. **What is jti?** A unique token identifier used for revocation.
12. **How are protected endpoints enforced?** `HTTPBearer` and `get_current_user`.
13. **What does 401 mean?** Invalid or absent authentication.
14. **What does 403 mean?** Authenticated but not authorized.
15. **Why is RBAC missing?** The current model has no role field or role policy.
16. **What is CORS?** Browser cross-origin request policy.
17. **What is XGBoost?** A boosted ensemble of regression trees.
18. **What is objective reg:squarederror?** Minimizes squared residual loss.
19. **What is learning rate?** Scale applied to each boosting step.
20. **What is max_depth?** Maximum tree depth.
21. **What is n_estimators?** Number of boosting trees.
22. **What is R²?** Proportion of target variance explained.
23. **What is MAE?** Mean absolute error.
24. **What is RMSE?** Root mean squared error.
25. **What is overfitting?** Memorizing training patterns instead of generalizing.
26. **What is underfitting?** A model too simple to capture pattern.
27. **How was data split?** 80/20 random split.
28. **Why is random split risky?** Nearby/related events may appear on both sides.
29. **What is StandardScaler?** Zero mean and unit variance scaling.
30. **Why pickle/Joblib?** Serialize Python objects for local loading.
31. **What is an ML pipeline?** Preprocessing and model stages in one object.
32. **What is Feature importance?** Model contribution summary, not causal proof.
33. **What is Haversine distance?** Great-circle distance over Earth's surface.
34. **Why Haversine for warehouses?** Fast coordinate-distance filtering.
35. **What is Haversine risk?** It ignores roads and barriers.
36. **What is OSRM?** Open Source Routing Machine.
37. **What is GeoJSON?** JSON format for geographic geometry.
38. **What is an Overpass API?** OSM data query service.
39. **What is SSE?** One-way server-to-client HTTP streaming.
38. **What is polling?** Client repeatedly asks for state.
40. **Why is polling used now?** It is implemented and simple, but higher latency.
41. **What is row locking?** `FOR UPDATE` prevents concurrent stock changes.
42. **What is a transaction?** Atomic group of database operations.
43. **What is idempotency?** Repeating a request yields a stable result.
44. **What is lru_cache?** Keeps the ML model instance in memory.
45. **What is lazy loading?** Resource loads only when first needed.
46. **What is Accept-Language?** Browser locale negotiation header.
47. **What is database-backed cache?** Persistent translated values.
48. **What is React state?** Component-local rerendered data.
49. **What is useEffect?** Synchronizes side effects with component lifecycle.
50. **What is Vite?** Frontend dev/build tool.

### D. 20 project-specific questions

1. Why are reports owned by users?
2. How are duplicate reports detected?
3. What happens if Open-Meteo fails?
4. What happens if Overpass fails?
5. How is population density estimated live?
6. What five features enter XGBoost?
7. Why is no DisasterType feature used?
8. How is the high-severity threshold chosen?
9. How are three-day requirements calculated?
10. How are nearest warehouses selected?
11. How are multiple warehouses allocated?
12. How are shortages represented?
13. How is inventory restocked after cancellation?
14. How are volunteer assignments chosen?
15. How are team assignment origins selected?
16. How are routes rerouted after risks?
17. Why is the frontend's live update mechanism polling instead of SSE?
18. How are shelters recommended?
19. How are static translations cached?
20. What would you change before production?

### E. 15 challenging questions

1. **Can 0.9947 R² be trusted?** No; target formula and random split weaken external validity.
2. **Is rainfall included live?** It is used in WeatherScore but not directly as a model column.
3. **Does population density represent real density?** No, it is a circular-area proxy.
4. **How would you prevent target leakage?** Separate true outcomes and remove features derived directly from target.
5. **How would you split training data?** Geographic or temporal holdouts.
6. **How would you add calibration?** Use held-out metrics and uncertainty intervals.
7. **Would Haversine be enough for dispatch?** No; use road graphs and live traffic.
8. **How does OSRM handle true blockages?** It does not use formal closure edges in this implementation.
9. **How do you handle concurrent stock reservations?** `FOR UPDATE`, but add retries and atomic transitions.
10. **How do you scale SSE?** Redis/pub-sub or a dedicated event broker.
11. **How do you protect JWT?** Short life, refresh rotation, secure storage alternatives, revocation.
12. **How do you prevent account takeover?** MFA, secure reset, lockout, audit logs.
13. **How do you handle external API failure?** Retry budgets, timeouts, fallback, circuit breakers.
14. **How do you deploy multiple backend workers?** Shared PostgreSQL and Redis, stateless app.
15. **How do you validate the model in production?** Shadow scoring, holdout data, drift and calibration monitoring.

### F. Technology justification

- **FastAPI:** rapid typed APIs and OpenAPI.
- **PostgreSQL:** relational consistency for stock and reservations.
- **SQLAlchemy:** Python ORM and PostgreSQL portability.
- **React:** rich interactive dashboard.
- **TypeScript:** API/type safety in a large component file.
- **XGBoost:** nonlinear tree ensemble and notebook comparison.
- **OSRM:** open routing for a small project.
- **Overpass:** open infrastructure lookup.
- **Open-Meteo:** no-key live weather.
- **IndicTrans2:** local multilingual translation.

### G. Production improvements

1. Introduce Alembic migrations.
2. Add pytest and React testing.
3. Separate frontend components and context.
4. Add role-based authorization.
5. Add refresh/access-token rotation.
6. Add Redis-backed cache and SSE fanout.
7. Replace public APIs with resilient providers and retry/circuit-breaker policies.
8. Add PostGIS for spatial queries.
9. Add real warehouse APIs and stock events.
10. Replace simulation vehicle tracking with GPS.
11. Build a model registry and validation pipeline.
12. Add OpenTelemetry and structured audit logging.
13. Add CI/CD and backup restore tests.

---

## 21. Source Code Navigation Guide

| File | Purpose | Important symbols | Why study it | What to learn |
|---|---|---|---|---|
| [backend/app/main.py](backend/app/main.py) | App lifecycle, middleware, routers | `lifespan`, `set_request_locale`, `health_check` | Entry point | Startup, CORS, locale middleware |
| [backend/app/models.py](backend/app/models.py) | SQLAlchemy schema | 19 model classes | Database architecture | Keys, cascades, constraints |
| [backend/app/database.py](backend/app/database.py) | Engine/session | `engine`, `SessionLocal`, `get_db` | ORM connection | Session lifecycle |
| [backend/app/security.py](backend/app/security.py) | Password and JWT | `hash_password`, `create_access_token` | Security core | Argon2, JWT claims |
| [backend/app/dependencies.py](backend/app/dependencies.py) | Auth dependencies | `get_current_token`, `get_current_user` | Endpoint protection | Bearer validation |
| [backend/app/routers/disaster_reports.py](backend/app/routers/disaster_reports.py) | Main report workflows | `create`, `predict`, `allocate`, `get_route` | Core orchestration | API-to-service flow |
| [backend/app/services/model_service.py](backend/app/services/model_service.py) | Model loading and inference | `load_model`, `predict_impact` | ML integration | Feature order, caching |
| [backend/app/services/resource_planning_service.py](backend/app/services/resource_planning_service.py) | Relief formulas | `calculate_requirements` | Requirements logic | Three-day planning |
| [backend/app/services/operations_service.py](backend/app/services/operations_service.py) | Inventory and team data | `create_reservation`, `update_reservation_status` | Transactional operations | Stock locking |
| [backend/app/services/allocation_service.py](backend/app/services/allocation_service.py) | CSV allocation and distance | `allocate_resources`, `haversine_distance_km` | Warehouses | Fallback allocation |
| [backend/app/routers/operations.py](backend/app/routers/operations.py) | Teams, tracking, road risks | 20+ operation endpoints | Runtime operations | Simulated dispatch |
| [backend/app/services/route_service.py](backend/app/services/route_service.py) | OSRM route planning | `route_between`, `plan_route` | Routing | Geometry, fallback |
| [backend/app/services/realtime_data_service.py](backend/app/services/realtime_data_service.py) | Weather and OSM | `get_current_weather`, `get_infrastructure_score` | External enrichment | API error handling |
| [backend/app/services/shelter_service.py](backend/app/services/shelter_service.py) | Shelter allocation | `recommend_shelters` | Shelter logic | Parquet, capacity |
| [backend/app/services/volunteer_assignment_service.py](backend/app/services/volunteer_assignment_service.py) | Volunteer assignment | `assign_volunteers`, `_severity` | Volunteers | Heuristic allocation |
| [backend/app/services/translation_service.py](backend/app/services/translation_service.py) | Translation cache | `translate`, `get_bundle` | i18n | Memory/DB/model cache |
| [backend/app/services/indictrans_local_service.py](backend/app/services/indictrans_local_service.py) | Local IndicTrans2 runtime | `LocalIndicTransEngine` | Localization | Lazy model load |
| [backend/app/services/analytics_service.py](backend/app/services/analytics_service.py) | Trends and priority | `build_trend_analytics`, `priority_item` | Decision intelligence | Rule-based fallback |
| [frontend/src/App.tsx](frontend/src/App.tsx) | React pages and components | `App`, `PageRouter`, `ReportDetail`, `LiveMapPage` | Main frontend | Routing/state/UI |
| [frontend/src/api.ts](frontend/src/api.ts) | REST API client | `request`, `api` object | Frontend integration | Bearer headers/types |
| [notebooks/ImpactScore_Regression_Model.ipynb](notebooks/ImpactScore_Regression_Model.ipynb) | Model training/evaluation | feature list, model dictionary, joblib dump | ML training | Leakage, metrics |
| [backend/CALCULATION_GUIDE.md](backend/CALCULATION_GUIDE.md) | Formula documentation | weather, population, resources | Requirements | Formula cross-check |

---

## 22. Final Learning Roadmap

### Phase 1: Application fundamentals

- Learn HTTP, JSON, REST, JWT, React, TypeScript.
- Read `App.tsx`, `api.ts`, `main.py`, `routers/auth.py`.
- Practical exercise: trace login from form to database to response.
- Questions: Why is JWT stateless, but logout revocation stateful?

### Phase 2: Backend and database

- Learn FastAPI dependencies, Pydantic, SQLAlchemy, transactions.
- Read `models.py`, `database.py`, `schemas.py`, report and operations routers.
- Exercise: create a reservation and cancel it, verifying stock restoration.
- Questions: Which tables own foreign keys, and what is row locking for?

### Phase 3: Frontend

- Learn React hooks, router, context, localStorage, fetch.
- Read `App.tsx` and `api.ts`.
- Exercise: split `App.tsx` into pages and add loading/error tests.
- Questions: Why does the app poll instead of consume SSE?

### Phase 4: Machine learning

- Learn train/test split, scaling, XGBoost, MAE, RMSE, R².
- Read the training and feature notebooks.
- Exercise: rerun metrics with geographic and temporal holdouts.
- Questions: Why is R² suspiciously high, and what is target leakage?

### Phase 5: Geospatial analytics and optimization

- Learn coordinate systems, Haversine, OSM, Overpass, OSRM, GeoJSON.
- Read `realtime_data_service.py`, `allocation_service.py`, `route_service.py`.
- Exercise: produce one route and explain the public OSRM fallback.
- Questions: What is missing for a real road closure graph?

### Phase 6: System design and production

- Learn migrations, Redis, workers, RBAC, HTTPS, observability.
- Read startup, auth, SSE, DB, and deployment code.
- Exercise: redesign SSE across multiple backend workers.
- Questions: How do you make stock reservation atomic and resilient?

### Phase 7: Technical interview preparation

- Learn to explain architecture in 2 and 5 minutes.
- Practice 50 technical questions and 20 project-specific questions.
- Exercise: whiteboard report creation, prediction, allocation, routing.
- Questions: What is the biggest weakness, and how would you fix it first?

---

# Executive Summary

This repository implements a substantial end-to-end disaster-response prototype:

- FastAPI backend with PostgreSQL, JWT authentication, reports, inventory, teams, routing, shelters, analytics, and localization.
- React/TypeScript frontend with report management, map views, warehouses, resources, teams, volunteers, analytics, and notifications.
- A saved XGBoost pipeline with five features.
- Rule-based three-day resource requirements.
- Open-Meteo, Overpass, OSRM, USGS, GDACS, WorldPop, and local IndicTrans2 integrations.
- Operational database stock reservations and vehicle/road-risk simulation.

The largest gaps are testing, real-role authorization, durable distributed live updates, externally valid ML evaluation, production-grade migrations/security, real external system integration, and true road-closure routing.

## Top 20 concepts to master for an interview

1. FastAPI dependency injection.
2. Pydantic validation.
3. SQLAlchemy sessions and transactions.
4. PostgreSQL primary/foreign keys and constraints.
5. Argon2 password hashing.
6. JWT claims and revocation.
7. RBAC design.
8. React hooks and routing.
9. Typed REST API integration.
10. XGBoost regression.
11. Training pipelines and feature scaling.
12. MAE, RMSE, R².
13. Overfitting and target leakage.
14. Haversine distance.
15. OSRM and GeoJSON.
16. Overpass and Open-Meteo.
17. Inventory reservation and row locking.
18. Haversine/warehouse fallback allocation.
19. SSE versus polling.
20. Database migrations, observability, deployment, and scaling.
