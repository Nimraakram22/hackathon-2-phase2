---
name: env-setup
description: This skill should be used when setting up development environments, installing dependencies, configuring environment variables, or initializing new project components. Use when adding packages with npm/uv, creating .env files, configuring database connections, or setting up build tools. Handles the tedious environment configuration workflow.
---

# Environment Setup Skill

Streamlined environment configuration, dependency management, and project initialization.

## Why This Skill Exists

Environment setup is consistently tedious across all features:
- 003-backend: UV package manager, Neon DB connection
- 004-auth: Better Auth setup, JWT configuration
- 005-redesign: GSAP installation, font configuration

This skill standardizes and automates environment configuration.

## When to Use

**Use when:**
- Starting a new feature that needs dependencies
- Adding npm/uv packages
- Creating or updating .env files
- Configuring database connections
- Setting up build tools or configurations
- Initializing frontend or backend components

## Quick Reference

### Package Managers

**Frontend (npm):**
```bash
# Install dependencies
npm install

# Add package
npm install <package>

# Add dev dependency
npm install --save-dev <package>

# Add specific version
npm install <package>@<version>
```

**Backend (UV - Mandatory):**
```bash
# Create virtual environment
uv venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Unix)
source .venv/bin/activate

# Add package
uv add <package>

# Add dev dependency
uv add --dev <package>

# Run command in venv
uv run <command>

# Sync dependencies
uv sync
```

## Environment Variables

### .env File Structure

```bash
# .env.local (frontend - Next.js)
# Authentication
BETTER_AUTH_SECRET=<generated-secret>
BETTER_AUTH_URL=http://localhost:3000

# Database (Better Auth)
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require

# API
NEXT_PUBLIC_API_URL=http://localhost:8000

# .env (backend - FastAPI)
# Database
DATABASE_URL=postgresql://user:pass@host/db?sslmode=require

# Authentication
BETTER_AUTH_URL=http://localhost:3000
JWKS_CACHE_TTL=3600

# Environment
ENVIRONMENT=development
DEBUG=true
```

### .env.example Template

Always create `.env.example` with placeholder values:

```bash
# .env.example
# Copy this file to .env.local (frontend) or .env (backend)
# and fill in the actual values

# === Required ===
DATABASE_URL=postgresql://user:password@host:5432/database?sslmode=require
BETTER_AUTH_SECRET=generate-with-openssl-rand-base64-32

# === Optional ===
DEBUG=false
LOG_LEVEL=info
```

### Secret Generation

```bash
# Generate BETTER_AUTH_SECRET
openssl rand -base64 32

# Generate random API key
openssl rand -hex 32

# Node.js alternative
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

## Database Setup

### Neon DB Configuration

```python
# backend/app/core/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str

    # Connection pooling (recommended for Neon)
    DB_POOL_SIZE: int = 5
    DB_MAX_OVERFLOW: int = 10
    DB_POOL_TIMEOUT: int = 30

    class Config:
        env_file = ".env"
```

### SQLModel Async Setup

```python
# backend/app/db/session.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

# Convert postgres:// to postgresql+asyncpg://
DATABASE_URL = settings.DATABASE_URL.replace(
    "postgresql://", "postgresql+asyncpg://"
)

engine = create_async_engine(
    DATABASE_URL,
    pool_size=settings.DB_POOL_SIZE,
    max_overflow=settings.DB_MAX_OVERFLOW,
    pool_timeout=settings.DB_POOL_TIMEOUT,
)

AsyncSessionLocal = sessionmaker(
    engine, class_=AsyncSession, expire_on_commit=False
)
```

## Frontend Setup

### Next.js Configuration

```typescript
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  // Strict mode for development
  reactStrictMode: true,

  // TypeScript strict type checking
  typescript: {
    ignoreBuildErrors: false,
  },

  // ESLint during builds
  eslint: {
    ignoreDuringBuilds: false,
  },
}

export default nextConfig
```

### TypeScript Configuration

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "paths": {
      "@/*": ["./*"],
      "@/Components/*": ["./Components/*"],
      "@/features/*": ["./features/*"]
    }
  }
}
```

### CSS/Styling Setup

```css
/* styles/design-tokens.css */
:root {
  /* Colors */
  --color-primary: #fa451f;
  --color-secondary: #0170B9;
  --color-background: #32373c;
  --color-surface: #3d4348;
  --color-text: #f5f5f5;

  /* Typography */
  --font-family: 'Poppins', sans-serif;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-bold: 600;

  /* Spacing */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
  --transition-slow: 500ms ease;
}
```

## Backend Setup

### FastAPI Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI app instance
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py     # Settings from env
│   │   └── security.py   # Auth utilities
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py       # Dependencies
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py # API router
│   │       └── endpoints/
│   ├── models/           # SQLModel models
│   ├── schemas/          # Pydantic schemas
│   └── db/
│       ├── __init__.py
│       └── session.py    # Database session
├── tests/
├── pyproject.toml        # UV config
└── .env
```

### pyproject.toml (UV)

```toml
[project]
name = "backend"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.109.0",
    "uvicorn[standard]>=0.27.0",
    "sqlmodel>=0.0.14",
    "asyncpg>=0.29.0",
    "pydantic-settings>=2.1.0",
    "python-dotenv>=1.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "pytest-asyncio>=0.23.0",
    "httpx>=0.26.0",
    "ruff>=0.1.0",
    "mypy>=1.8.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=7.4.0",
    "ruff>=0.1.0",
]
```

## Common Setup Workflows

### New Feature Setup

```bash
# 1. Create feature branch
git checkout -b <feature-number>-<feature-name>

# 2. Frontend dependencies (if needed)
cd frontend
npm install <packages>

# 3. Backend dependencies (if needed)
cd backend
uv add <packages>

# 4. Create/update .env files
cp .env.example .env.local  # frontend
cp .env.example .env        # backend

# 5. Run database migrations (if needed)
uv run alembic upgrade head

# 6. Start development servers
# Terminal 1: Frontend
npm run dev

# Terminal 2: Backend
uv run uvicorn app.main:app --reload
```

### Adding Authentication

```bash
# Frontend
npm install better-auth @better-auth/client

# Backend
uv add pyjwt cryptography

# Environment variables
BETTER_AUTH_SECRET=<generate>
BETTER_AUTH_URL=http://localhost:3000
DATABASE_URL=<neon-connection-string>
```

### Adding Animation Library

```bash
# Install GSAP
npm install gsap @gsap/react

# Create GSAP registration
# frontend/lib/gsap/index.ts
```

### Adding Database Models

```bash
# Add SQLModel and async driver
uv add sqlmodel asyncpg

# Create migration
uv run alembic revision --autogenerate -m "Add model"

# Apply migration
uv run alembic upgrade head
```

## Verification Commands

### Frontend

```bash
# Type check
npm run type-check
# or
npx tsc --noEmit

# Lint
npm run lint

# Build (verify no errors)
npm run build

# Dev server
npm run dev
```

### Backend

```bash
# Type check
uv run mypy app

# Lint
uv run ruff check .

# Format
uv run ruff format .

# Tests
uv run pytest

# Dev server
uv run uvicorn app.main:app --reload --port 8000
```

## Setup Checklist

### Frontend Checklist

```markdown
- [ ] Node.js installed (v18+)
- [ ] npm dependencies installed
- [ ] TypeScript strict mode enabled
- [ ] Path aliases configured
- [ ] .env.local created with values
- [ ] Next.js dev server starts
- [ ] Build completes without errors
- [ ] Lint passes
```

### Backend Checklist

```markdown
- [ ] Python 3.11+ installed
- [ ] UV installed
- [ ] Virtual environment created
- [ ] Dependencies installed via UV
- [ ] .env created with values
- [ ] Database connection works
- [ ] Migrations applied
- [ ] FastAPI dev server starts
- [ ] Type check passes
- [ ] Lint passes
```

### Database Checklist

```markdown
- [ ] Neon DB project created
- [ ] Connection string obtained
- [ ] DATABASE_URL set in .env
- [ ] Connection pooling enabled
- [ ] Initial migration created
- [ ] Migration applied successfully
- [ ] Test query succeeds
```

## Troubleshooting

### Common Issues

**UV command not found:**
```bash
# Install UV
curl -LsSf https://astral.sh/uv/install.sh | sh
# or
pip install uv
```

**Database connection failed:**
```bash
# Check connection string format
# Must be: postgresql://user:pass@host/db?sslmode=require

# Test connection
uv run python -c "from app.db.session import engine; print('OK')"
```

**TypeScript errors:**
```bash
# Regenerate types
npm run type-check

# Check tsconfig paths
cat tsconfig.json | grep paths
```

**Module not found:**
```bash
# Frontend - check node_modules
rm -rf node_modules && npm install

# Backend - check venv
uv sync
```

## Output

When using this skill, I will:

1. Identify required dependencies for the feature
2. Generate appropriate install commands
3. Create .env.example and .env templates
4. Configure database connections
5. Set up project structure
6. Create configuration files
7. Verify setup with test commands
8. Provide troubleshooting for common issues

**Goal**: Zero-friction environment setup - from empty directory to running dev server.
