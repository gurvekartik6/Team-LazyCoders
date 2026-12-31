# JanSahayak AI — Environment Configuration

This document describes the environment variables used by the backend and frontend. It is a configuration reference, not a place to store credentials.

## 1. Configuration files

| Component | Example file | Local file |
|---|---|---|
| Backend | `01_Source_Code/Other_Files/.env.example` | `01_Source_Code/Other_Files/.env` |
| Frontend | `01_Source_Code/Frontend/.env.example` | `01_Source_Code/Frontend/.env.local` |

Copy the examples and fill only the values required for the features being enabled. Never commit `.env`, `.env.local`, provider keys, database URLs, signing secrets, or real citizen data.

## 2. Backend configuration

### Application and database

| Variable | Purpose | Local guidance |
|---|---|---|
| `APP_NAME` | Application display/name metadata | Keep `JanSahayak AI`. |
| `APP_VERSION` | Application version metadata | Use the version shipped with the source. |
| `API_V1_PREFIX` | API route prefix | Default `/api/v1`. |
| `ENVIRONMENT` | Runtime environment | Use `development` or `testing` locally; `production` only in production. |
| `DEBUG` | Debug behaviour | Keep `false` unless a local debugging task explicitly requires otherwise. |
| `LOG_LEVEL` | Logging verbosity | `INFO` is a sensible local default. |
| `DATABASE_URL` | PostgreSQL connection string | Use a dedicated local or disposable test database. Never use production for local tests. |
| `DATABASE_SSL` | PostgreSQL TLS verification mode | Follow the database provider's connection requirements; production example uses `verify-full`. |
| `CORS_ORIGINS` | Allowed browser origins | For local frontend use `["http://localhost:3000"]`. |

### Authentication and identity

| Variable | Purpose |
|---|---|
| `OIDC_PROVIDER` | Identity provider integration mode. |
| `OIDC_ISSUER` | OIDC issuer URL supplied by the identity provider. |
| `OIDC_AUDIENCE` | Expected API audience; must match the frontend audience. |
| `OIDC_JWKS_URL` | HTTPS JWKS endpoint used to validate access tokens. |
| `OIDC_PUBLIC_KEY` | Optional configured public key when supported by the deployment. |
| `OIDC_EMAIL_CLAIM` | Token claim containing the user's email; example uses `email`. |
| `OIDC_EMAIL_VERIFIED_CLAIM` | Claim indicating verified email; example uses `email_verified`. |
| `OIDC_AUTO_PROVISION_CITIZENS` | Whether eligible citizen accounts may be provisioned automatically. Keep disabled unless the identity flow is deliberately configured. |
| `STAFF_BOOTSTRAP_SHA256` | Hash used by the controlled staff bootstrap flow. Do not put a raw bootstrap password here. |

For production, use HTTPS issuer/JWKS endpoints, a correctly configured audience, verified claims and HTTPS CORS origins. Do not disable token validation to make local authentication appear to work.

### AI, retrieval and observability

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Credential for the configured Gemini integration. |
| `GEMINI_MODEL` | Gemini generation model identifier; example: `gemini-flash-latest`. |
| `GEMINI_EMBEDDING_MODEL` | Embedding model identifier; example: `gemini-embedding-001`. |
| `LOCAL_EMBEDDING_MODEL_PATH` | Optional path to a locally available embedding model. |
| `LANGFUSE_ENABLED` | Enables/disables Langfuse integration (`0` or `1`). |
| `LANGFUSE_BASE_URL` | Langfuse host; the supplied example uses the US region. |
| `LANGFUSE_PUBLIC_KEY` | Langfuse public project key. |
| `LANGFUSE_SECRET_KEY` | Langfuse secret project key. Keep server-side only. |
| `AI_DIAGNOSTIC_RUN_ID` | Optional identifier for a diagnostic run. |
| `AI_DIAGNOSTIC_INTERVAL_MINUTES` | Diagnostic interval; `0` means one-shot/no recurring diagnostic interval. |

Only enable external model calls after credentials, data handling and cost controls are configured. Do not paste keys into source files, issue comments or screenshots.

### Runtime and workflow controls

| Variable | Purpose |
|---|---|
| `EMBEDDED_WORKER` | Enables the embedded worker mode where supported. |
| `DISTRIBUTED_RATE_LIMITS` | Enables shared/distributed rate limiting. |
| `DURABLE_INTAKE_CHECKPOINTS` | Controls durable intake checkpoint behaviour. |
| `PREDICTIVE_SLA_ENABLED` | Enables predictive SLA capability. |
| `INCIDENT_GROUPING_ENABLED` | Enables incident grouping capability. |
| `LIVE_CHANNELS` | Enables live external communication channels. Keep `false` for local development until providers and test recipients are configured. |
| `LIVE_RECIPIENT_ALLOWLIST` | Restricts live delivery to approved test recipients. |
| `EXTERNAL_INTAKE_ENABLED` | Enables external intake integrations. |
| `PRODUCTION_AUTO_ASSIGNMENT` | Controls production automatic assignment. Do not enable casually in a demo environment. |
| `PRODUCTION_AUTO_INSPECTION` | Controls production automatic inspection. |

### Email, WhatsApp, SMS and calling

| Variable | Purpose |
|---|---|
| `RESEND_API_KEY` | Resend API credential. |
| `RESEND_FROM_EMAIL` | Verified sender address/domain. |
| `RESEND_RECEIVING_ADDRESS` | Optional configured receiving address. |
| `RESEND_WEBHOOK_SECRET` | Resend webhook verification secret. |
| `WHATSAPP_ACCESS_TOKEN` | Meta WhatsApp access token. |
| `WHATSAPP_PHONE_NUMBER_ID` | WhatsApp Business phone number ID. |
| `WHATSAPP_GRAPH_VERSION` | Meta Graph API version. |
| `WHATSAPP_TEMPLATE_NAME` | Approved WhatsApp template name where templates are used. |
| `WHATSAPP_TEMPLATE_LANGUAGE` | Template language code; example `en`. |
| `WHATSAPP_APP_SECRET` | Meta app secret used for webhook signature verification. |
| `WHATSAPP_VERIFY_TOKEN` | Secret used for webhook verification handshake. |
| `WHATSAPP_SERVICE_NUMBER` | Configured WhatsApp service number. |
| `TWILIO_ACCOUNT_SID` | Twilio account identifier. |
| `TWILIO_API_KEY_SID` | Twilio API key identifier, if using API-key authentication. |
| `TWILIO_API_KEY_SECRET` | Twilio API key secret. |
| `TWILIO_MESSAGING_SERVICE_SID` | Twilio messaging service identifier. |
| `TWILIO_AUTH_TOKEN` | Twilio auth token, if required by the configured integration. |
| `TWILIO_WEBHOOK_URL` | Exact public HTTPS inbound webhook URL; do not append a query string. |
| `SMS_SERVICE_NUMBER` | Configured SMS sender/service number. |
| `COMMUNICATION_BINDING_SECRET` | Independent random server secret of at least 32 characters for verified channel bindings. |

Keep live communication disabled until sender verification, consent, provider webhook configuration, recipient allowlists and delivery reconciliation are tested. Never test against real citizens without explicit authorization.

### n8n lifecycle integration

| Variable | Purpose |
|---|---|
| `N8N_LIFECYCLE_EVENTS` | Enables lifecycle event delivery to n8n. |
| `N8N_WEBHOOK_URL` | HTTPS webhook endpoint for the configured workflow. |
| `N8N_WEBHOOK_TOKEN` | Authentication token expected by the webhook receiver. |
| `N8N_CALLBACK_SECRET` | Independent random secret of at least 32 characters for signed completion callbacks. |

Use the appropriate active workflow endpoint from the n8n workspace. Do not expose webhook tokens or callback secrets in the public repository or presentation.

### Object storage

| Variable | Purpose |
|---|---|
| `OBJECT_STORAGE_ENDPOINT` | S3-compatible storage endpoint. |
| `OBJECT_STORAGE_REGION` | Storage region. |
| `OBJECT_STORAGE_BUCKET` | Private evidence/attachment bucket. |
| `OBJECT_STORAGE_ACCESS_KEY` | Storage access key. |
| `OBJECT_STORAGE_SECRET_KEY` | Storage secret key. |
| `OBJECT_STORAGE_PRESIGN_SECONDS` | Lifetime of signed object URLs; example uses 600 seconds. |

Use a private bucket and least-privilege credentials. The example endpoint and bucket are placeholders, not production values.

### Monitoring and optional model providers

| Variable | Purpose |
|---|---|
| `DEVOPS_SCRAPE_TOKEN` | Protects the metrics scrape endpoint. |
| `DEVOPS_GITHUB_REPOSITORY` | Repository used for release/DevOps metadata. |
| `DEVOPS_GITHUB_TOKEN` | Optional GitHub API token for permitted metadata access. |
| `DEVOPS_OTLP_ENDPOINT` | OpenTelemetry collector endpoint. |
| `DEVOPS_OTLP_AUTHORIZATION` | Authorization header value for the OTLP collector, if required. |
| `DEVOPS_TRACE_SAMPLE_RATE` | Trace sampling ratio; example `0.1`. |
| `DEVOPS_RELEASE_SHA` | Optional release identifier; normally populated by the hosting environment. |
| `AI_MULTI_PROVIDER_ENABLED` | Enables the configured multi-provider AI routing layer. |
| `AI_PROVIDER_ORDER` | Provider preference order; example `groq,gemini,openrouter`. |
| `GROQ_API_KEY` | Groq credential when that provider is enabled. |
| `GROQ_MODEL` | Groq model identifier. |
| `OPENROUTER_API_KEY` | OpenRouter credential when that provider is enabled. |
| `OPENROUTER_MODEL` | OpenRouter model identifier. |

Optional provider variables do not mean every provider is required. Configure only providers permitted for the deployment and data classification.

## 3. Frontend configuration

The frontend example is `01_Source_Code/Frontend/.env.example`.

| Variable | Purpose | Local example |
|---|---|---|
| `NEXT_PUBLIC_API_BASE` | Backend API base URL | `http://localhost:8000/api/v1` |
| `NEXT_PUBLIC_OIDC_CLIENT_ID` | Public OIDC client identifier | Supplied by the identity provider. |
| `NEXT_PUBLIC_OIDC_AUTHORIZATION_URL` | OIDC authorization endpoint | Supplied by the identity provider. |
| `NEXT_PUBLIC_OIDC_TOKEN_URL` | OIDC token endpoint | Supplied by the identity provider. |
| `NEXT_PUBLIC_OIDC_ISSUER` | OIDC issuer URL | Must match backend issuer. |
| `NEXT_PUBLIC_OIDC_SCOPE` | OIDC scopes requested by the frontend | `openid email` |
| `NEXT_PUBLIC_ISOLATED_DEMO` | Enables the isolated demo mode | Keep `false` unless running the isolated demo setup. |
| `NEXT_PUBLIC_OIDC_AUDIENCE` | Expected token audience | Must exactly match backend `OIDC_AUDIENCE`. |
| `NEXT_PUBLIC_RELEASE_SHA` | Optional public build metadata | Release SHA only; never a secret. |

Variables prefixed with `NEXT_PUBLIC_` are bundled into browser-delivered code. Never put passwords, API keys, database URLs, private tokens or signing secrets in them.

## 4. Generate strong local secrets

For a local secret value, generate a cryptographically random value rather than inventing a short password. For example:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Use separate values for `COMMUNICATION_BINDING_SECRET`, `N8N_CALLBACK_SECRET`, webhook verification tokens and other independent secrets. Store them in a password manager or the hosting provider's secret manager.

## 5. Production configuration checklist

Before production deployment:

- Use a managed PostgreSQL database with TLS verification.
- Use HTTPS for the frontend, backend, OIDC issuer, JWKS and webhooks.
- Set `CORS_ORIGINS` to the exact trusted frontend origins.
- Configure the OIDC issuer, audience, JWKS and verified email claims.
- Keep all private credentials in Render/Vercel/provider secret settings.
- Configure Resend, WhatsApp, SMS/calling and n8n only after consent and webhook verification.
- Restrict live delivery with an allowlist during testing.
- Keep object storage private and use short-lived signed URLs.
- Enable Langfuse only with the correct regional host and project keys.
- Verify health endpoints, migrations, authorization and delivery callbacks.
- Do not enable automatic assignment/inspection or live channels without a reviewed operational plan.

## 6. Configuration source of truth

The exact variable names and example values are maintained in:

- `01_Source_Code/Other_Files/.env.example`
- `01_Source_Code/Frontend/.env.example`
- `01_Source_Code/Other_Files/pyproject.toml`
- `01_Source_Code/Other_Files/render.yaml`

If this guide and the checked-in example files differ, treat the checked-in source configuration as authoritative and update the guide accordingly.
