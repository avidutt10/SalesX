# SalesX

SalesX is a retail sales forecasting and decision-support platform. It combines a Databricks data and machine learning pipeline with a dashboard for exploring forecasts, reviewing sales performance, and asking questions about the data in plain language.

## What it does

- Forecasts daily unit sales for product and store combinations over a 30-day horizon.
- Displays historical sales alongside predictions, with product and store filters.
- Summarizes metrics such as top-selling products and categories, estimated forecast revenue, and declining products or stores.
- Uses Groq to explain existing forecasts and answer analytics questions using predefined data tools.
- Provides controls to upload new data and trigger and monitor the Databricks pipeline.

## How it works

```mermaid
flowchart TD
    A["Sales and reference CSV files"] --> B["Bronze: ingestion"]
    B --> C["Silver: cleaning and validation"]
    C --> D["Gold: features and aggregates"]
    D --> E["LightGBM training and MLflow registry"]
    E --> F["30-day batch forecasts"]
    F --> G["FastAPI backend"]
    D --> G
    G --> H["React dashboard"]
    G --> I["Groq explanations and analytics chat"]
```

The forecasting pipeline aggregates data by date, product, and store, then builds time-series features for a LightGBM model. Training uses time-based splits and logs metrics and model versions to MLflow. The inference job loads the registered champion model and generates forecasts recursively: each day's prediction becomes part of the input for later days.

The LLM explains forecasts produced by the model; it does not generate the forecast values. For analytics chat, the model can request predefined functions that retrieve sales data from Databricks.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Recharts |
| Backend | Python, FastAPI, Databricks SQL Connector and SDK |
| Data platform | Databricks, PySpark, Delta Lake, Unity Catalog |
| Forecasting | LightGBM, MLflow |
| Generative AI | Groq API via the OpenAI-compatible Python client |

## Project structure

```text
SalesX/
├── backend/              FastAPI application, analytics and GenAI logic
├── frontend/             React dashboard and analytics chat
├── Databricks/Sales_ai/  Data pipeline notebooks and bundle configuration
├── data/                 Initial and incremental CSV datasets
└── DABS-GUIDE.md         Databricks bundle setup notes
```

## Getting started

### Prerequisites

- Python 3.12 or later and Node.js with npm.
- A Databricks workspace with the pipeline, SQL warehouse, tables, and volume configured.
- A Databricks access token with the permissions required for the SQL warehouse, job, and volume operations you intend to use.
- A Groq API key and access to a model that supports tool calling and JSON mode.

The application reads tables under `sales_ai.gold` and `sales_ai.silver`; updating environment variables alone does not create those tables. The Databricks notebooks and job configuration are in `Databricks/Sales_ai`.

### Backend

From PowerShell:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env` with your Databricks and Groq settings, then start the API:

```powershell
python main.py
```

The API is available at `http://localhost:8000`, with interactive documentation at `http://localhost:8000/docs`.

### Frontend

In a second terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Open `http://localhost:5173`. The frontend defaults to the local backend at `http://localhost:8000`; set `VITE_API_BASE_URL` if your backend is hosted elsewhere.

## Configuration

See the example files for all settings:

- [`backend/.env.example`](backend/.env.example): Databricks SQL connection and token, job ID and volume path, Groq API key and model, and allowed frontend origins.
- [`frontend/.env.example`](frontend/.env.example): backend API base URL.

Never commit real API keys or access tokens. Pipeline operations require appropriate Databricks Jobs and volume permissions in addition to SQL access.

## API overview

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Check API and Databricks SQL connectivity |
| `GET /products`, `GET /stores` | List available products and stores |
| `GET /forecast` | Retrieve forecasts or a combined history and forecast trend |
| `POST /forecast/explain` | Explain a product-store forecast |
| `GET /kpis` | Retrieve dashboard metrics |
| `POST /chat`, `POST /chat/quick` | Ask analytics questions or run predefined actions |
| `POST /pipeline/trigger` | Trigger the Databricks job |
| `POST /pipeline/upload-and-trigger` | Upload incoming CSV data and trigger the job |
| `GET /pipeline/status/{run_id}` | Check the status of a job run |

## Deployment status

The application runs locally and is being prepared for Vercel deployment. The Databricks pipeline remains a separate service. Pipeline endpoints currently need access controls before they are exposed publicly.

## Acknowledgment

This project was built while following a retail sales forecasting tutorial by [AaiTech - Sandesh Hase](https://youtube.com/@sandesh-hase?si=oaopw_Sq6xZKDsca), and adapted to use Groq for its generative AI features.
