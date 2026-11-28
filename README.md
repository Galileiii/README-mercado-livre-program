## ML Manager — Mercado Livre Product Management & Listing System

A full-stack application for managing products, images and inventory, and for publishing and managing
listings on **Mercado Livre** through the official Developers API (OAuth 2.0, User Products, pictures upload,
category attributes, listing management and synchronization).

* **Frontend:** React 19 · TypeScript · Vite · Tailwind CSS v4 · shadcn/ui-style components (Radix) · Lucide · React Router · TanStack Query · Recharts
* **Backend:** Python 3.11+ · FastAPI · Pydantic v2 · SQLAlchemy 2 · HTTPX
* **Database:** SQLite (dev) — any SQLAlchemy URL works (PostgreSQL-ready models: numeric money, constraints, indexes)

```
mercado-livre-manager/
├── backend/
│   ├── app/
│   │   ├── api/routes/            catalog.py (products, images, categories, inventory, dashboard), meli.py, imports.py
│   │   ├── core/                  config, logging (JSON), security (token encryption, PKCE), error handlers
│   │   ├── database/              engine / session
│   │   ├── integrations/mercadolivre/   http transport (retry policy), OAuth, typed API client, errors
│   │   ├── models/                SQLAlchemy models
│   │   ├── schemas/               Pydantic request/response models
│   │   └── services/              business logic (products, images, inventory, publication, listings, sync, imports, dashboard)
│   ├── tests/                     pytest suite (Mercado Livre API mocked with respx)
│   └── requirements.txt
├── frontend/src/
│   ├── components/ (ui, common, feature folders) · layouts/ · pages/ · hooks/ · services/ · types/
├── storage/                       SQLite DB, uploaded images, import files (git-ignored)
├── docs/MERCADO_LIVRE_API_NOTES.md   what was taken from each official doc page
├── .env.example
└── start-backend.ps1 · start-frontend.ps1 · run-tests.ps1
```

## Run locally on Windows

Requirements: **Python 3.11+** and **Node.js 20+** (`python --version`, `node --version`).

```powershell
cd "C:\Users\Usuario\Desktop\sistema esporteland\mercado-livre-manager"

# 1) Configuration
copy .env.example .env
copy frontend\.env.example frontend\.env
notepad .env            # fill MELI_CLIENT_ID / MELI_CLIENT_SECRET / MELI_REDIRECT_URI

# 2) Backend  (terminal 1)  -> http://127.0.0.1:8000  (API docs: http://127.0.0.1:8000/docs)
cd backend
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# 3) Frontend (terminal 2)  -> https://localhost:5173  (accept the self-signed certificate once)
cd frontend
npm install
npm run dev
```

Shortcut scripts (from the project folder): `.\start-backend.ps1` and `.\start-frontend.ps1`
(if PowerShell blocks scripts: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`).

Tests: `.\run-tests.ps1` — or `cd backend; .\.venv\Scripts\python -m pytest -q` and `cd frontend; npm run build`.

> Without Mercado Livre credentials everything except the Mercado Livre features works (products, images,
> inventory, imports, dashboard). The Settings page explains what is missing.

## Configure the Mercado Livre Developer application

1. Log in with the **main (administrator) account** of the store at https://developers.mercadolivre.com.br/devcenter
   and click **Create application** (operator/collaborator accounts cannot authorize apps).
2. Fill name, short name, description and logo.
3. **Redirect URI** — must match `MELI_REDIRECT_URI` *exactly* (HTTPS, no variable parts). Choose one:
   * **A. Local HTTPS frontend (simplest):** `https://localhost:5173/oauth/callback` and keep `VITE_HTTPS=true`
     in `frontend/.env`. Mercado Livre redirects your browser to the local frontend, which forwards the code to the backend.
   * **B. Public tunnel to the backend:** run e.g. `ngrok http 8000` and register
     `https://<your-tunnel>/api/meli/auth/callback`. The backend completes the login and redirects to `FRONTEND_URL/settings`.
   * If the Developer panel refuses your URI, register any HTTPS URL you control and use **Settings → Manual connection**:
     after authorizing, paste the URL you were redirected to (it contains `code` and `state`).
4. **Scopes:** enable *read*, *write* and *offline access* (offline access is required for refresh tokens).
5. **PKCE:** optional. If you enable it in the panel, set `MELI_USE_PKCE=true` (once enabled it is mandatory).
6. Copy **App ID** → `MELI_CLIENT_ID` and **Secret Key** → `MELI_CLIENT_SECRET` into `.env`, restart the backend.
7. Open the app → **Settings → Connect Mercado Livre account**, log in, authorize, done.
   Tokens are encrypted in the database and refreshed automatically (access token: 6 h; refresh token: single-use, rotated).

Tip: use a Mercado Livre **test user** for experiments (see “Realização de testes” in the docs) and title test
listings “Item de teste – Não comprar”.

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `MELI_CLIENT_ID` | for ML features | App ID of your Mercado Livre application |
| `MELI_CLIENT_SECRET` | for ML features | Secret Key (backend only) |
| `MELI_REDIRECT_URI` | for ML features | Exact redirect URI registered in the app |
| `MELI_USE_PKCE` | no (false) | `true` only if PKCE is enabled in the app |
| `MELI_SITE_ID` / `MELI_CURRENCY_ID` | no (`MLB` / `BRL`) | Marketplace site and currency |
| `MELI_AUTH_URL` / `MELI_API_URL` | no | Defaults to Brazil auth host and `api.mercadolibre.com` |
| `MELI_TIMEOUT_SECONDS` / `MELI_MAX_RETRIES` | no (20 / 3) | HTTP timeout and retries for safe requests |
| `APP_SECRET_KEY` | recommended | Encryption key for OAuth tokens (auto-generated in `storage/.secret_key` if empty) |
| `APP_API_KEY` | no | If set, every API call needs header `X-API-Key` (set `VITE_API_KEY` in `frontend/.env`) |
| `DATABASE_URL` | no | SQLAlchemy URL (default SQLite at `storage/app.db`) |
| `FRONTEND_URL`, `CORS_ORIGINS` | no | Frontend origin(s) |
| `VITE_HTTPS`, `VITE_BACKEND_URL`, `VITE_API_KEY` | no | Frontend dev server options (`frontend/.env`) |

## Features

* **Dashboard** — real metrics from the database (products, active listings, drafts, low stock, not published,
  listings with errors, inventory value), charts (products over time, inventory distribution, listing status,
  categories), recent activity and quick actions.
* **Products** — create / edit / delete / duplicate, search, filters (category, stock, publication, status),
  sorting, pagination, bulk selection (delete, status, category, CSV export), details page with tabs
  (General, Images, Inventory, Mercado Livre listing, Activity history). Custom attributes and saved Mercado Livre attributes.
* **Images** — multi-upload with preview before saving, server-side validation (real image check, JPG/PNG/WEBP,
  10 MB), primary image, reorder, delete. Storage abstraction (`services/storage.py`) ready for cloud backends.
* **Inventory** — increase / decrease / set with reasons and notes, full movement history, low-stock alerts,
  atomic non-negative updates in a transaction with optimistic versioning, optional push of the new quantity to open listings.
* **Mercado Livre** — OAuth connect/refresh/disconnect, account info, category browser + predictor, dynamic
  attribute forms from category requirements, listing types, pre-publication checks, remote dry-run
  (`/items/validate`), image upload to Mercado Livre, User Products (`family_name`) support, publication with
  success / pending / failed results and real API error causes, duplicate protection, listing management
  (price, stock, title, description, pause, reactivate, close — restricted by listing state), manual
  synchronization (scan + bulk fetch, SKU matching, inconsistency detection, explicit resolution, history).
* **Import** — CSV/XLSX upload, preview, column mapping (auto-suggested, PT/EN headers), row validation,
  duplicate SKU detection (file and catalog), bulk import as drafts after explicit confirmation, rejected-rows CSV report.

## Known limitations

* **Multi-origin stock** (`warehouse_management` sellers) requires `/user-products/{id}/stock` with `x-version`;
  this app updates stock via `PUT /items/{id}` (correct for sellers without multi-origin). Errors are shown if ML rejects it.
* **Variations** (one listing with multiple variations / price-per-variation families) are not created by the app;
  each product becomes one listing. Existing listings with variations are synchronized read-only.
* **Conditional attributes** are flagged as warnings; their final requirement is confirmed by `/items/validate`.
* Shipping: the app sends `mode`, `free_shipping` and `local_pick_up`; package dimensions are stored locally but
  not sent (Mercado Envios measures/derives them), and Fulfillment/Flex settings are not managed.
* Relisting closed listings (`/items/{id}/relist`), orders, questions and webhooks/notifications are out of scope;
  synchronization is manual.
* Single connected account (the data model already supports several accounts).
* The publication workflow could not be executed against the live API in this environment (no credentials);
  it is covered by tests with the official request/response formats mocked.
