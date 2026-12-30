FROM python:3.12

COPY --from=ghcr.io/astral-sh/uv:0.12.23 /uv /uvx /bin/

WORKDIR /backend
COPY . /backend

RUN uv sync --locked --no-dev --no-cache

EXPOSE 8080
ENTRYPOINT ["uv", "run", "--no-sync", "uvicorn", "backend.main:app", "--port", "8000", "--host", "0.0.0.0"]
