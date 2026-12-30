# Environment Configuration

Use the original source repository's `.env.example` and frontend environment templates as the authoritative variable list.

Configure local development values for:
- Application environment and API host
- PostgreSQL connection
- AI provider configuration
- Authentication provider
- Email and communication providers
- Langfuse observability
- Frontend public API base URL

Do not commit `.env`, `.env.local`, credentials, API keys, database URLs, webhook secrets, signing keys or real citizen data. Frontend variables prefixed with `NEXT_PUBLIC_` are public and must never contain secrets.

Production values remain configured in the existing Render, Vercel, Neon and provider accounts. This submission repository must not be connected to production deployments.
