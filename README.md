# NovaCart Account Dashboard
### HC&D Associates Capstone — App Developer + App Consultant

A full-stack analytics dashboard for NovaCart account managers. Built with FastAPI (Python) on the backend and React 18 on the frontend, backed by either SQLite (local dev) or Snowflake (SPCS deployment).

---

## What's in this repo

```
backend/          Python + FastAPI REST API
  main.py         ← All API endpoints (implemented)
  connection.py   ← Handles local SQLite + SPCS Snowflake automatically
  requirements.txt
  Dockerfile

frontend/         React 18 frontend
  src/pages/
    LoginView.js        ← Login / authentication entry point
    OrdersView.js       ← Stat cards, monthly revenue chart, cities chart
    ProductsView.js     ← Products bar chart + sortable products table
    CustomersView.js    ← Sortable customers table
  src/components/
    Navbar.js
    ServiceStatus.js
    GlobalSearch.js
    ChartExportMenu.js
    CustomerDetailModal.js
    ProductDetailModal.js
    ProtectedRoute.js
  src/contexts/
    DataContext.js
  src/utils/
    api.js, auth.js, AuthContext.js
    ThemeContext.js, exportUtils.js, dateValidation.js
  Dockerfile

router/           NGINX reverse proxy — do not modify
data/
  novacart_gold.db  ← SQLite database for local development
                      30,000 orders · 400 customers · 15 products

build-and-push.sh   ← Run this on Day 4 to deploy to SPCS
```

---

## Quick Start — Local Development

### 1. Backend

```bash
cd backend
cp .env.example .env
# Default: DATA_BACKEND=sqlite — works out of the box

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open **http://localhost:8000/docs** — Swagger UI with all endpoints.

Test the health endpoint:
```bash
curl http://localhost:8000/health
```

### 2. Frontend

```bash
cd frontend
cp .env.example .env
# Default: REACT_APP_CLIENT_VALIDATION=Snowflake
# For local dev without auth, change to: REACT_APP_CLIENT_VALIDATION=Dev

npm install
npm start
# Opens at http://localhost:3000
```

> **Note:** When `REACT_APP_CLIENT_VALIDATION=Dev`, the frontend auto-connects without a login prompt. Set `CLIENT_VALIDATION=Dev` in the backend `.env` as well so CORS headers are added.

---

## API Endpoints

All endpoints live under the `/franchise` prefix.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service health check + DB connection status |
| `GET` | `/authorize` | SPCS OAuth — returns authenticated user identity |
| `GET` | `/franchise/summary` | Total revenue, orders, unique customers, date range |
| `GET` | `/franchise/orders` | Monthly order volume and revenue (`?start=&end=`) |
| `GET` | `/franchise/products` | Top 10 products by revenue (`?start=&end=`) |
| `GET` | `/franchise/customers` | Top 20 customers by revenue (`?start=&end=`) |
| `GET` | `/franchise/cities` | Revenue grouped by city and state (`?start=&end=`) |
| `GET` | `/franchise/customer/{id}` | Single customer details + purchase history |
| `GET` | `/franchise/product/{id}` | Single product details + sales data |
| `GET` | `/franchise/search` | Search customers and products (`?query=&limit=`) |

Revenue calculations use `status IN ('delivered', 'shipped')` throughout.

---

## Data Schema

The SQLite database has four tables matching the Gold layer from the Data Engineering capstone:

```
fact_orders    order_id, customer_id, product_id, order_date, amount,
               currency, status, quantity, date_key

dim_customer   customer_id, name, email, signup_date,
               addr_street, addr_city, addr_state, addr_zip,
               valid_from, valid_to, is_current

dim_product    product_id, name, category, price, updated_at

dim_date       date_key, full_date, year, quarter, month,
               month_name, day_of_week, is_weekend
```

---

## App Consultant Responsibilities

- Write the requirements document before any code is written (end of Day 1)
- Validate each endpoint against requirements before marking it done
- Write the Solution Design Document by Day 4
- Prepare and lead the client presentation on Day 5

---

## Deploying to SPCS

When your endpoints are working and the UI is connected, on Day 4:

```bash
export REPO_URL=<provided by your facilitator>
export GROUP=<your team number>

bash build-and-push.sh
```

Then notify your facilitator — they will deploy your services and give you the public URL.

For Snowflake connectivity, fill in the Snowflake section of `backend/.env`:

```bash
SNOWFLAKE_ACCOUNT=your_account.your_region
SNOWFLAKE_USERNAME=YOUR_USERNAME
SNOWFLAKE_ROLE=NOVACART_APP_ROLE
SNOWFLAKE_WAREHOUSE=NOVACART_APP_WH
SNOWFLAKE_DATABASE=NOVACART_DB
SNOWFLAKE_SCHEMA=APP
SNOWFLAKE_PRIVATE_KEY_PATH=/path/to/rsa_key.p8
```

---

## Troubleshooting

**Backend can't find the database** — Run `uvicorn` from inside the `backend/` directory, or verify `SQLITE_PATH=../data/novacart_gold.db` in your `.env`.

**CORS error in browser** — Set `CLIENT_VALIDATION=Dev` in `backend/.env` and `REACT_APP_CLIENT_VALIDATION=Dev` in `frontend/.env`.

**Login screen appears in Dev mode** — Make sure `REACT_APP_CLIENT_VALIDATION=Dev` is set in `frontend/.env` (not just the backend).

**`snow` command not found** — Run:
```bash
pip3 install snowflake-cli-labs
export PATH="$HOME/Library/Python/3.9/bin:$PATH"
```

**Docker build fails** — Run with `--no-cache`:
```bash
docker build --no-cache --platform linux/amd64 ...
```
