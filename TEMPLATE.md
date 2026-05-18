# Template: REST API

Backend API with CRUD operations and database

## Style and feature targets

Create a production-ready REST API. Requirements:
- Framework: Express.js with TypeScript
- Routes: full CRUD for the main resource (GET list with pagination + filtering, GET by id, POST create, PUT update, DELETE), nested routes where logical (e.g., /users/:id/posts)
- Validation: validate request bodies and query params with zod schemas, return 400 with specific field errors
- Error handling: centralized error middleware, consistent JSON error format { error: string, code: string, details?: any }, proper HTTP status codes (400, 401, 404, 409, 500)
- Database: SQLite via better-sqlite3 (zero config), migrations on startup, parameterized queries to prevent SQL injection
- Auth: simple API key middleware via X-API-Key header, key stored in env var
- Logging: structured JSON logs with request id, method, path, status, duration
- Health check: GET /health returning { status: "ok", uptime, version }
- CORS: configurable allowed origins
- Rate limiting: basic in-memory rate limiter (100 req/min per IP)
- Include a README.md with setup instructions, env vars, and example curl commands for every endpoint
- Seed script: populate database with 10-20 realistic sample records on first run

## Suggested features

- CRUD endpoints
- Zod validation
- Error handling
- SQLite database
- API key auth
- Rate limiting
- Health check

---

This file describes the kind of app the user picked. Use it as a starting reference when they ask you to build or customize anything. The placeholder `index.html` / `server.js` / `package.json` are friendly defaults — replace them on the user's first real edit request.

When you finish a meaningful set of changes, deploy with:

```
set -a && . ./.vibekit-env && set +a && curl -X POST "$VIBEKIT_API_URL/api/v1/hosting/app/b429ac3c-8937-459f-9b1d-88a910969939/deploy-workspace" -H "Authorization: Bearer $VIBEKIT_API_KEY"
```
