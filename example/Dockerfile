# syntax=docker/dockerfile:1
# Example Dockerfile for a statistics repository.
# Copy it to the statistics repo and adapt it as needed. The central
# build-image.yaml workflow builds the image from this file.
#Note:
#Incase of change in pyproject.toml requires-python version change, update the python version in this dockerfile as well
ARG PYTHON_VERSION=3.14
ARG UV_VERSION=0.13.10

FROM ghcr.io/astral-sh/uv:${UV_VERSION} AS uv
FROM python:${PYTHON_VERSION}-slim

ENV PYTHONUNBUFFERED=1 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never \
    UV_NO_CACHE=1 \
    POETRY_NO_INTERACTION=1 \
    POETRY_VIRTUALENVS_IN_PROJECT=1 \
    POETRY_VIRTUALENVS_CREATE=1 \
    POETRY_CACHE_DIR=/tmp/poetry_cache \
    VIRTUAL_ENV=/app/.venv

ENV PATH="/app/.venv/bin:${PATH}"

WORKDIR /app

# UV binary
COPY --from=uv /uv /usr/local/bin/uv

# Dependency files
COPY pyproject.toml ./
COPY uv.lock* ./
COPY poetry.lock* ./
COPY README.md* ./

# Application code. The wildcard makes config/ optional.
COPY src ./src
COPY confi[g] ./config/

# Install dependencies
RUN if [ -f uv.lock ]; then \
        uv sync --frozen --no-dev; \
    elif [ -f poetry.lock ]; then \
        pip install --no-cache-dir "poetry>=2.2" && \
        poetry install --only main && \
        rm -rf "${POETRY_CACHE_DIR}"; \
    else \
        echo "Repository must contain either uv.lock or poetry.lock" >&2; \
        exit 1; \
    fi

CMD ["python"]