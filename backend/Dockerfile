# Full-Stack Todo Backend - Hugging Face Spaces Docker Deployment
# Simplified single-stage build for HF Spaces compatibility

FROM python:3.12-slim

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

# Create non-root user (required by Hugging Face Spaces - user ID 1000)
RUN useradd -m -u 1000 user

WORKDIR /app

# Copy requirements first for layer caching
COPY --chown=user:user requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir --upgrade -r requirements.txt

# Copy application code
COPY --chown=user:user ./app /app/app
COPY --chown=user:user ./alembic /app/alembic
COPY --chown=user:user ./alembic.ini /app/alembic.ini

# Switch to non-root user
USER user

# Environment configuration
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    HOME=/home/user \
    PATH="/home/user/.local/bin:$PATH" \
    DEBUG=false \
    API_V1_PREFIX=/api/v1

# Expose port 7860 (Hugging Face Spaces default)
EXPOSE 7860

# Health check for container orchestration
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD curl -f http://localhost:7860/health || exit 1

# Start FastAPI application on HF Spaces port
CMD ["python", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "7860"]
