# JanSahayak AI — Installation Guide

**Project:** JanSahayak AI  
**Team:** Team LazyCoders  
**Institution:** Shri Guru Gobind Singhji Institute of Engineering and Technology (SGGS Nanded)  
**Event:** HackFusion 2026–27

## 1. Project overview

JanSahayak AI is a multilingual, AI-assisted grievance redressal platform. It combines a Next.js frontend, a Python FastAPI backend, PostgreSQL, AI/agent orchestration, communication integrations and operational observability.

This guide explains how to prepare a local development environment. It does not authorize access to production databases, real citizen records or live communication providers.

## 2. Repository and folder layout

The HackFusion submission repository is:

- [Team LazyCoders — HackFusion submission](https://github.com/gurvekartik6/Team-LazyCoders)

The original project repository is the source-of-truth codebase:

- [JanSahayak AI — original source repository](https://github.com/gurvekartik6/grievance-addressable-system-hackfusion)

The submission package organizes source material under:

```text
Team-LazyCoders/
├── 01_Source_Code/
│   ├── Frontend/
│   ├── Backend/
│   ├── Database/
│   └── Other_Files/
├── 02_Documentation/
├── 03_Demo/
├── 04_Test_Cases/
├── 05_Presentation/
└── 06_Setup_Instructions/
```

**Recommended local development approach:** clone the original source-of-truth repository for a runnable development checkout. The HackFusion submission repository is a categorized submission package; its folder organization is not intended to replace the original repository's runtime layout.

## 3. Prerequisites

Install the following:

| Requirement | Recommended version / notes |
|---|---|
| Git | Current stable release |
| Python | 3.12.x (the Render configuration specifies Python 3.12.0; project metadata requires Python 3.11+) |
| Node.js | 22.x (required by the frontend `package.json`) |
| npm | Version bundled with Node.js 22 |
| PostgreSQL | Local PostgreSQL or a dedicated disposable development database; a compatible managed PostgreSQL instance can also be used |
| Browser | Current Chrome, Edge or Firefox |
| Code editor | VS Code or another editor |

Optional tools:
- Docker Desktop, if using the repository's container setup.
- A PostgreSQL client such as `psql` or pgAdmin.
- An API client such as Postman or Insomnia.

Do not use the production database for setup, migrations, tests or experiments.

## 4. Get the source code

Open PowerShell or a terminal and run:

```bash
git clone https://github.com/gurvekartik6/grievance-addressable-system-hackfusion.git
cd grievance-addressable-system-hackfusion
```

If you already have the repository locally, update it using your team's normal Git workflow and confirm the branch/commit you intend to run.

## 5. Backend installation

### 5.1 Create a Python virtual environment

From the repository root:

**Windows PowerShell**
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel
```

If PowerShell blocks activation, use:
```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip setuptools wheel
```

**macOS / Linux**
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
```

### 5.2 Install backend dependencies

The backend's dependency metadata is defined in `pyproject.toml`. The repository's `requirements.txt` points to the AI extra.

For the normal AI-enabled backend:

```bash
python -m pip install -r requirements.txt
```

For development and test tools as well:

```bash
python -m pip install -e ".[ai,dev]"
```

The optional semantic retrieval dependency group can be installed when that feature is needed:

```bash
python -m pip install -e ".[ai,semantic]"
```

The semantic extra may download large model dependencies. It is not necessary for every local API startup.

### 5.3 Configure backend environment

Copy the example file:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env
```

**macOS / Linux**
```bash
cp .env.example .env
```

Edit `.env` and configure at least:

- `ENVIRONMENT=development`
- `DEBUG=false`
- `DATABASE_URL` for a dedicated development database
- `DATABASE_SSL` according to the database connection
- `CORS_ORIGINS` including `http://localhost:3000`
- Authentication/OIDC settings if the selected local flow requires them

Do not copy production credentials into the local file. Keep live communication disabled initially:

```dotenv
LIVE_CHANNELS=false
EXTERNAL_INTAKE_ENABLED=false
```

Keep optional external AI, Langfuse, WhatsApp, SMS, email, calling and n8n integrations disabled until each provider is configured and safe test recipients are available.

### 5.4 Database preparation

1. Create a dedicated empty PostgreSQL development database.
2. Set `DATABASE_URL` to that database's connection string.
3. Confirm that the database user has only the permissions needed for local development.
4. Review the migration history before applying migrations.
5. Apply migrations only to the disposable development database.

The migration configuration is in `alembic.ini` and the migration scripts are in the repository's migration directory. Use the project's documented migration command and verify the current Alembic revision before changing schema.

Do not run migration, reset, seed or destructive commands against production.

### 5.5 Start the backend

From the repository root, with the virtual environment activated:

```bash
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```

The API should be available at:

- API base: `http://127.0.0.1:8000`
- Health endpoint: `http://127.0.0.1:8000/api/v1/health/live`

If the application uses a different configured health route in the checked-out revision, follow the route exposed by that revision's API.

## 6. Frontend installation

Open a second terminal.

### 6.1 Move to the frontend directory

```bash
cd frontend
```

### 6.2 Install Node dependencies

```bash
npm install
```

For reproducible installation when a committed `package-lock.json` is present, prefer:

```bash
npm ci
```

### 6.3 Configure frontend environment

Copy the example:

**Windows PowerShell**
```powershell
Copy-Item .env.example .env.local
```

**macOS / Linux**
```bash
cp .env.example .env.local
```

Set the local backend URL:

```dotenv
NEXT_PUBLIC_API_BASE=http://localhost:8000/api/v1
```

Configure the public OIDC values only when the chosen identity provider is available. The frontend OIDC audience must exactly match backend `OIDC_AUDIENCE`.

Never place secrets in `NEXT_PUBLIC_*` variables. They are exposed to the browser.

### 6.4 Start the frontend

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

The frontend expects the backend to be running at the URL configured in `NEXT_PUBLIC_API_BASE`.

## 7. Verify the local setup

Check each component:

1. Backend process starts without import or configuration errors.
2. Backend health endpoint returns a healthy response.
3. Frontend development server starts successfully.
4. Browser can load `http://localhost:3000`.
5. Frontend API requests target the local backend.
6. Database connectivity succeeds using the disposable development database.
7. Authentication is configured before testing protected role-based pages.
8. External communication is disabled unless deliberately testing with authorized test accounts.

Useful frontend checks:

```bash
npm run check:syntax
npm run build
```

Useful Python checks, when development dependencies are installed:

```bash
python -m pytest
python -m ruff check .
```

Some integration tests require a configured test database, identity provider or provider credentials. Run only the tests whose prerequisites are available. Do not interpret skipped or unconfigured integration tests as proof that the corresponding live service works.

## 8. Optional integrations

These services are optional for basic local startup and require separate accounts, credentials and provider-side configuration.

| Integration | Purpose | Configuration |
|---|---|---|
| Gemini | AI generation and embeddings | `GEMINI_API_KEY`, model variables |
| Langfuse | Agent/model traces and observability | `LANGFUSE_ENABLED`, base URL and project keys |
| n8n | Lifecycle and operational workflow automation | Webhook URL and authentication/callback secrets |
| Resend | Email delivery and webhook status | API key, verified sender and webhook secret |
| WhatsApp Cloud API | WhatsApp communication | Access token, phone number ID, app/webhook settings |
| Twilio / configured telephony | Calling and SMS integration | Account/API credentials and public webhook URL |
| S3-compatible storage | Private evidence and attachments | Endpoint, region, bucket and access credentials |

Use synthetic test data and allowlisted test recipients. Do not send messages or calls to real citizens during setup.

For JanSahayak's Sarvam TTS configuration, use the project-approved configuration and credentials. The required configured model/speaker pair is `bulbul:v3` and `shubh`; do not substitute a different speaker value.

## 9. Deployment overview

The current project deployment arrangement is:

- Frontend: Vercel
- Backend: Render
- Database: Neon PostgreSQL

Deployment requires production environment variables, verified identity configuration, TLS, provider webhook setup, database migration planning, access controls and monitoring. Do not deploy by copying a local `.env` file.

The live application is:

- [JanSahayak AI](https://grievance-addressable-system-hackfu.vercel.app/)

## 10. Troubleshooting

### Python command not found
Install Python 3.12 and ensure the Python launcher or executable is on PATH. Recreate the virtual environment after changing Python versions.

### PowerShell activation is blocked
Use the virtual environment's Python executable directly or follow your organization's PowerShell execution policy. Do not weaken system-wide security settings just to activate a virtual environment.

### Backend cannot connect to PostgreSQL
Check the host, port, database name, username, password, TLS mode and network access in `DATABASE_URL`/`DATABASE_SSL`. Confirm the database is a development database.

### Frontend cannot reach the API
Check that the backend is running, `NEXT_PUBLIC_API_BASE` is correct, and backend CORS includes `http://localhost:3000`.

### OIDC login fails
Check issuer, client ID, authorization/token endpoints, audience, JWKS URL, redirect URI and email claims. The frontend audience and backend audience must match exactly.

### Provider delivery fails
Check provider credentials, verified sender/number, webhook URL, webhook signature configuration, allowlist and provider logs. Keep live channels disabled until the issue is understood.

### Missing environment variable
Compare the local files against `.env.example` and this guide. Add only values required by the feature being run; do not invent placeholder credentials.

## 11. Security and operational notes

- Never commit `.env` or `.env.local`.
- Never include API keys, webhook secrets, database connection strings or private signing keys in screenshots or public documentation.
- Use separate development, staging and production credentials.
- Use synthetic citizen data for demonstrations and tests.
- Do not run destructive database commands against production.
- Keep live external communication disabled by default during local setup.
- Do not bypass authentication or role checks to make a demo easier.
- Review authorization and consent before enabling public community or external communication features.

## 12. Project links

- [HackFusion submission repository](https://github.com/gurvekartik6/Team-LazyCoders)
- [Original source-of-truth repository](https://github.com/gurvekartik6/grievance-addressable-system-hackfusion)
- [Live JanSahayak AI application](https://grievance-addressable-system-hackfu.vercel.app/)
- [n8n — Live Communication Delivery Status](https://kartik-gurve-31.app.n8n.cloud/workflow/Z8awPDubuXLDPiux)
- [n8n — Daily Department Reports, Reminders and SLA Escalation](https://kartik-gurve-31.app.n8n.cloud/workflow/DNBx0u5GA2knHgSc)
- [n8n — Lifecycle Coordination with Application Outbox](https://kartik-gurve-31.app.n8n.cloud/workflow/2PnF7y8DJYqp4lZ3)
- [Langfuse — JanSahayak AI traces](https://us.cloud.langfuse.com/project/cmxv7zjya03p8ad0jrhhbn9a9/traces)

Access to n8n and Langfuse requires the appropriate account permissions.
