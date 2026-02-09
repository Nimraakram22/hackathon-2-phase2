---
title: Full-Stack Todo API
emoji: "📝"
colorFrom: blue
colorTo: purple
sdk: docker
app_port: 7860
pinned: false
license: mit
---

# Full-Stack Todo API

A production-ready FastAPI backend for the Full-Stack Todo application, deployed on Hugging Face Spaces.

## Features

- RESTful API with OpenAPI documentation
- Async PostgreSQL database (Neon DB)
- JWT authentication via Better Auth
- Rate limiting with SlowAPI
- Health check endpoints
- CORS support

## API Documentation

Once deployed, access the interactive API documentation:

- **Swagger UI**: `https://<space-name>.hf.space/docs`
- **ReDoc**: `https://<space-name>.hf.space/redoc`
- **OpenAPI JSON**: `https://<space-name>.hf.space/api/v1/openapi.json`

## Environment Variables

Configure these in Hugging Face Spaces Settings > Secrets:

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | PostgreSQL connection string (asyncpg format) |
| `BETTER_AUTH_URL` | Yes | Frontend URL for Better Auth |
| `CORS_ORIGINS` | No | Allowed CORS origins (comma-separated) |
| `DEBUG` | No | Enable debug mode (default: false) |
| `JWKS_CACHE_TTL` | No | JWKS cache TTL in seconds (default: 3600) |

### Database URL Format

```
postgresql+asyncpg://user:password@host:5432/database?sslmode=require
```

## API Endpoints

### Health

- `GET /health` - Root health check
- `GET /api/v1/health/` - Service health
- `GET /api/v1/health/db` - Database connectivity

### Users

- `GET /api/v1/users/me` - Get current user

### Tasks

- `GET /api/v1/tasks/` - List tasks
- `POST /api/v1/tasks/` - Create task
- `GET /api/v1/tasks/{id}` - Get task
- `PUT /api/v1/tasks/{id}` - Update task
- `DELETE /api/v1/tasks/{id}` - Delete task

### Projects

- `GET /api/v1/projects/` - List projects
- `POST /api/v1/projects/` - Create project
- `GET /api/v1/projects/{id}` - Get project
- `PUT /api/v1/projects/{id}` - Update project
- `DELETE /api/v1/projects/{id}` - Delete project

### Tags

- `GET /api/v1/tags/` - List tags
- `POST /api/v1/tags/` - Create tag
- `GET /api/v1/tags/{id}` - Get tag
- `PUT /api/v1/tags/{id}` - Update tag
- `DELETE /api/v1/tags/{id}` - Delete tag

## Local Development

### Using Docker

```bash
# Build
docker build -t full-stack-todo-backend .

# Run
docker run -p 7860:7860 \
  -e DATABASE_URL="postgresql+asyncpg://..." \
  -e BETTER_AUTH_URL="http://localhost:3000" \
  -e DEBUG=true \
  full-stack-todo-backend
```

### Using UV (without Docker)

```bash
# Install dependencies
uv sync

# Run development server
uv run uvicorn app.main:app --reload --port 8000
```

## Tech Stack

- **Framework**: FastAPI
- **Database**: PostgreSQL (Neon DB) with SQLModel
- **Package Manager**: UV
- **Auth**: Better Auth (JWT/JWKS verification)
- **Deployment**: Hugging Face Spaces (Docker SDK)

## License

MIT
