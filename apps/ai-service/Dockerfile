FROM python:3.13.9-slim AS base
RUN pip install --no-cache-dir uv
WORKDIR /app/apps/ai-service

FROM base AS deps
COPY apps/ai-service/pyproject.toml apps/ai-service/uv.lock ./
RUN uv sync --frozen --no-install-project

FROM deps AS dev
COPY apps/ai-service ./
RUN uv sync --frozen
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]

FROM deps AS prod
COPY apps/ai-service ./
RUN uv sync --frozen
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
