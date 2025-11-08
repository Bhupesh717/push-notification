FROM python:3.11-slim

WORKDIR /app

# Install runtime deps
COPY backend/requirements.txt /app/requirements.txt
RUN apt-get update \
  && apt-get install -y --no-install-recommends build-essential ca-certificates \
  && pip install --no-cache-dir -r /app/requirements.txt \
  && apt-get remove -y build-essential \
  && apt-get autoremove -y \
  && rm -rf /var/lib/apt/lists/*

# Copy source
COPY backend /app/backend

ENV PYTHONUNBUFFERED=1
ENV PATH="/app/.venv/bin:$PATH"

# Default command: run uvicorn with one worker so scheduler executes once.
CMD ["uvicorn", "backend.server:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
